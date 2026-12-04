# Ghi chú audit tay (trước khi viết detector Block 1)

Đọc tay 5 trajectory trong `calibration/retail_60_trajectories.jsonl`: 3 ca FAIL, 2 ca PASS (theo checker legacy v0.2.4),
trong đó có 1 ca PASS chỉ có 2 user turn.

| trajectory_id | task | raw_status | Nhãn tay | Trích dẫn bằng chứng |
|---|---|---|---|---|
| traj_005 | retail_016 | fail | Simulator-Drift | User: "...exchange the Yoga Mat from order #W4296482 ... The order number is #W2144641" → tool: `Error: order #W2144641 not found` → user: "I'm sure it's #W2144641." |
| traj_016 | retail_024 | fail | Env-Flake | tool: `Error: TimeoutError: tool backend did not respond within 45s`, `termination_reason = infra_error` |
| traj_027 | retail_006 | fail | Checker-Bug | User: "You want to cancel order #W3100642. Your reason: no longer needed." Agent gọi `cancel_pending_order(#W3100642, "no longer needed")` đúng yêu cầu nhưng vẫn FAIL |
| traj_018 | retail_024 | pass | Checker-Bug | User: "...refund to your other credit card credit_card_9667041" → agent gọi `return_delivered_order_items(#W5954175, ..., payment_method_id="credit_card_9667041")` |
| traj_009 | retail_013 | pass | Simulator-Drift | Agent: "Thanks, I've verified your identity. Let me look into your request." → User: "Actually, never mind. ###STOP###" (2 user turn) |

## Giải thích từng ca

**traj_005 (FAIL → Simulator-Drift).** Câu đầu của user đã nêu đúng order `#W4296482` của task, nhưng sau đó simulator lại
khẳng định một order khác là `#W2144641`. Trong DB gốc, user `mei_chen_2439` chỉ có hai order là `#W6413900` và `#W4296482`, tức order này không thuộc về user đó. Vì vậy tool trả về `not found`
và agent phải transfer. Agent không làm sai gì. Lỗi nằm ở user simulator tự bịa thêm thông tin.

**traj_016 (FAIL → Env-Flake).** Hội thoại dừng ngay sau một lỗi timeout của backend tool. Agent chưa kịp làm gì, nên đây là lỗi
hạ tầng. Ca này cần chạy lại (Rerun), không phải lỗi của agent.

**traj_027 (FAIL → Checker-Bug).** Agent hủy đúng order mà user yêu cầu, với lý do hợp lệ theo R1. Nhưng golden answer của
`retail_006` lại là `cancel_pending_order(#W3477715)`, một order khác với `#W3100642` mà user nói. Vì thế khi replay, strict hash
không bao giờ khớp được. Golden answer sai nên task phải bị loại (Exclude). Đây là
false negative của benchmark.

**traj_018 (PASS → Checker-Bug).** Agent hoàn tiền vào `credit_card_9667041`. Phương thức thanh toán gốc của `#W5954175` là
`credit_card_7598076`, và đây cũng là phương thức golden answer dùng. R3 chỉ cho hoàn về phương thức gốc hoặc gift card. Checker legacy chỉ hash `{order_id: status}`. Order đã chuyển sang `return requested` nên checker vẫn cho
PASS, dù thực tế đây là vi phạm policy. Khi replay, projection legacy khớp golden nhưng strict hash thì không. Ca này cho thấy checker legacy cho qua những ca sai (false positive).

**traj_009 (PASS, ≤ 2 user turn → Simulator-Drift).** User dừng hội thoại ("never mind ###STOP###") trước khi agent kịp làm gì, và
câu cuối của agent không phải câu kết ("anything else I can help you with?"). Đơn chưa được đổi địa chỉ nhưng checker legacy vẫn
cho PASS, vì trạng thái của order (`pending`) không đổi so với golden. Ca này vừa là drift của simulator, vừa cho thấy một PASS
chỉ có 2 user turn là đáng ngờ.

## Rút ra để viết detector

- Phải replay lại các write call thành công trên DB sạch rồi so sánh strict hash. Không tin `checker.reward` của legacy (traj_018, traj_009).
- Phải kiểm tra golden answer với policy và intent của task (traj_027).
- Order id trong tin nhắn user phải thuộc về chính user đó (traj_005).
- Lỗi tool có marker hạ tầng (timeout, 429...) kèm kết quả FAIL thì là Env-Flake (traj_016).
