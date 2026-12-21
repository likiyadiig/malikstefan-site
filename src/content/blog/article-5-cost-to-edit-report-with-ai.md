---
title: "How Much Does It Cost to Edit a 100-Page Report With AI?"
description: I looked up what one real 100-page report cost to edit with AI. The bill was $1.13. Here's the maths, and the bigger cost most people forget.
slug: cost-to-edit-100-page-report-with-ai
date: 2026-12-21
---

## The short answer

About one dollar.

That's what the AI itself cost for one real report. My mom is an evaluation consultant, and in November she ran a report of roughly 100 pages through the tool I built. The bill from Claude, the AI behind it, came to about $1.13.

That number surprised me. But it isn't the whole cost, and it isn't the part I'd worry about.

## The real numbers

AI companies charge by the token. A token is a small piece of text, often a word or part of a word. You pay one price for the text you send in and a higher price for the text the AI writes back.

My tool uses a model called Claude Opus 5.5. In December 2026 it costs $4 per million tokens in and $20 per million tokens out. Here is my mom's report:

- **Length:** 1,437 paragraphs, roughly 100 pages
- **Text in:** 141,536 tokens, about $0.57
- **Text out:** 28,432 tokens, about $0.57
- **Total:** about $1.13

For comparison, a small test document with 13 paragraphs cost about 4 cents.

This is one report, not an average. Yours could cost more or less, depending on how long it is and how much needs changing.

## Why it isn't more expensive

Look at the two token counts again. The text out is only a fifth of the text in, but it cost the same amount, because writing is five times the price of reading.

So the expensive way to edit a report is to ask an AI to rewrite all of it. You pay for every sentence it writes back, including the ones that were already fine.

My tool asks for something smaller. Claude reads the paragraphs and sends back only the edits, meaning the old words, the new words and a short reason. If a paragraph is already fine, it sends back nothing for it.

I didn't choose that only to save money. It's also what makes tracked changes possible. If you know exactly which words changed, you can show them in Word and let a person accept or reject each one.

## The cost most people forget

The AI bill is the small part. The real cost is the time a person spends checking.

Before I built anything, my mom tried editing reports by pasting sections into an AI chat. The chat gave her clean text back, with no sign of what had changed. To find out whether a finding had been softened or a number had moved, she had to compare the two versions sentence by sentence.

An hour of a consultant's time costs far more than a dollar. So when you compare AI tools, the price per report matters less than these three questions:

1. **Can you see every change?** If not, you have to search for them yourself.
2. **Does it point out the risky edits?** Most edits are harmless. You want to know which few might change the meaning.
3. **Can you undo one edit without losing the rest?** You will disagree with some of them.

A free tool that fails all three can easily be the most expensive one you use.

## So why does my tool cost 15 euros a month?

It's a fair question, and one visitor has already asked me what the 15 euros covers.

It covers as many reports as you need each month. The AI bill is one part of that. The rest is the server, the payment fees and the work that turns the AI's answer into a Word file with tracked changes, plus comments on the edits that might change the meaning.

If you only edit one short report a year, you may not need a tool like mine. Editing it by hand, or in an AI chat with careful checking, could be enough. It makes more sense if you regularly pull long reports together from several authors.

## The bottom line

Editing a 100-page report with AI can cost about a dollar. Checking the result is where your time goes, so choose the tool that makes checking easy.

If you want to try Report Harmonizer on your next team report, it's 15 euros a month, cancel any time, with a full refund within 14 days: [app.malikstefan.com](https://app.malikstefan.com)

If your report is confidential, read this first: [Is It Safe to Upload Confidential Documents to Claude?](/blog/is-it-safe-to-upload-confidential-documents-to-claude)
