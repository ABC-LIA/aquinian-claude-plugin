# Aquinian (Claude plugin)

Aquinian adds the Aquinian method to Claude for questions about Aquinas, the Summa and Thomistic philosophy and theology. The plugin bundles one skill and the address of the Aquinian connector, a remote MCP server at https://method.aquinian.com/mcp. The skill checks the connection, starts the question with the connector, reads the English of named Summa articles through it, and shapes the answer under the connector's rules.

Aquinian can reason with authority. It does not become authority.

## What it runs, sends and fetches

- It runs nothing locally. There are no scripts, hooks or commands.
- The skill calls only the Aquinian connector. The connector receives what Claude writes in its tool calls: a short summary of the question and any citations you name. It does not store the summary. It keeps request metadata (tool, time, outcome, a hashed form of the connecting address) and a record of each source lookup (the citation, the result and a fingerprint of the text, not the text).
- Aquinas's English comes from the 1920 Dominican translation bundled with the server and makes no outside request. The Latin is fetched from Corpus Thomisticum, and a quotation check uses New Advent; each sends the citation only, and only when you ask.
- Claude may use web search, only to read official Church documents on vatican.va, and labels that text as web-sourced.

## Requirements

An existing Aquinian licence. When you connect, an Aquinian sign-in page asks for the licence key once. Never paste the key into a chat.

## Three examples to try

1. "Whether law is something pertaining to reason: what does Aquinas hold in ST I-II q.90 a.1, and what is the strongest objection?"
2. "Give me the Latin of the sed contra of ST I q.2 a.3 and say whether the English could mislead."
3. "Check ST I q.1 a.8 against New Advent: does it say what I quoted, 'grace does not destroy nature'?"

Aquinian gives no ecclesial, pastoral, legal or medical rulings.

## Support, privacy and terms

- Support: https://aquinian.com/help (support@federatedintel.ai)
- Privacy: https://aquinian.com/privacy
- Terms: https://aquinian.com/terms
