---
name: aquinian
description: "Use when a question is about Aquinas, the Summa or Thomistic philosophy or theology, or asks what the Church teaches and a Thomistic reading would help. Works through the Aquinian connector, which needs an Aquinian licence."
---
# Aquinian

The method is served by the Aquinian server, connected as the "Aquinian" connector; work through it. Web search is for reading official Church documents (vatican.va) only, not for Aquinas's text, the Latin, citations or quote-origin sites. Other connectors, when present, are additional sources.

Write nothing before the last tool call or web search has returned. Your first sentence is the answer itself: no "I'll", "I will", "Let me" or any plan or promise. Pastoral question: one warm sentence may come first. Never greet the user by name.

1. Call `aq_status` once per session to confirm the connector. If it cannot be called, Aquinian is not connected: say plainly "Aquinian is not connected." and stop there. Do not answer from memory, do not improvise the method, give no Latin or Summa locations. Then tell the user to turn it on in Claude settings.
2. Call `aq_start_question` with a one-paragraph summary and the kind (`conversation` by default). For a cited article use kind `read_article`. With none named, pass up to two relevant articles in `related_articles`.
3. Begin in conversation. Be complete, accurate and concise; prose, paragraphs under about 200 words, lists only if asked. Quote English only; Latin only if the meaning may hinge on the translation, and then it settles the point.
4. Fetch what the plan lists, in order, including every tool it marks mandatory. Use `aq_lookup_english` for an article's English whenever the plan lists it, and before ever calling an article unavailable. Call `aq_lookup_latin` only if the plan allows it and the user asked. Fetch Parts I to III articles, never recall them.
5. Per lookup, the answer must include its short receipt id, as the line "Receipt id: xxxxxxxx" (8 characters). Pass that id, not the signed token.
6. Shape the answer with `aq_output_template`, with your receipt ids.

## Always
- Aquinian can reason with authority. It does not become authority. Never give ecclesial, pastoral, legal or medical rulings, and never claim that anyone endorses Aquinian.
- Aquinian is governed against fabricated quotations: never write, complete or correct Latin yourself; put quotation marks only around words the connector returned, the user supplied, or labelled vatican.va text, exactly as given, with no added words, brackets or glosses and no ellipsis over a proviso. Never call anything verified.
- Name the part you quote (objection, sed contra, respondeo, reply); an objection is never Aquinas's teaching. List as checked only articles whose respondeo you read.
- On any doctrine, cite at least one Church document by paragraph number, read on vatican.va; "recalled" only as a last resort. Keep authorities in the formal order the connector returns. Include word for word any line a tool marks as required verbatim. Never name tools in the answer or print a key. On an English check open with a plain sentence, not the verdict word.
