# Risk Register — Socratic AI (Workshop 2)

**Inputs:** PRD Day 17 (Socratic AI cho sinh viên CNTT VN, stack `gpt-4o-mini` + `socratic-guard` middleware + Langfuse) + burn rate Day 18 ($25K/mo, runway 12 tháng = $300K).

**Conversion baseline:** $25K = 1 tháng runway.

---

## R1 — Vendor risk: OpenAI rate limit cuối kỳ thi (Replika-style)

- **If** 5K MAU spike 10x trong 14 ngày thi cuối kỳ T6/2026 (peak 19h–23h), không có LiteLLM fallback, hit Tier 2 RPM cap `gpt-4o-mini`,
- **then** ~30% request fail trong peak, 800 user uninstall, post 1-star review viral group FB "Sinh viên CNTT VN" 200K members,
- **leading to** **-1.4 tháng runway** (refund Pro user + churn LTV + brand recovery + delay 1 trường paid pilot).
- **Likelihood (1–5):** 4 — predictable seasonal spike, đã thấy với ChatGPT mùa SAT
- **Impact (1–5):** 3 — đau, recover được trong 1 quý
- **Score = L × I = 12**

## R2 — Customer-facing AI risk: AI bịa kiến thức kỹ thuật (Air Canada-style)

- **If** sinh viên hỏi "complexity average case của hash table?" → AI bịa "O(log n)" thay vì O(1) (hallucination rate ~0.3% trên technical fact, không có RAG verifier), 50 sinh viên BKHN ghi vào bài thi cuối kỳ DSA,
- **then** 5 sinh viên post screenshot group FB tag founder + dean, Khoa CNTT BKHN ra public statement "Socratic AI không reliable cho coursework", 1 trường ban,
- **leading to** **-1.2 tháng runway** (mất pipeline BKHN ~$8K + 200 user churn × LTV $8 + brand recovery 6 tuần $15K = ~$30K).
- **Likelihood (1–5):** 3 — hallucination edge case, không phải mọi lượt nhưng inevitable trong 12 tháng
- **Impact (1–5):** 4 — mất 1 trường = -10% pipeline + cảnh báo ngành
- **Score = L × I = 12**

## R3 — Founder bandwidth risk: Solo founder ốm 3 ngày trùng launch week ⚠️

- **If** founder (solo CTO, bus factor = 1, người duy nhất biết deploy + OpenAI key + Stripe webhook + Langfuse config) ốm 3–5 ngày, đúng lúc OpenAI rotate API key hoặc Stripe webhook broken, không có on-call backup,
- **then** full outage 72h, 100% user không dùng được, 200 paid user request refund + cancel, miss demo investor cho Seed extension đã book lịch tuần đó,
- **leading to** **-2 tháng runway** ($600 refund + $2.2K MRR churn 6 tháng + $15K rebuild user trust + delay Seed extension milestone 1 quý → tăng dilution round sau).
- **Likelihood (1–5):** 5 — bus factor 1 + 12 tháng → CHẮC CHẮN xảy ra
- **Impact (1–5):** 4 — outage + investor optics = compound damage
- **Score = L × I = 20** ← **KILL ZONE**

---

## 2x2 Matrix (L × I)

```
Impact
  5 |  .   .   .   .   .
  4 |  .   .   R2  .  [R3] ← KILL ZONE (score 20)
  3 |  .   .   R1  .   .
  2 |  .   .   .   .   .
  1 |  .   .   .   .   .
     +---+---+---+---+---+
      1   2   3   4   5   → Likelihood

Quadrants:
  - Low L / Low I  → IGNORE
  - Low L / High I → PREPARE (insurance)
  - High L / Low I → MONITOR (process)
  - High L / High I → KILL ZONE (fix THIS WEEK)
```

| Risk | L | I | Score | Quadrant |
|------|---|---|-------|----------|
| R1 — Vendor (rate limit) | 4 | 3 | 12 | Monitor |
| R2 — Customer (hallucination) | 3 | 4 | 12 | Prepare |
| **R3 — Founder (bus factor)** | **5** | **4** | **20** | **KILL ZONE** |

---

## KILL ZONE → Priority cho Block 3: **R3 (Founder bus factor)**

**Tại sao R3 thắng dù chỉ 1 founder:**
- L = 5 không tránh được (con người sẽ ốm trong 12 tháng → xác suất = 1.0)
- Compound impact: outage + investor optics = nhân đôi damage
- R1 và R2 còn có thể survive bằng damage control; R3 là single-point-of-failure dạng cấu trúc

**3 actions cho Block 3 (sẽ làm tuần sau):**
1. **Runbook 1-page** trên Notion: deploy / rotate key / rollback / Stripe webhook check — cho 1 dev junior follow được không cần founder
2. **On-call backup**: hire 1 senior dev VN part-time 5h/tuần on-call standby ($300/mo) hoặc trade equity với 1 cofounder kỹ thuật
3. **Monitoring + auto-page**: Better Stack ($25/mo) → SMS alert founder + backup khi uptime < 99% / OpenAI 5xx > 5% / Stripe webhook fail

**Tổng mitigation cost: ~$325/mo. Risk avoided: -2 tháng runway = $50K. ROI = 12.8x trong 1 năm.**

---

*Output: file này (`risk_register.md`) → input cho Block 3 (mitigation playbook cho R3).*
