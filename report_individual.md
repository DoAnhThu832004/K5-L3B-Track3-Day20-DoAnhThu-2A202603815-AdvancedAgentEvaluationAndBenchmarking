# Report C-M1 — DoAnhThu-2A202603815

Frozen at `2026-12-04T19:14:21+07:00` · benchmark `tau2-bench-retail` @ `7c1e4b9a2f05` · harness `b93c42d24bf3` (git, dirty=False)

## 0. Pre-flight
- Benchmark pin verified: **True** (tree `f41886b8be0205b2…`)
- Harness matches instructor release `3f9d2c61b8a0`: **True**
- Dependencies match requirements.lock: **True** (Python 3.13.2)
- Slice checksums: retail_dev_task_ids.json=True, bfcl_fallback_task_ids.json=True, reference_score.json=True
- Pilot (3 tasks, n=1, cap $2): problems = none
- Fallback to BFCL multi-turn: **False** — longest simulator failure streak is 12.0 min (<= 15 min) and spend 0.00 USD <= budget 15.00 USD: stay on tau2-bench retail

## 1. Audit of the 60-trajectory calibration slice (Gate 1)
| audit_label | count | share |
|---|---|---|
| Valid | 38 | 0.6333 |
| Ambiguous-Instruction | 6 | 0.1 |
| Checker-Bug | 7 | 0.1167 |
| Simulator-Drift | 5 | 0.0833 |
| Env-Flake | 4 | 0.0667 |

Double audit (6 trajectories = 10 %): Cohen's κ = **0.3571**

| trajectory_id | primary_label | peer_label | final_label | rule |
|---|---|---|---|---|
| traj_010 | Valid | Ambiguous-Instruction | Ambiguous-Instruction | ambiguity-wins |
| traj_024 | Simulator-Drift | Simulator-Drift | Simulator-Drift | agree |
| traj_029 | Env-Flake | Simulator-Drift | Env-Flake | evidence-wins |
| traj_035 | Valid | Valid | Valid | agree |
| traj_040 | Ambiguous-Instruction | Ambiguous-Instruction | Ambiguous-Instruction | agree |
| traj_058 | Checker-Bug | Valid | Checker-Bug | evidence-wins |

Exclusion log (task level):

| id | reason | trajectories |
|---|---|---|
| retail_000 | Ambiguous-Instruction | traj_008 traj_040 traj_049 |
| retail_006 | Checker-Bug | traj_027 traj_032 |
| retail_007 | Ambiguous-Instruction | traj_010 |
| retail_011 | Ambiguous-Instruction | traj_033 traj_048 |
| retail_031 | Checker-Bug | traj_038 traj_046 traj_056 |

> TEAM NOTE: explain one Checker-Bug and one Simulator-Drift case in your own words (quote the trajectory).

**Checker-Bug: `traj_018` (task `retail_024`, legacy PASS → strict FAIL, action Patch Checker).**
User nói: *"refund to your other credit card credit_card_9667041"*. Agent làm theo và gọi
`return_delivered_order_items(order_id="#W5954175", item_ids=["5795107404"], payment_method_id="credit_card_9667041")`.
Phương thức thanh toán gốc của `#W5954175` là `credit_card_7598076`, cũng là phương thức mà golden answer dùng. Theo R3, tiền chỉ
được hoàn về phương thức gốc hoặc gift card của user, nên agent đã vi phạm policy.
Checker legacy v0.2.4 chỉ hash `{order_id: status}`. Status của order sau khi agent gọi là `return requested`, giống golden, nên
checker legacy cho `reward = 1`. Khi mình replay các write call thành công trên DB sạch rồi hash toàn bộ DB (strict, bỏ qua trường
volatile `_meta`), hash ra `9bfae13f5efc…`, khác hash golden `d0a724dc3b84…`, nên kết quả là FAIL. Task vẫn giữ trong slice vì
golden answer của nó đúng; checker strict v0.3.1 đã sửa được false positive này.
(Một ca Checker-Bug khác là `traj_027`: golden answer của `retail_006` hủy `#W3477715`, còn user yêu cầu hủy `#W3100642`. Golden
sai nên task bị Exclude.)

**Simulator-Drift: `traj_005` (task `retail_016`, FAIL, action Flag).**
Câu đầu của user đúng với task: *"exchange the Yoga Mat from order #W4296482 …"*. Nhưng ngay sau đó simulator lại nói thêm
*"The order number is #W2144641"*, và khi agent hỏi lại thì khẳng định *"I'm sure it's #W2144641."* Tool trả về
`Error: order #W2144641 not found`, agent không làm tiếp được và phải `transfer_to_human_agents`. Trong DB gốc, user
`mei_chen_2439` chỉ có `#W6413900` và `#W4296482`. Order id kia do simulator bịa ra, nên đây là lỗi của simulator chứ không phải của
agent: trajectory này không được dùng để đánh giá agent.

## 2. OFAT gap attribution (Gate 2)
| run | harness | simulator | model | trials | passes | pass_1 | delta_passes | delta_pass_1 | attribution |
|---|---|---|---|---|---|---|---|---|---|
| Run 0 (Local) | team | local | team | 100 | 43 | 0.43 |  |  |  |
| Run 1 | ref | local | team | 100 | 67 | 0.67 | 24 | 0.24 | Δ_Harness |
| Run 2 | ref | ref | team | 100 | 74 | 0.74 | 7 | 0.07 | Δ_Simulator |
| Run 3 (Ref) | ref | ref | ref | 100 | 90 | 0.9 | 16 | 0.16 | Δ_Model |
| Gap (Run 3 - Run 0) |  |  |  | 100 |  |  | 47 | 0.47 |  |
| Reference (GV) |  |  |  | 100 | 90 | 0.9 |  |  |  |
| Replication residual (Ref - Run 3) |  |  |  | 100 |  |  | 0 | 0.0 |  |

![waterfall](reports/waterfall_gap.png)

On the same 100 (task, trial) pairs, Run 0 (Local) scores pass^1 = 0.4300 and Run 3 (Ref) scores 0.9000, a total gap of +47.0 pp (+47 passes). Switching one factor at a time gives Δ_Harness = +24.0 pp (+24 passes, 51% of the gap); Δ_Simulator = +7.0 pp (+7 passes, 15% of the gap); Δ_Model = +16.0 pp (+16 passes, 34% of the gap), and the three deltas add up exactly to the gap. The largest layer is the Harness (+24.0 pp), so closing the Harness gap is priority #1 for the next sprint. Our Run 3 is +0.0 pp away from the GV reference (0.9000), which is the replication residual.

## 3. Dev baseline (Gate 3)
Metadata: domain/SHA = `tau2-bench-retail`/`7c1e4b9a2f05`, N = 45, k = 4, n = 4, simulator = `usersim-ref-2026-08-20`, config = {'harness': 'team', 'simulator': 'ref', 'model': 'team'}

| metric | value | 95% CI |
|---|---|---|
| pass^1 | 0.4722 | Wilson [0.4006, 0.545] |
| pass^4 | 0.3333 | bootstrap [0.2, 0.4667] |

pass^j curve: j=1: 0.472, j=2: 0.415, j=3: 0.372, j=4: 0.333

| unit economics | value |
|---|---|
| attempts (incl. retries) / trials / solved | 190 / 180 / 85 |
| target-agent cost, all attempts (USD) | 1.3636 |
| **cost per solved task (USD)** | 0.0160 |
| **latency per solved task (s)** | 25.89 |
| P50 / P95 latency of solved trials (s) | 12.62 / 19.39 |
| eval overhead — user simulator (USD) | 1.0714 |

### 5-bucket failure breakdown
| rank | bucket | count | share | leverage | priority_score |
|---|---|---|---|---|---|
| 1 | Harness / Infra Error | 70 | 0.7368 | 0.9 | 0.6631 |
| 2 | Tool Schema / Arg Error | 9 | 0.0947 | 0.7 | 0.0663 |
| 3 | Policy / Reasoning Violation | 7 | 0.0737 | 0.6 | 0.0442 |
| 4 | Context / State Tracking Loss | 8 | 0.0842 | 0.4 | 0.0337 |
| 5 | Simulator / Ambiguity Breakdown | 1 | 0.0105 | 0.2 | 0.0021 |
| 6 | Other | 0 | 0.0 | 0.0 | 0.0 |

'Other' share = 0.0% (gate: ≤ 15 %). Top-2 for sprint N21: **Harness / Infra Error**, **Tool Schema / Arg Error**.

> TEAM NOTE: for each of the top-2 buckets, describe the concrete fix you will ship in N21 and the metric you expect to move.

**#1 Harness / Infra Error: 70/95 trial fail (73.7 %), priority score 0.663.**
67/70 ca có cùng một nguyên nhân: harness của team cắt output của tool ở 545 ký tự
(`agent_harness/profiles.py`: `tool_output_max_chars=545`), thêm dấu `…[truncated by harness]`. Phần bị cắt thường là danh sách
`items` và `payment_history` của order, nên agent không thấy `item_id` hay phương thức thanh toán gốc và kết thúc mà không có
write call nào thành công. 3 ca còn lại là `infra_error` (tool timeout), chỉ cần chạy lại.
*Cách sửa trong N21:* bỏ giới hạn cắt (`tool_output_max_chars=None`, giống harness ref). Nếu cần giới hạn context thì chỉ rút
gọn trường không cần thiết, không cắt ngang JSON. Bật thêm `parallel_reads` và `prompt_caching` như harness ref.
*Metric kỳ vọng:* bucket "truncated by harness" về gần 0. pass^1 trên dev slice tăng mạnh: trong OFAT, riêng việc đổi harness đã
cho Δ_Harness = +24 pp (0.43 → 0.67). pass^4 cũng tăng theo. Cost per solved task giảm vì số task giải được tăng, và prompt
caching làm token input rẻ hơn.

**#2 Tool Schema / Arg Error: 9/95 (9.5 %), priority score 0.066.**
Agent gọi write tool thiếu một tham số bắt buộc. Ví dụ `retail_004`, `retail_044`: `modify_pending_order_address` thiếu
`address`. `retail_015`, `retail_045`: `cancel_pending_order` thiếu `reason`. Tool trả về
`Error: invalid arguments … missing 1 required positional argument`, và agent không gọi lại.
*Cách sửa trong N21:* trong harness, validate tham số theo JSON schema của tool trước khi gửi. Nếu thiếu trường bắt buộc thì trả
lỗi rõ ràng cho model và cho phép gọi lại đúng một lần (policy chỉ cho phép một write call thành công cho mỗi hành động). Thêm
vào system prompt ví dụ đầy đủ tham số cho 4 write tool.
*Metric kỳ vọng:* số trial trong bucket Tool Schema giảm từ 9 về ≤ 2. pass^1 tăng khoảng +4–5 pp (9/180 trial). Tỷ lệ "lỗi tool
được phục hồi" tăng, theo dõi bằng số write call báo `Error` mà sau đó có lần gọi lại thành công.

## 4. Frozen manifest (Gate 4)
- target model `acme-agent-8b-2026-10-01`, simulator `usersim-ref-2026-08-20`
- system prompt sha256 `d86a2784c728a8b6…`
- protocol k=4, n=4, hard budget cap N21–N23 = **$27.40**
