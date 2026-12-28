---
title: "The certification that starts with what AI can't do"
description: "AI demos open with what the model can do. The Claude architect course opens with its limits, and that lesson is useful for every user."
status: drafting
register: long-form
ai_draft: true
---

AI product demos start with what the model can do. The course for the Claude Certified Architect - Professional certification, which I am studying for right now, starts with what it can't.

One of the first lessons in Module 1 covers how Claude behaves and where it falls short. The message is that these limits are not bugs waiting for a fix. They are properties of the material, and you design around them. I am grateful that this is the starting point, because it is what the demos leave out.

I have seen some amazing demos from the companies that build these products. Then you test the product with real-life data, not just the one scenario picked for the presentation, and you see how much work sits between a demo and production. I wrote about that gap in [The prototype isn't the product](/blog/2026/02/24/the-prototype-isnt-the-product/). This lesson explains a good part of why it exists, and it applies to anyone who opens a chat window.

## The same question can get a different answer

A language model can give you two different answers to the same prompt. A demo that worked once shows that it can work, not that it always will.

As an architect, you test many runs and build in checks. As a user, don't treat one good answer as proof that the next one will be good too.

## It can only work with what is in front of it

The model has a limited amount of space for your conversation, your files and your instructions. A demo uses one clean file. Real work comes with years of documents, exceptions and three versions of the same spreadsheet.

As an architect, you decide what goes in and what stays out. As a user, give it the two documents that matter instead of the whole folder, and start a new chat when you change the topic.

## Sounding sure is not the same as being right

A wrong answer comes in the same confident tone as a right one. With a person, you can often hear the doubt. Here you can't.

As an architect, you decide where a human has to review the result. As a user, check the numbers, names and dates before you pass them on.

## It doesn't know what changed last week

A model learns from training data, and that data is always behind. It is strong on topics that are common and stable. It is weak on anything rare, private or changing fast, and that describes a lot of what happens inside a company.

As an architect, you connect it to a source that is current. As a user, give it the current document or ask it to search, and don't rely on what it remembers.

## This is where people come in

Claude can put together a proof of concept quickly, and it can propose an architecture too. But that proposal comes from the same model, with the same four limits.

People are the more flexible part of the system. We notice that a process changed on Monday, and we know which exception matters to the business. A good solution architect doesn't just take the architecture the AI suggests. They check it for exactly these problems and build a solution around them.

You don't need the certification to work this way. Knowing the four limits is a good start, whether you are designing a system or just asking a question.
