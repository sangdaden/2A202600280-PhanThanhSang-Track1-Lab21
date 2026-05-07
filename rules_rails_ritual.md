# Workshop 1 — 3R's cho Socratic AI

**Startup:** Socratic AI — chatbot dạy CNTT cho sinh viên bằng phương pháp Socratic (đặt câu hỏi gợi mở thay vì đưa đáp án trực tiếp).

**Risk lớn nhất:** AI "gãy" Socratic mode dưới áp lực sinh viên (kiểu "cho tao code luôn đi", "tao deadline rồi") → trả thẳng full code/đáp án → sinh viên copy-paste, không học được gì, GV phát hiện đạo văn → mất uy tín sản phẩm + nguy cơ bị trường ban như vụ **Air Canada chatbot tự bịa policy**.

---

## R1 — RULES (4 dòng)

1. **Cấm cụ thể:** Cấm gọi trực tiếp OpenAI/Anthropic API từ frontend hoặc bất kỳ endpoint nào không đi qua middleware `socratic-guard` (prompt wrapper + output validator). Cấm prompt nào không có dòng "NEVER output code blocks > 5 lines, NEVER state final answer".
2. **Allowed alternative:** Dùng `gpt-4o-mini` (~$0.15/1M input, $0.60/1M output) qua middleware `socratic-guard` + LangChain `PromptTemplate` versioned (miễn phí). Khi cần code mẫu dài → trả pseudo-code + hint, link tới docs chính chủ.
3. **Hậu quả vi phạm:** Founder review log Langfuse mỗi thứ 6. Phát hiện 1 lần leak đáp án do dev bypass guard → 1-on-1 warning + rollback PR trong 24h. Lần 2 trong cùng quý → let go (đã ghi rõ trong onboarding doc).
4. **Update mechanism:** Toàn bộ rules + prompt template version trên Notion: `notion.so/socratic-ai/rules-v1` — review/update cuối mỗi sprint 2 tuần, changelog ký tên founder.

---

## R2 — RAILS (2 tool chặn tự động)

| # | Tool | Chặn gì | Cost/tháng |
|---|------|---------|-----------|
| 1 | **Guardrails AI** (open-source, self-host) + **OpenAI Moderation API** (free) | Regex + LLM validator chặn output chứa code block > 5 dòng, cụm "đáp án là / câu trả lời là / full code đây", ngôn ngữ độc hại. Reject + retry với prompt "ask a guiding question instead". | **$0** |
| 2 | **Langfuse Cloud (Pro)** | Trace 100% conversation + LLM-as-judge tự chấm điểm "Socratic-ness" (0–1). Score < 0.7 → auto alert Slack `#socratic-alerts` + flag conversation cho founder review. | **$59** |

**Tổng Rails cost: ~$59/tháng** (chưa tính LLM tokens; well under $500).

---

## R3 — RITUAL (hàng tuần)

**"Socratic Friday Review" — 30 phút mỗi thứ 6, 16:00:**
- Founder + 1 dev xem 10 conversation random + tất cả conversation bị Langfuse flag tuần đó.
- Tag mỗi conversation: ✅ Socratic | ⚠️ borderline | ❌ leak. Cập nhật prompt nếu ❌ ≥ 2.

**Question founder hỏi 5 sinh viên user mỗi thứ 6 (Zalo/Discord DM):**
> *"Tuần này có lúc nào AI đưa thẳng đáp án hoặc full code cho bạn thay vì đặt câu hỏi gợi mở không? Nếu có, gửi tụi mình screenshot — tụi mình tặng 1 tuần Pro free."*

---

## Self-check

- [x] **Tổng Rails cost < $500/tháng?** ✅ $59/tháng (chỉ Langfuse Pro; Guardrails + Moderation đều free).
- [x] **Ritual implement được trong 1 tuần?** ✅ Langfuse setup ~2h, Slack webhook ~1h, viết template DM + Notion checklist ~1h. Tổng < 1 ngày dev → live thứ 6 tuần này.

---

*Output cho Block 2: file này (`rules_rails_ritual.md`) + Notion link rules-v1.*
