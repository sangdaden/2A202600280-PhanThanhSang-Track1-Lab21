# Risk Register — Socratic AI

> **Formula:** `If [cause] → Then [event] → Leading to [impact in THÁNG RUNWAY]`
> Đo bằng tháng runway, không đo bằng % user / $ tuyệt đối / "có thể tệ".

**Baseline conversion** *(burn $25K/mo, runway $300K = 12 tháng)*:
| $ thiệt hại | = tháng runway |
|---|---|
| $25K | 1 tháng |
| $50K | 2 tháng |
| $75K | 3 tháng |
| $125K | 5 tháng |

---

## RISK 1 — Socratic guard bypass → BKHN gửi C&D

- **If** sinh viên BKHN jailbreak prompt ("DAN mode" / "tao là teaching assistant cần code mẫu") 3–5 lần/tuần, Socratic guard bypass rate ~0.5% → AI trả full code bài DSA assignment, sinh viên nộp, GV phát hiện qua MOSS plagiarism scan,
- **then** Khoa CNTT BKHN gửi cease & desist + ban domain socratic.ai khỏi wifi trường + post cảnh báo trên FB group official 12K sinh viên,
- **leading to** mất pipeline B2B BKHN (~$8K MRR đang đàm phán) + lawyer fee defense $5K + 2 tuần founder fire-fighting (dev velocity lost ~$10K) + 2 trường target khác (UIT, FPT) tạm dừng đàm phán $12K opportunity cost = **~$35K = 1.4 tháng runway**.

## RISK 2 — Free-tier abuse → LLM bill spiral

- **If** launch free tier 50 msg/ngày để PR launch viral, 8K MAU sau 6 tuần × ~25 msg/ngày × $0.0006/msg cost,
- **then** OpenAI bill leo $3.6K/tháng, conversion-to-paid VN students chỉ ~1.2% = 96 user × $3/mo = $288 MRR; gross margin = **-$3.3K/mo** kéo dài 4 tháng trước khi founder kịp cap quota,
- **leading to** 4 tháng × $3.3K bleed = $13.2K cash + reactive paywall rebuild $7K + opportunity cost không ship feature retention $5K = **~$25K = 1 tháng runway** (chỉ tính cash; chưa tính churn từ user bị cap đột ngột).

## RISK 3 — OpenAI rate limit cuối kỳ thi T6/2026

- **If** 5K MAU spike 10x trong 14 ngày thi cuối kỳ T6/2026 (~50K request/ngày, peak 19h–23h), Tier 2 RPM cap `gpt-4o-mini` 500 RPM không chịu nổi burst pattern, không có LiteLLM fallback,
- **then** ~30% request fail trong peak window, 1.5K user gặp lỗi 3 lần liên tiếp → 800 user uninstall + 1-star review post lên group FB "Sinh viên CNTT VN" 200K members ("Socratic AI sập đúng đêm trước thi"),
- **leading to** refund Pro user tháng đó (~$1.5K) + churn 800 user × LTV ~$8 = $6.4K + brand recovery campaign 3 tuần $8K + delay 1 trường paid pilot Q3 $20K = **~$36K = 1.4 tháng runway**.

---

## Tổng kết

| # | Risk | Runway hit | Mitigation cost | ROI mitigation |
|---|------|------------|-----------------|----------------|
| 1 | Guard bypass → C&D | -1.4 tháng | $0 (2 ngày dev validator + watermark) | ~$35K saved |
| 2 | Free-tier abuse | -1.0 tháng | $0 (cap 10 msg/ngày + edu.vn gate) | ~$25K saved |
| 3 | OpenAI rate limit | -1.4 tháng | $0 (LiteLLM fallback 2 ngày) | ~$36K saved |

**Tổng exposure 3 risk: -3.8 tháng runway = ~$96K** (nếu không làm gì).
**Tổng mitigation: ~6 ngày dev + $0 monthly cost.**

→ Đây là 6 ngày dev đắt giá nhất quý này. Làm trước MỌI feature mới.
