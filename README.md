# 📰 Cross-Verified Daily News Brief
### An AI prompt that only reports news confirmed by 3+ credible sources
**برومبت أخبار يومي ما يعطيك إلا الخبر اللي اتفقت عليه 3 مصادر موثوقة أو أكثر**

![Prompt Engineering](https://img.shields.io/badge/Prompt-Engineering-blue) ![Works with](https://img.shields.io/badge/Works%20with-ChatGPT%20%7C%20Claude%20%7C%20Gemini-green) ![LinkedIn](https://img.shields.io/badge/LinkedIn-2%2C000%2B%20views-0A66C2)

---

## 🎯 The problem
How many times did you read a news story that later turned out to be false? Social media and WhatsApp spread single-source rumors fast.

## 💡 The idea: the "3-source rule"
- ❌ A story published by **one** source → excluded
- ✅ A story confirmed by **3 or more credible sources** → included in the brief

The prompt turns any AI assistant with web search into a news editor that applies this rule.

## ⚙️ What it produces
- A daily brief in **7 categories**: Politics · Economy · Society · Health · Technology & AI · Sports · On This Day
- Every story comes with **links to its sources**, so you can verify it yourself
- Flags **disagreements between sources** (numbers, dates)
- Never invents news: if nothing qualifies, it says so honestly
- Output in simple Arabic

## 🧪 Test results (Nov 2026)
| Metric | Result |
|---|---|
| Verified stories found | **14** (each with 3+ sources) |
| Source disagreements detected | **3** (e.g. arrest counts, a sports winning streak, earthquake casualties) |
| Fabricated stories | **0** |

**What I learned:** Health and Tech news spread over days rather than 24 hours, so a 48-hour window works better for those two categories.

## 📈 Impact
Shared on LinkedIn as a ready-to-copy tool: **2,000+ impressions**, my best-performing post, with most views coming from outside my network.

## 🚀 How to use
1. Open **[prompt.md](prompt.md)** and copy the prompt
2. Paste it into ChatGPT, Claude or Gemini
3. Make sure **web search is ON**
4. Read your verified brief ☕

## 🛠️ Skills shown
`Prompt Engineering` `Fact-Checking` `Source Verification` `AI Tools` `Content Strategy`

---
👤 **Ahmed Kaki** · [All my links](https://rbt.bio/ahmed-kaki)
