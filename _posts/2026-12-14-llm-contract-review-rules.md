---
title: Six rules for an LLM that reviews contracts
description: What we learned building a tool that checks contracts against a company's own checklist, and why the language model turned out to be the easy part.
date: 2026-12-14 09:00:00 +0000
tags: [generative ai, llm, product]
---
In 2025, at data354, we built a tool for a legal and compliance team that checks contracts against the company's internal checklist. The first version was simple: upload a contract PDF, let a language model go through the checklist item by item, get a compliant or non-compliant assessment in Excel. It worked well enough to be used, and that is when the real questions started. Reviewers did not ask whether the model was clever. They asked whether they could trust what it said, and how fast they could check it.

We have since rebuilt it as a complete review platform. Here are the six rules that shaped the rebuild.

## 1. One rule, one verdict, on an honest scale

Every checklist rule gets exactly one verdict: compliant, partially compliant, non-compliant, not applicable, or undetermined.

"Undetermined" matters more than it looks. A scanned annex without a text layer, a checkbox the OCR cannot read, a clause that refers to a document that was not provided: in those cases the right answer is "I cannot tell", and a tool that never says it will eventually say something false with confidence. We tell the model explicitly when to use it, and reviewers learn that the tool does not bluff.

## 2. No verdict without a quotation, and the quotation is checked

The model must support each verdict with the passages of the contract it relied on. Then the code, not the model, checks that each quotation really appears in the document. A quotation that cannot be found is flagged.

This one rule changed how reviewers use the tool. Clicking a quotation scrolls the contract to the passage and highlights it, so checking a verdict takes seconds instead of a search through forty pages. It also catches the classic failure of language models: a plausible sentence that the contract never contained.

## 3. Evidence must not move

An analysis always refers to one saved, frozen version of the contract and one published version of the checklist. Editing the contract creates a new version; it never rewrites the old one. When the document, the checklist, the model or the method changes, earlier results are marked as outdated rather than silently kept.

Lawyers think in versions. A tool that lets a verdict drift away from the text it was based on loses their trust the first time it happens.

## 4. Checklists are documents too

Teams already have their checklists, usually in Word. Asking them to retype a hundred rules into a form is a good way to never get started. The platform extracts the rules from the existing file with the language model, then a person reviews them, corrects them and publishes a version. Only published versions are used for analysis.

The model drafts; people decide what the rules are.

## 5. Treat the model like an unreliable colleague

Model calls fail, time out and return malformed answers. So rules are analysed in batches, in the background, with retries. A failed run shows exactly which batches failed and can be resumed without redoing the rest, and a run counts as finished only when every rule has a stored verdict. Identical inputs reuse the previous result instead of paying for it twice.

Very long contracts that do not fit in the model's context are analysed on the most relevant passages, and the tool says so, with the coverage, instead of pretending it read everything.

## 6. Say what it is

The result is an aid to review, not legal advice. Verdicts can be wrong even when every quotation is genuine, because a correct quotation can still be misread. The reviewer has the last word, and the interface is built around that: a presentation view for review meetings, a report, and the contract always one click away.

## The model was the easy part

Getting a language model to read a clause and compare it with a rule took days. Everything that makes the output usable by people who sign their names under it took far longer: verification, versions, failure handling and an interface that makes checking quick. I have seen the same ratio on other Generative AI projects since, and it is the first thing I now tell clients who ask how long "the AI part" will take.
