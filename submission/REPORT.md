# LAB 22 · Báo cáo: engine + quant nào cho Trợ lý Vận hành trên máy của chúng tôi?

Nhóm: Nguyễn Cao Minh (1 người)

Máy: Intel Core i7-13700H, RAM 16 GiB, Windows 11 x64, đo CP1 bằng CPU · Engine: llama.cpp b12977 (commit `1579b0254`)
Model CP1: Qwen3-8B · Ngày đo CP1: 08/12/2026

## Khuyến nghị

Giữ `Qwen3-8B-Q8_0` trên llama.cpp b12977 Vulkan làm ứng viên chất lượng vì đã qua gate CP3. Cả 1, 2 và 4 slot đều vượt TTFT p95 2 giây ngay ở mức tải thấp nhất đã thử (0,07 req/s). Trong dải tải đã đo, 4 slot có tốc độ hoàn thành cao nhất, **0,226 req/s** ở mức gửi 0,32 req/s, với **goodput 0 req/s**. Chưa có cấu hình đủ điều kiện serving theo SLO này.

| | Giá trị | Lấy từ |
|---|---|---|
| Bản quant khuyến nghị | Qwen3-8B-Q8_0 · ứng viên đã qua gate | `results/quant.json` |
| Số slot (-np) | Chưa có mức đạt SLO trong các cấu hình đã đo | `results/sweep.json` |
| Knee dưới SLO (req/s) | Chưa quan sát được trong dải tải đã thử | `results/sweep.json` |
| SLO đã ghi trước khi đo | TTFT p95 ≤ 2 s · ITL trung bình mỗi request ≤ 100 ms | CP4 |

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

**Ngưỡng ghi trước khi đo (08/12/2026).** Mean KLD ≤ 0,05, tỷ lệ trùng token top-1 ≥ 90%, và điểm tiếng Việt giảm tối đa 5 điểm phần trăm so với bản tham chiếu. Hai ngưỡng đầu giới hạn mức lệch phân phối so với BF16. Với 30 câu, ngưỡng tiếng Việt cho phép đúng ít hơn bản tham chiếu tối đa một câu. [Ngưỡng và lý do](gate.json)

**Qwen3-8B.** Dùng llama.cpp b12977 bản Vulkan, NVIDIA RTX A1000 và cùng 18 layer offload cho hai bản. `llama-bench` lặp 5 lần cho mỗi phép đo. Cửa tiếng Việt dùng 30 câu LogiX và lấy Q8_0 làm mốc vì đây là file lớn nhất trong hai bản phục vụ.

Tự tạo `models/Qwen3-8B-base.kld` từ GGUF BF16 của Unsloth đã đối chiếu SHA-256. Dùng `llama-perplexity` với `data/logix/kld_text.txt`, `-c 512 -b 512 -ub 512 --chunks 8 --device Vulkan1 --fit-target 384 --load-mode mmap`. File base có 619.931.604 byte và dùng chung cho hai bản quant. [Trọng số BF16 tham chiếu](https://huggingface.co/unsloth/Qwen3-8B-GGUF/blob/6f15e11/Qwen3-8B-BF16.gguf)

| Bản 8B | GiB | Prefill pp512 (tok/s) | Decode tg128 (tok/s) | Mean KLD | Trùng top-1 | Tỉ lệ PPL | Tiếng Việt | Gate |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| Qwen3-8B-Q4_K_M | 4,68 | 473,12 ± 59,12 | 7,8 ± 0,14 | 0,012962 | 89,216% | 1,012785 | 24/30 | Trượt cửa phân phối |
| Qwen3-8B-Q8_0 | 8,11 | 420,23 ± 5,17 | 4,4 ± 0,07 | 0,000948 | 93,725% | 1,002050 | 23/30 | Qua cả hai cửa |

Q4_K_M giảm kích thước file khoảng 42% và tăng tốc decode khoảng 76% so với Q8_0 trong cấu hình offload đã đo. Prefill của Q4 có trung bình cao hơn khoảng 13%, với độ lệch chuẩn 59,12 tok/s. Năm lượt đo cho thấy chênh lệch rõ hơn ở decode.

Q4_K_M đạt ngưỡng mean KLD và điểm tiếng Việt. Tỷ lệ trùng top-1 là 89,216%, thấp hơn ngưỡng 90% đúng 0,784 điểm phần trăm, nên trượt gate. Q8_0 qua cả hai cửa và là bản đủ điều kiện để đo tải ở CP4. Chênh một câu tiếng Việt trên bộ 30 câu có giá trị mô tả cho tập này. Cửa context dài là phần tùy chọn và chưa đo. [Số đo CP3](../results/quant.json)

![Quant ladder](../results/quant.svg)

## 4 · Knee

**SLO ghi trước khi đo (08/12/2026).** TTFT p95 ≤ 2 giây. Một request được tính vào goodput khi TTFT ≤ 2 giây và ITL trung bình ≤ 100 ms. Knee theo định nghĩa của starter dùng TTFT p95, số lỗi và độ ổn định hàng chờ. Tôi sẽ kiểm tra thêm ITL tại các điểm tải trước khi đưa ra khuyến nghị serving.

**Thiết lập trước khi đo.** Qwen3-8B-Q8_0 trên llama.cpp b12977 Vulkan, NVIDIA RTX A1000, cố định offload 18 layer cho 1, 2 và 4 slot. Thử cùng các mức 0,07 / 0,12 / 0,20 / 0,32 request/s, 20 request/mức, lịch đến open-loop Poisson với seed 22, 32 token đầu ra (`ignore_eos`) và timeout 60 giây. Giữ prefix cố định của bố cục A từ CP2, làm nóng mọi slot, cấp 4.096 token context mỗi slot. Dự đoán thêm slot sẽ giảm chờ hàng ở lưu lượng vừa, còn ITL 100 ms có thể khó đạt với tốc độ decode đã thấy ở CP3.

**Điều chỉnh sau lượt thử.** Kho bản sao prompt tùy chọn của llama-server mặc định giới hạn 8 GiB. Lượt thử 4 slot khiến máy chỉ còn khoảng 1,9 GiB RAM khả dụng và xuất hiện timeout ở tải nhẹ. Dừng lượt thử và chạy lại toàn bộ ba cấu hình với `--cache-ram 0`. Vẫn giữ `cache_prompt=true` và KV cache riêng cho từng slot, cùng lịch đến và SLO đã ghi.

| Slot | Tải gửi (req/s) | TTFT p95 (s) | ITL p50 (ms) | Hoàn thành (req/s) | Goodput (req/s) | Timeout / 20 |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 0,07 | 17,89 | 224 | 0,067 | 0 | 0 |
| 1 | 0,12 | 24,91 | 211 | 0,106 | 0 | 0 |
| 1 | 0,20 | 51,22 | 206 | 0,119 | 0 | 1 |
| 1 | 0,32 | 46,49 | 224 | 0,073 | 0 | 11 |
| 2 | 0,07 | 10,66 | 240 | 0,068 | 0 | 0 |
| 2 | 0,12 | 12,69 | 252 | 0,114 | 0 | 0 |
| 2 | 0,20 | 13,74 | 265 | 0,173 | 0 | 0 |
| 2 | 0,32 | 34,44 | 260 | 0,191 | 0 | 0 |
| 4 | 0,07 | 6,78 | 278 | 0,068 | 0 | 0 |
| 4 | 0,12 | 6,12 | 371 | 0,114 | 0 | 0 |
| 4 | 0,20 | 8,12 | 434 | 0,178 | 0 | 0 |
| 4 | 0,32 | 14,99 | 402 | 0,226 | 0 | 0 |

**Knee.** Cả ba đường đều chưa có knee trong dải 0,07–0,32 req/s vì mức thấp nhất đã vượt TTFT p95 2 giây. Mỗi lần đo gửi đủ 20 request theo lịch đã định. TTFT p95 chỉ lấy trên request hoàn thành. Tại 0,32 req/s, 1 slot có 11 timeout nên p95 46,49 giây chỉ mô tả 9 lượt hoàn thành.

**Đổi giữa hàng chờ và tốc độ sinh token.** Ở 0,07 req/s, tăng từ 1 lên 4 slot giảm TTFT p95 từ 17,89 xuống 6,78 giây và tăng ITL p50 từ 224 lên 278 ms. Các request hoàn thành tái sử dụng trung vị 2.990 token cache ở mọi điểm. Trong 228 request hoàn thành, 46 lượt có TTFT ≤ 2 giây và ITL trung bình nhanh nhất vẫn là 189 ms. Vì vậy cả 12 mức đo đều có goodput bằng 0 theo ngưỡng đã đặt. Với LogiX-VN, prefix đã làm nóng và bản quant qua gate giúp giữ hai điều kiện của thí nghiệm. Khả năng phục vụ theo SLO vẫn phụ thuộc vào thời gian chờ và tốc độ stream khi các yêu cầu đến dồn. [Số đo từng request](../results/sweep.json)

![Knee](../results/sweep.svg)

## Giới hạn

- CP4 đo trên một laptop, với một seed và 20 request mỗi mức. Khi đủ 20 kết quả, p95 là giá trị lớn thứ hai nên chỉ vài request chậm cũng có thể đổi knee. Các cấu hình chạy nối tiếp, vì vậy nhiệt độ và tải nền có thể làm số dao động.
- Workload CP4 dùng prefix đã làm nóng, câu hỏi LogiX tổng hợp và 32 token đầu ra. Phiên lạnh, câu trả lời dài hoặc chuỗi thao tác gọi tool thật có thể cho độ trễ và năng lực khác.
- Log server ghi 32 token cho mỗi lượt hoàn thành. Client ghi 31 token có nội dung hiển thị ở hai lượt, nên throughput token ở hai điểm đó thấp hơn số đếm của server đúng một token trên cả điểm đo.
- Gate CP3 dùng 8 chunk văn bản và 30 câu tiếng Việt. Kết quả phản ánh tập kiểm tra đó. Cửa context dài chưa đo.
