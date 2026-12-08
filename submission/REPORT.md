# LAB 22 · Báo cáo: engine + quant nào cho Trợ lý Vận hành trên máy của chúng tôi?

Nhóm: Nguyễn Cao Minh (1 người)

Máy: Intel Core i7-13700H, RAM 16 GiB, Windows 11 x64, đo CP1 bằng CPU · Engine: llama.cpp b12977 (commit `1579b0254`)
Model CP1: Qwen3-8B · Ngày đo CP1: 08/12/2026

## Khuyến nghị

[điền 2–3 câu: dùng engine nào, bản quant nào, mấy slot (-np); throughput hoặc goodput tại knee dưới SLO; bản đó qua gate hay không.]

| | Giá trị | Lấy từ |
|---|---|---|
| Bản quant khuyến nghị | [điền tên file] | `results/quant.json` |
| Số slot (-np) | [điền] | `results/sweep.json` |
| Knee dưới SLO (req/s) | [điền] | `results/sweep.json` |
| SLO đã ghi trước khi đo | TTFT p95 ≤ [điền] s · ITL ≤ [điền] ms | |

## 1 · KV calculator

Với attention của Qwen3, mỗi token có một vector K và một vector V cho mỗi KV head ở mỗi layer. `bytes/token = 2 × số layer × số KV head × head_dim × byte/phần tử`. KV `f16` dùng 2 byte/phần tử. KV `q8_0` lưu mỗi khối 32 phần tử bằng 32 byte dữ liệu và 2 byte hệ số scale, tương đương 34/32 byte/phần tử. Dung lượng KV tính bằng MiB là `bytes/token × số token / 2^20`.

| Config | Layer | KV head | Head dim | B/token (f16) | MiB tại 4.096 token (f16) |
|---|---:|---:|---:|---:|---:|
| Qwen3-0.6B | 28 | 8 | 128 | 114.688 | 448 |
| Qwen3-1.7B | 28 | 8 | 128 | 114.688 | 448 |
| Qwen3-4B | 36 | 8 | 128 | 147.456 | 576 |
| Qwen3-8B | 36 | 8 | 128 | 147.456 | 576 |
| Qwen3-14B | 40 | 8 | 128 | 163.840 | 640 |

Đối chiếu trên CPU với `Qwen3-8B-Q4_K_M.gguf`, `-c 4096 -np 1 -v`. Cả K và V dùng cùng kiểu cache trong mỗi lượt. Lượt `q8_0` chạy thêm `-fa on`. Dùng dòng log cấp phát thật với 4.096 ô KV và 36 layer. Dòng `CPU KV buffer size = 0.00 MiB` xuất hiện ở lượt server thử tính bộ nhớ.

| Kiểu KV | Tính (MiB) | Server (MiB) | K + V (MiB) | Sai lệch |
|---|---:|---:|---:|---:|
| `f16` | 576,00 | 576,00 | 288,00 + 288,00 | 0,00% |
| `q8_0` | 306,00 | 306,00 | 153,00 + 153,00 | 0,00% |

Cả hai lượt khớp trong ngưỡng 2%. Công thức dùng 36 layer, 8 KV head và head dim 128 theo config. Log xác nhận server cấp phát cache cho 36 layer và 4.096 ô. Chuyển cache từ `f16` sang `q8_0` tiết kiệm 270 MiB (46,875%) trên cùng file model Q4_K_M. Mức giảm này chỉ tính bộ đệm KV. Hai lượt CP1 đo lượng cấp phát, chưa đo tốc độ hoặc chất lượng của KV `q8_0`. [Số đo và cờ chạy](../results/kv.json)

## 2 · Thứ tự prompt

**Dự đoán trước khi đo (08/12/2026).** A sẽ lấy lại gần 3.000 token nhờ đặt luật và định nghĩa 18 công cụ ở đầu, nên TTFT trung vị sẽ thấp hơn B ít nhất 10 lần. Cả hai biến thể B sẽ phải tính lại gần như toàn bộ prompt vì thời gian đổi ở đầu mỗi lượt. Dự đoán `--cache-reuse 256` giữ `cache_n` của B gần mức `reuse 0`, theo cơ chế mô tả trong README.

**Thiết lập.** Qwen3-8B-Q4_K_M trên llama.cpp b12977 bản Vulkan cho Windows x64. Chọn NVIDIA RTX A1000 6 GB (`LLAMA_ARG_DEVICE=Vulkan1`) và đặt `LLAMA_ARG_FIT_TARGET=256` để server giữ khoảng trống VRAM khi tự phân bổ model. Cả ba biến thể dùng cùng danh sách câu hỏi và chuỗi thời gian, `-np 1`, `-c 8192`, `temperature=0`, `cache_prompt=true` và sinh tối đa 8 token/lượt. Mỗi biến thể có một lượt làm nóng trước 20 lượt đo. A đặt khối cố định ở đầu, giờ và câu hỏi ở cuối. B chuyển giờ lên trước khối cố định. Lần chạy thử CPU dừng ở B vì prefill lâu. Toàn bộ số CP2 lấy từ lần chạy lại trên Vulkan.

| Bố cục | `--cache-reuse` | Lượt đo | TTFT trung vị (ms) | `cache_n` trung vị | `prompt_n` trung vị |
|---|---:|---:|---:|---:|---:|
| A, khối cố định ở đầu | 0 | 20 | 291 | 2.990 | 42 |
| B, giờ ở đầu | 0 | 20 | 5.268 | 14 | 3.018 |
| B, giờ ở đầu | 256 | 20 | 5.246 | 14 | 3.018 |

Kết quả khớp dự đoán. TTFT trung vị của B với `reuse 0` cao gấp 18,1 lần A, tức người dùng chờ thêm gần 5 giây để thấy token đầu. Ở A, server tái sử dụng KV cho gần như toàn bộ phần luật và tool schema. Ở B, token giờ thay đổi ngay đầu prompt nên phần khớp chỉ còn khoảng 14 token. Theo cơ chế b12977 mô tả trong README, `--cache-reuse` có thể bỏ qua token cũ thừa trong cache khi prompt mới đã cắt bớt một đoạn. Token mới bị đổi ở đầu B vẫn chặn việc khớp, nên `reuse 256` giữ nguyên cả `cache_n` và `prompt_n` trung vị.

Với Trợ lý Vận hành LogiX-VN, giữ luật và 18 tool schema ở đầu giúp các lượt hỏi về vận đơn hay tải trọng dùng lại cùng prefix dù giờ và nội dung câu hỏi thay đổi. Các số trên đo một slot đã làm nóng. Tải đồng thời và mục tiêu độ trễ sẽ được kiểm tra ở CP4. [Số đo từng lượt và cờ chạy](../results/prompt_order.json)

![TTFT theo lượt](../results/prompt_order.svg)

## 3 · Quant ladder và gate

Ngưỡng (đã ghi trong `submission/gate.json` trước khi đo): [điền ba ngưỡng và một câu lý do]

[điền: bảng kích thước, tg t/s ± độ lệch, pp t/s, mean KLD, same-top %, điểm tiếng Việt, qua/trượt gate. Quant tăng tốc pha nào, không tăng tốc pha nào?]

![Quant ladder](../results/quant.svg)

## 4 · Knee

[điền: p95 TTFT theo rate cho từng -np, knee của từng đường, đổi lại ITL thế nào khi thêm slot.]

![Knee](../results/sweep.svg)

## Giới hạn

[điền: điều gì có thể làm số của bạn sai hoặc không áp dụng được ở nơi khác: máy đang chạy app khác, số lần lặp, model nhỏ hơn đề, tập văn bản KLD nhỏ, task tiếng Việt chỉ 30 câu…]
