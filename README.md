# Dareen Esleem
**Python & AI Engineer** · Machine learning, information retrieval and backend development

[Engineering portfolio](https://github.com/engdareenbassamesleem/engdareenbassamesleem/blob/main/PORTFOLIO.md) · [Interactive portfolio](https://engdareenbassamesleem.github.io/Dareen-OS/) · [LinkedIn](https://www.linkedin.com/in/dareenesleem2001/) · [Email](mailto:dareen1872001@gmail.com)

I’m pursuing a master’s in mathematics at the Islamic University of Gaza. I use Python to study how classifiers behave under noise, build search tools that cite their sources and investigate failures in automated workflows.

Based in Gaza, Palestine · Open to remote Python and AI engineering roles, paid internships and freelance work.

## Selected engineering projects

### [DigitShift](https://github.com/engdareenbassamesleem/digitshift) · Machine learning and uncertainty
`Python` `scikit-learn` `NumPy` `Split conformal prediction`

How confident is a classifier when it misreads a handwritten digit? I compared four models across six noise levels. At σ = 0.30, the neural network averaged **99.15% confidence** but classified only **84.18%** of the 297 test images correctly. A second experiment explores how recalibrating on noisy examples changes prediction set coverage.

[Experiment](https://github.com/engdareenbassamesleem/digitshift/blob/main/experiment.py) · [Error gallery](https://github.com/engdareenbassamesleem/digitshift/blob/main/results/benchmark.png) · [Model comparison](https://github.com/engdareenbassamesleem/digitshift#model-comparison)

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

- [Dentivo AI](https://github.com/engdareenbassamesleem/dentivo-ai) uses React, TypeScript and Gemini to collect appointment requests for clinic staff to review.
- [Dareen OS](https://github.com/engdareenbassamesleem/Dareen-OS) presents my engineering case studies alongside an interactive 3D studio built with React and Three.js.

I use AI-assisted development tools alongside code review and testing. My [engineering notes](https://github.com/engdareenbassamesleem/engdareenbassamesleem/blob/main/PORTFOLIO.md) cover design decisions, test cases and limitations.

[Get in touch](mailto:dareen1872001@gmail.com) in English or Arabic.
