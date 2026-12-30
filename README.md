# Dareen Esleem
**Python & AI Engineer** · Backend development, information retrieval and workflow automation

[Engineering portfolio](https://github.com/engdareenbassamesleem/engdareenbassamesleem/blob/main/PORTFOLIO.md) · [Interactive portfolio](https://engdareenbassamesleem.github.io/Dareen-OS/) · [LinkedIn](https://www.linkedin.com/in/dareenesleem2001/) · [Email](mailto:dareen1872001@gmail.com)

I build Python services that help people trace an AI answer back to a document or a failed automation back to a specific run. I’m pursuing a master’s in mathematics at the Islamic University of Gaza, and I’m particularly interested in how search systems decide which results to trust.

Based in Gaza, Palestine · Open to remote Python and AI engineering roles, paid internships and freelance work.

## Selected engineering projects

### [FlowMedic AI](https://github.com/engdareenbassamesleem/flowmedic-ai) · Python backend
`FastAPI` `SQLAlchemy` `SQLite` `n8n`

An n8n monitor can encounter the same failed run twice. FlowMedic records a single incident, keeps the execution history and presents a suggested diagnosis for human review. The connection to n8n is read-only.

[Monitoring service](https://github.com/engdareenbassamesleem/flowmedic-ai/blob/main/app/services/monitoring.py) · [Duplicate detection test](https://github.com/engdareenbassamesleem/flowmedic-ai/blob/main/tests/test_monitoring.py#L48) · [Demo setup](https://github.com/engdareenbassamesleem/flowmedic-ai#demo-mode)

### [RAGSource](https://github.com/engdareenbassamesleem/ragsource) · Applied AI
`Python` `FastAPI` `Embeddings` `Gemini`

A PDF question-answering service that retrieves passages by semantic similarity and keeps the file name and page with each source. If no passage meets the similarity threshold, it skips generation and reports insufficient evidence.

[Retrieval pipeline](https://github.com/engdareenbassamesleem/ragsource/blob/main/src/ragsource/service.py) · [Citation test](https://github.com/engdareenbassamesleem/ragsource/blob/main/tests/test_service.py#L35) · [Insufficient evidence test](https://github.com/engdareenbassamesleem/ragsource/blob/main/tests/test_service.py#L54)

### [SourceDesk](https://github.com/engdareenbassamesleem/AI-Chatbot-WebApp) · Search in English and Arabic
`Python standard library` `BM25` `Unicode`

An offline FAQ search tool that shows the original answer, its source and the words that matched. Try a refund question, then search for `quasar pulsar nebula` to see how it handles an unrelated query.

[Ranking algorithm](https://github.com/engdareenbassamesleem/AI-Chatbot-WebApp/blob/main/retrieval.py) · [Arabic text test](https://github.com/engdareenbassamesleem/AI-Chatbot-WebApp/blob/main/tests/test_retrieval.py#L23) · [Run locally](https://github.com/engdareenbassamesleem/AI-Chatbot-WebApp#run-locally)

## More work

- [Resume Evidence](https://github.com/engdareenbassamesleem/ai-resume-analyzer) links each recognized skill to the résumé line that mentions it.
- [Dentivo AI](https://github.com/engdareenbassamesleem/dentivo-ai) uses React, TypeScript and Gemini to collect appointment requests for clinic staff to review.

I use AI-assisted development tools alongside code review and testing. My [engineering notes](https://github.com/engdareenbassamesleem/engdareenbassamesleem/blob/main/PORTFOLIO.md) cover design decisions, test cases and limitations.

[Get in touch](mailto:dareen1872001@gmail.com) in English or Arabic.
