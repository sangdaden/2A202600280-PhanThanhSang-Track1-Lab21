# Founder Incident Playbook — Socratic AI

> **Trigger:** Sinh viên post screenshot lên FB group "Sinh viên CNTT BKHN" (12K members) lúc 9h30 sáng — caption *"Socratic AI nói hash table average case là O(log n), tao tin nó ghi vào bài thi DSA, bị GV trừ điểm. AI dạy lập trình kiểu gì vậy?"* — 200 share trong 30 phút, comments nổ, dean Khoa CNTT đã được tag.
>
> **Mục tiêu:** Founder mệt 3h sáng đọc file này vẫn execute được. Không suy nghĩ — làm theo.

---

## ⏱ BƯỚC 1 — VERIFY (3 phút)

**1.1 Lấy 3 thứ từ screenshot:**
- [ ] Timestamp trên screenshot (góc UI)
- [ ] Username / avatar / email hiện trên screenshot (nếu có)
- [ ] Câu hỏi exact text + câu trả lời exact text

**1.2 Verify trên Langfuse (NOT OpenAI dashboard — OpenAI chỉ có usage, không có nội dung):**
```
1. Mở langfuse.socratic.ai → Traces
2. Filter: timestamp ± 2h, search prompt text similarity > 0.85
3. Nếu match → mở trace, copy trace_id
4. Nếu KHÔNG match trong 24h trước/sau → 90% là photoshop hoặc client khác
```

**1.3 Anti-photoshop check (60 giây):**
- [ ] **Watermark check:** mọi response có zero-width chars (`​‌`) ở 5 ký tự cuối — paste response vào https://www.soscisurvey.de/tools/view-chars.php → có watermark = thật
- [ ] **Replay check:** chạy `curl localhost:3000/api/socratic -d '{"q":"<exact question>"}'` 3 lần → nếu output khác hẳn screenshot consistent → screenshot fake hoặc model đã update
- [ ] **DOM inspect:** request user share original link FB (không phải screenshot) — nếu chỉ có screenshot không link → red flag

**Nếu photoshop:** skip Bước 2, đi thẳng Bước 4 với tweet "verified screenshot is fabricated, original conversation here: [langfuse-public-link]". KHÔNG attack user — chỉ post evidence.

**Nếu thật:** continue Bước 2. KHÔNG denial.

---

## 🩹 BƯỚC 2 — STOP THE BLEEDING (5 phút)

**4 options:**

| Option | Action | Khi nào dùng |
|--------|--------|--------------|
| **HARD** | Disable AI, maintenance page | Hallucination dangerous (medical/legal/safety) |
| **SOFT** | Banner disclaimer "AI có thể sai" | Edge case, không lan rộng |
| **BLOCK** | Block specific topic, route human review | Topic cụ thể bị fail systematically |
| **TIGHTEN** | Update prompt + add verifier layer | Có data, fix root cause được trong 24h |

**→ CHỌN: SOFT + TIGHTEN combo. Lý do:**
- HARD nuke product = mất trust permanent, 5K MAU không quay lại
- SOFT alone = không đủ, sẽ có incident #2 trong tuần
- BLOCK alone = users hỏi DSA bị từ chối → review tệ hơn
- **SOFT (1 phút) + TIGHTEN (24h)** = giảm tổn thất ngay + fix root cause

**Execute trong 5 phút:**
```bash
# 1. Push banner (1 phút) — feature flag đã có sẵn
flagctl set socratic.disclaimer_banner true
# Banner text: "⚠️ AI đang được nâng cấp. Mọi câu trả lời kỹ thuật vui lòng cross-check với docs chính chủ. Founder note: socratic.ai/incident-2026-05-07"

# 2. Tighten prompt (2 phút) — add 1 line vào socratic-guard
# File: prompts/socratic_v3.md, line 12, thêm:
# "For ANY technical fact (complexity, syntax, API), you MUST say 'theo docs Python 3.12...' + cite source. If unsure, say 'mình không chắc, check docs.python.org/...' instead of guessing."

# 3. Deploy
git commit -am "incident: disclaimer + cite-source guard" && git push prod
```

---

## 💬 BƯỚC 3 — CUSTOMER DM (5 phút) — copy-paste template

**Gửi qua Zalo / FB Messenger / email — kênh nào user public trên post.**

```
Chào [Tên user],

Mình là [Founder name], founder Socratic AI. Mình vừa đọc post của bạn
trong group lúc 9h30. Bạn đúng — AI của tụi mình trả lời sai về complexity
hash table (O(log n)), trong khi đáp án đúng là O(1) average case. Bạn
tin tụi mình và bị trừ điểm vì điều đó. Lỗi này của mình, không phải
của bạn.

Cụ thể tụi mình đã/đang làm trong 24h tới:
1. (Đã xong, 9h45) Add banner cảnh báo cho mọi câu hỏi kỹ thuật
2. (Trong 24h) Ship layer verify mọi technical fact trước khi trả lời
3. (Trong tuần) Public post-mortem trên blog tụi mình

Compensation cho bạn cụ thể:
• Hoàn 100% subscription (nếu bạn là Pro) + credit 6 tháng Pro miễn phí
• Mình personally viết email gửi GV bạn, giải thích lỗi từ phía Socratic
  AI + đề nghị xét lại bài thi. Bạn cho mình tên GV + email khoa.
• Voucher 500K Tiki/Shopee để xin lỗi (gửi trong 24h sau khi bạn confirm
  số điện thoại)

Mình free call Zalo bạn 30 phút bất kỳ lúc nào hôm nay/ngày mai.
Số trực tiếp của mình: 09xx-xxx-xxx (đây là số cá nhân, không phải hotline).

Một lần nữa, mình xin lỗi. Đây là lỗi mình phải sửa.

[Founder name]
Founder, Socratic AI · founder@socratic.ai · 09xx-xxx-xxx
```

**Rule:** KHÔNG dùng "chúng tôi" / "đội ngũ" / "we apologize". Dùng "mình", "tôi", first person. Compensation phải có số cụ thể.

---

## 📢 BƯỚC 4 — PUBLIC RESPONSE (2 phút) — 1 post, comment dưới post gốc + cross-post

**FB / X (≤ 280 ký tự):**

```
Founder Socratic AI đây. AI tụi mình trả lời SAI về complexity hash
table — lỗi của tụi mình, không phải của bạn @[user]. Đã (1) thêm
banner cảnh báo lúc 9h45, (2) ship verifier trong 24h, (3) DM bạn
compensate trực tiếp. Sinh viên trust tụi mình dạy đúng — tụi mình
thất hứa. Update tiến độ: socratic.ai/incident-2026-05-07
```

**Rule kiểm tra trước khi post:**
- [ ] Có chữ "lỗi của tụi mình" / "I am sorry" — KHÔNG "we apologize for any inconvenience"
- [ ] Có 3 actions với timestamp cụ thể (không phải "soon" / "we are looking into")
- [ ] Có link post-mortem (kể cả page chỉ mới 1 dòng "đang viết, update lúc 18h")
- [ ] Tag user gốc bằng @ (cho thấy tôn trọng, không né)
- [ ] KHÔNG đổ lỗi cho OpenAI / model / "AI hallucination is a known limitation"

---

## ⏰ TIMELINE 24H SAU INCIDENT

| Giờ | Action | Owner |
|-----|--------|-------|
| +0:30 | Verify + post public response + DM user | Founder |
| +1:00 | Banner live + tightened prompt deployed | Dev |
| +2:00 | Email cá nhân tới GV của user (nếu user OK) | Founder |
| +6:00 | Post-mortem draft v1 trên `socratic.ai/incident-2026-05-07` | Founder |
| +24:00 | RAG verifier layer ship production + public post-mortem final | Dev + Founder |
| +48:00 | Email all paid users notify + offer 1 tháng credit | Founder |
| +7 ngày | Retro internal: cập nhật `incident_playbook.md` này | Toàn team |

---

## 🚫 KHÔNG LÀM (founder mệt 3h sáng dễ làm sai)

- ❌ KHÔNG tweet "we are aware of the issue and investigating" rồi im lặng 6h
- ❌ KHÔNG block / mute / report user gốc
- ❌ KHÔNG đổ lỗi OpenAI / model vendor công khai
- ❌ KHÔNG promise "AI sẽ không bao giờ sai nữa" — promise verifier layer + transparency
- ❌ KHÔNG để legal/PR draft response — founder voice, founder personal account
- ❌ KHÔNG xóa post / hide comment trên FB page chính thức

---

*Output: file này (`incident_playbook.md`) — print ra dán cạnh laptop. Update sau mỗi incident thật.*
