---
title: "Is It Safe to Upload Confidential Documents to Claude?"
description: When is it safe to upload confidential documents to Claude? How the app, business plans and the API differ, and what consultants should check first.
slug: is-it-safe-to-upload-confidential-documents-to-claude
date: 2026-12-11
---

## The short answer

It depends on which Claude you use, and on what your contract says.

If you paste a report into the Claude app on a personal plan, your data can be used to train future models if you've allowed it in your settings, and Anthropic keeps it for up to five years. If you haven't allowed it, they keep it for 30 days.

If you use Claude through a business plan or through the API, which is how most tools built on Claude work, Anthropic's commercial terms apply instead, and under those terms they may not train their models on what you send.

That's the technical side. For consultants, the harder question is usually the contract, not the technology.

## Why it's tricky for consultants

My mom is an evaluation consultant, and when I asked her this question, she drew three circles on a piece of paper.

The first circle is the client: the organisation that wants the evaluation. The second is the consulting firm that wins the contract. The third is her, the consultant the firm hires to lead the work.

Each circle signs a contract with the next one. So when she sits down with a report, she isn't only bound by her own common sense. She's bound by the firm's contract with her, which carries the client's rules down the chain.

In a typical sub-consultant contract, three things matter for AI tools:

- **Confidentiality.** You may not share information about the client or the assignment with anyone outside the firm and the client.
- **Data protection.** You have to follow GDPR, and usually the firm's own rules for handling sensitive data.
- **Third parties.** You often may not bring in outside suppliers without the project manager's approval. Whether an AI service counts as one is exactly the kind of question to ask before, not after.

At the same time, clients increasingly ask for AI skills. Some tenders now list "AI use in evaluation" as a skill they want in the team. So consultants are expected to use AI, and to keep the data safe while they do it.

## Claude app vs Claude API: which one are you using?

There are three common ways a report can end up with Claude, and the rules differ.

1. **The Claude app on a free or personal paid plan.** These follow Anthropic's consumer terms. Whether your chats can be used to train future models is your choice, and you can change it any time in your privacy settings. If you work with client documents on a personal plan, check that setting first.

2. **Claude on a business plan (Team or Enterprise).** These follow Anthropic's commercial terms, so your content isn't used for training. If your firm already pays for a business plan, that's usually the safer place for client work.

3. **A tool built on the Claude API.** Many AI writing and editing tools send your text to Claude in the background. The API also falls under the commercial terms, so Anthropic may not train on it. But the tool itself is a second company handling your report, so you need to know what it does too: where it stores your file, for how long, and whether you can delete it.

That third point is the one people forget. The AI model is only one link. Every tool in between is another circle in the chain.

## A checklist before you upload a client report

1. **Read your contract's confidentiality and data protection sections.** Look for anything about third-party suppliers, sub-processors or software.
2. **Ask your project manager.** A short email is enough: "I'd like to use [tool] for editing support. It runs on the Claude API, which doesn't train on our data. Is that OK for this assignment?" Keep the reply.
3. **Remove what doesn't need to be there.** Names of interview respondents, quotes that could identify someone, and personal data rarely need to go through an editing tool. Many reports already anonymise these.
4. **Use a tool that doesn't train on your data.** On the Claude app, check your privacy setting. For other tools, look for it in their terms. If you can't find it, ask.
5. **Find out where the file is stored and how to delete it.** Delete your report from the tool when you're done.
6. **Say what you used.** More and more evaluation reports include a short statement on AI use. It protects you, because it shows the client exactly what was done and that the team checked everything.

## How Report Harmonizer handles your report

I built Report Harmonizer, a tool that edits team-written Word reports into one voice and shows every change as a tracked change. So here are the same answers for my own tool, checked against its code.

**What goes to Claude:** only the text of body paragraphs and tables, in batches, through the Claude API. Headers, footers, footnotes, comments, images and file details are never sent. Paragraphs shorter than eight words and paragraphs that already have tracked changes are skipped.

**Training:** the API falls under Anthropic's commercial terms, so Anthropic may not train on your report.

**Where your report is stored:** on my server in New York, in a folder only the app can read. Three files are kept per report: your upload, the edited version, and a list of the edits so the tool can add comments. The database stores the file name and your style rules, but no report text. No report text is written to the server logs.

**Deleting:** each report has a "Delete this report" button. It removes all three files and the database record.

**What it doesn't do yet:** reports are not deleted automatically, so delete yours when you're done. To delete your whole account, email me.

## An example AI-use statement

Here's a generic version, based on the kind of statement my mom now writes into her reports. Adapt it to what you actually used:

> **Use of artificial intelligence.** AI tools supported, but did not replace, the evaluation team's analysis. A generative AI assistant was used to support editing for consistency of language and style. All documents were processed using AI systems that do not train on or share the data with third parties. No identifiable personal data of respondents was shared. All outputs were reviewed and revised by the evaluation team, which remains responsible for the content.

The key parts: what the tool did, that it didn't replace your judgment, what happened to the data, and that a person checked everything.

## The bottom line

Uploading a confidential report to Claude can be safe, but "Claude" isn't one thing. Check which version you're using, check your contract, ask your project manager, and keep personal data out. Then write down what you did.

If you want to try Report Harmonizer on your next team report, it's 15 euros a month, cancel any time, with a full refund within 14 days: [app.malikstefan.com](https://app.malikstefan.com)
