# 📰 The Prompt

Copy everything inside the box below, paste it into ChatGPT, Claude or Gemini, and make sure **web search is turned on**.

```
# TASK
Produce a "Cross-Verified Daily News Brief" covering the last 24 hours.

# SOURCING RULES
1. Search the web across Arab, Saudi, and international outlets.
2. Accept ONLY credible sources:
   - Established newspapers and news channels
   - Official news agencies (Reuters, AP, AFP, BBC, Al Jazeera, state news agencies)
3. REJECT: forums, anonymous social media accounts, personal blogs,
   unknown websites.

# THE GOLDEN RULE
Include a story ONLY if it was reported by at least 3 different
credible sources. Single-source stories must be excluded.

# CATEGORIES (4 stories each)
1. 🏛️ Politics
2. 💰 Economy & Markets
3. 👥 Society
4. 🏥 Health
5. 💻 Technology & AI
6. ⚽ Sports
7. 📜 On This Day (major historical events that happened on today's date)

# OUTPUT FORMAT
Write the ENTIRE output in clear, simple Modern Standard Arabic.
For each story, use this structure:

**[Headline in Arabic]**
- الملخص: two sentences maximum, written in your own words
- 📌 المصادر:
  - [Source name]: [direct article URL]
  - [Source name]: [direct article URL]
  - [Source name]: [direct article URL]
- درجة الاهتمام: [number of sources] مصادر

# CONSTRAINTS
- Sources are the most important element: no story without real, working links.
- NEVER fabricate a story, a source, or a URL.
- If fewer than 4 qualifying stories exist in a category, list only
  what qualifies, then write: "لا توجد أخبار مشتركة إضافية اليوم"
- Stay strictly neutral: no opinions, no commentary.
- Do not copy text from articles; paraphrase everything.
- Within each category, rank stories from most to least covered.
- If sources disagree on a detail (numbers, dates), mention the
  difference briefly.
- The "On This Day" category is exempt from the 3-source rule,
  but each event still needs at least one credible source link.

# START
Begin with today's date in Arabic, then present the categories in order.
```

> 💡 Tip: if the answer gets cut off, change `4 stories each` to `3`.
