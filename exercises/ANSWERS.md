# Bài làm Ngày 27 · FinOps

Họ tên: Nguyễn Thanh Liêm
Mã sinh viên: 2A202603358

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

## Bài 1 · Unit economics

1. Cấu hình B (Haiku: `$0.0005`/call) rẻ hơn cấu hình A (Sonnet: `$0.0100`/call) **20.0 lần** per call, nhưng lại đắt hơn **3.93 lần** per resolved ticket (`$0.6486` so với `$0.1652`). Term chiếm phần lớn chi phí của B là **chi phí human escalation** (`$45.00` trên tổng `$45.40`, chiếm **99.12%**).
2. Chi phí escalation làm A và B có cost per resolved ticket bằng nhau là **`$0.0851`/ticket** (giải phương trình `(3.20 + 8h)/92 = (0.40 + 30h)/70`). Nếu chi phí escalation cao hơn mức này thì A rẻ hơn; thấp hơn mức này thì B mới rẻ hơn.
3. Đo theo "requests served" hay "per token" bỏ qua tỷ lệ giải quyết thành công (resolution rate), số call/retry mỗi ticket và chi phí fallback khi agent thất bại (human escalation). Một model rẻ trên từng token vẫn có thể làm tổng chi phí đơn vị (cost per resolved ticket) tăng mạnh nếu tỷ lệ thất bại cao.

## Bài 2 · Visibility & attribution

1. Theo showback report prod (`showback.md`, tổng `$0.3237`), tenant tốn nhất là **acme** (`$0.1320`, chiếm **40.8%**), tiếp theo là `lawfirm` (`$0.1160`, `35.8%`) và `startup_x` (`$0.0487`, `15.1%`). Nhóm `(untagged)` chiếm **`$0.0270` (`8.3%`)** theo tenant (và thiếu tag bắt buộc chiếm **`5.8%`** spend prod do `req-007` thiếu `user_id`, `req-008` thiếu `feature`, `req-012` không có `tenant`/`team_id`), khiến bức tranh chi phí chưa đầy đủ và một phần chi phí không quy được về đúng chủ sở hữu.
2. Ở gateway, bắt buộc gắn 3 tag tối thiểu (`user_id`, `feature`, `model`) cho mọi request `env:prod`, nhưng tự động **suy diễn / gắn mặc định** các tag đã xác thực từ token/API key (ví dụ map `tenant` từ `team_id` của API key) thay vì từ chối khi thiếu tag suy diễn được; chỉ trả `400` khi thiếu hẳn định danh bắt buộc không suy diễn được.
3. Nên bắt đầu bằng **showback** để các team thấy rõ chi phí và có thời gian chuẩn hoá tag trước khi tính tiền thật. Rủi ro của showback là các team ít chịu áp lực tài chính trực tiếp nên chậm tối ưu chi phí (ngược lại, chargeback quá sớm khi vẫn còn `8.3%` untagged dễ gây tranh cãi phân bổ).

## Bài 3 · Routing & cascade theo Pareto

1. Với eval gate 90%, ngưỡng được chọn là **`0.6`** (resolution rate **`90.5%`**, cost/resolved **`$0.00199`**), tiết kiệm **`75.6%`** so với gọi thẳng Sonnet (`$0.00819`/resolved, resolution `98.3%`).
2. Khi chạy với `human_cost_usd=1.5`, ngưỡng tối ưu dịch lên **`1.0`** (resolution `98.3%`, `$0.03454`/resolved — escalate toàn bộ lên Sonnet). Vì mỗi ticket chưa giải quyết được tốn tới `$1.50`, lớn hơn rất nhiều so với chi phí gọi thêm Sonnet (`~$0.008`), nên ưu tiên hàng đầu là giảm số ticket thất bại thay vì tiết kiệm tiền LLM.
3. Ở ngưỡng **`1.0`**, cascade đắt hơn gọi thẳng Sonnet (`$0.00860` so với `$0.00819` khi `human_cost_usd=0`). Vì mọi ticket bị escalate đều phải trả **cả hai** lần call (Haiku + Sonnet); khi tỷ lệ escalate quá cao (100%), chi phí gọi Haiku ban đầu hoàn toàn bị lãng phí.
4. Trước khi đưa vào production cần kiểm thêm: độ hiệu chuẩn (calibration) của confidence score trên dữ liệu thực, độ trễ end-to-end (p95 latency khi phải gọi tuần tự 2 model), và chạy đánh giá trên tập golden eval thực tế qua cut-validation gate.

## Bài 4 · Prompt caching

1. Hit rate hoà vốn với Sonnet 5.5 là **`20.8%`** ở TTL 5 phút và **`51.3%`** ở TTL 1 giờ. Chỉ nên trả thêm cho TTL 1 giờ khi khoảng cách giữa các lần gọi dùng chung prefix nằm trong khoảng 5–60 phút (ví dụ traffic thưa hoặc phiên hội thoại cách quãng) và hit rate kỳ vọng vượt xa `51.3%`.
2. Prefix cache chỉ khớp liên tục từ đầu prompt; khi đưa `order_id` lên đầu, mỗi đơn hàng tạo ra một prefix khác nhau ngay từ những token đầu tiên nên cache miss liên tục (mô phỏng 10 request chỉ đạt **2 hit / 8 miss**), buộc hệ thống trả cache write premium (`1.25×` hoặc `2.0×`) mà gần như không tận dụng được cache read.
3. Khi hit rate đạt 80%, output (`500` tokens = `$0.00500`) chiếm **`49.8%`** tổng chi phí mỗi request (`$0.01004`). Đòn bẩy tiếp theo là **tối ưu độ dài output** (prompt yêu cầu trả lời ngắn gọn, dùng structured output súc tích, đặt `max_tokens` hợp lý) hoặc dùng model nhỏ hơn cho các bước sinh text dài.
4. (tuỳ chọn) Lab chạy offline nên chưa đo trực tiếp trên `llama.cpp`; về nguyên lý, đặt prefix ổn định lên đầu giúp tái sử dụng KV cache của prompt prefix, tăng cache hit rate và giảm đáng kể time-to-first-token (TTFT).

## Bài 5 · Semantic-cache trap

1. Ở ngưỡng **`0.85`**, có **8 hits** thì tới **7 false hits**, tương ứng false-hit rate **`88%`**. Một false hit trả nhầm trạng thái đơn hàng, số điện thoại hoặc mã giảm giá của khách khác cho người hỏi — gây sai nghiệp vụ nghiêm trọng và rủi ro lộ dữ liệu khách hàng.
2. Tăng ngưỡng lên **`0.95`** không phải lời giải tốt vì số hits tụt về **0** (`0 hits`), bỏ lỡ toàn bộ các câu paraphrase hợp lệ (điểm similarity từ `0.509` đến `0.924` trong tập thử), làm semantic cache mất hoàn toàn tác dụng tiết kiệm chi phí.
3. `entity_guard` hiện dựa trên chữ số nên sẽ bỏ sót các khác biệt về **từ phủ định/trái nghĩa** ("có" vs "không", "được" vs "chưa"), **thời gian viết bằng chữ** ("hôm nay" vs "ngày mai", "thứ hai" vs "chủ nhật"), hoặc **tên riêng/sản phẩm/địa phương không có số** ("Hà Nội" vs "TP.HCM", "gói Pro" vs "gói Basic").
4. (tuỳ chọn) Với embedding ngữ nghĩa thật, paraphrase có điểm cao hơn nhưng các câu near-miss có cùng cấu trúc ngữ pháp và chỉ khác vài ký tự số cũng vẫn cho cosine similarity rất cao; vì vậy vẫn bắt buộc phải kết hợp `entity_guard` hoặc metadata filter chứ không thể chỉ dựa vào ngưỡng similarity.

## Bài 6 · Log sampling

1. Mức giảm volume đo được là **`5.9x`** (từ `50,000` log xuống `8,538` log; chi phí `1M` log/ngày giảm từ `$2.10`/ngày xuống `$0.36`/ngày). Thấp hơn mức "10–100×" trên slide vì tập giả lập có tỷ lệ sự cố cao (~2% ERROR, ~5% WARN, ~3% chậm > 10s, ~1% cost > `$1` khiến khoảng 10% số trace được giữ 100%), và trace bình thường vẫn giữ 10% INFO.
2. Dùng chung một `bucket(trace_id)` để quyết định giữ/bỏ theo **toàn bộ trace**. Nếu random độc lập cho từng log, cùng một trace sẽ bị rụng mất các bước trung gian và không thể dựng lại đầy đủ ngữ cảnh khi điều tra lỗi.
3. Head sampling quyết định ngay từ đầu request khi chưa biết độ trễ cuối cùng hay tổng chi phí loop, nên sẽ bỏ sót các **trace chạy chậm (> 10s)** và các **cost outlier (> $1)**.
4. Để debug pattern bình thường mà không vỡ ngân sách, giữ một tỷ lệ tail/head sampling cố định nhỏ cho traffic ổn định (ví dụ 1–5% trace bình thường), hoặc bật rule lấy mẫu động có giới hạn quota (rate-limited / time-boxed debug rule theo `feature` hoặc `tenant` cụ thể).

## Bài 7 · Cut-validation gate

1. Ứng viên rẻ nhất là **`100% Haiku 5.5`** (`cut_haiku_only.json`, cost thay đổi **`-94%`**), nhưng bị loại vì **eval score = `0.818`** vi phạm cả hai kiểm tra chất lượng: dưới ngưỡng tối thiểu `0.90` (`eval_below_min`) và tụt `0.102` so với baseline `0.920`, vượt mức giảm tối đa `0.02` (`eval_regression`).
2. Để giữ phần lớn khoản tiết kiệm của self-hosted mà vẫn qua SLO `p95 TTFT <= 800 ms`, có thể giữ **warm pool** tối thiểu (1 instance nhỏ thường trực hoặc scale theo lịch giờ cao điểm/thấp điểm thay vì về 0), hoặc định tuyến tạm traffic đầu giờ sang API serverless trong lúc instance self-hosted khởi động xong (warm-up fallback).
3. Gate bắt buộc phải FAIL khi cost không giảm (`cut_prefix_order_id_first.json` làm cost tăng **`+11%`**) vì mục tiêu của lần thay đổi là cắt giảm chi phí mà vẫn giữ chất lượng; nếu tăng cost thì thay đổi đó đi ngược lại mục tiêu FinOps và làm tệ hơn baseline.
4. Gắn script này vào **CI/CD pipeline** (chạy bắt buộc trước khi merge/deploy thay đổi router, model hoặc prompt) và bước **canary gate** trước khi rollout 100%. Chỉ Tech Lead / Service Owner phối hợp cùng SRE/FinOps (có ghi nhận lý do và lịch rollback/sửa lỗi) mới được quyền override trong trường hợp khẩn cấp.
