# Engineering portfolio

**Dareen Esleem · Python & AI Engineer**

[Profile](https://github.com/engdareenbassamesleem) · [Interactive portfolio](https://engdareenbassamesleem.github.io/Dareen-OS/) · [Contact](mailto:dareen1872001@gmail.com)

## Choose a code sample

| Focus | Behavior to check | Test to read |
| --- | --- | --- |
| Python APIs | Polling twice creates one incident. | [Repeated sync](https://github.com/engdareenbassamesleem/flowmedic-ai/blob/main/tests/test_monitoring.py#L48) |
| Error handling | A timeout can trigger a retry. An authentication error stops it. | [Retry policy](https://github.com/engdareenbassamesleem/flowmedic-ai/blob/main/tests/test_monitoring.py#L129) |
| AI retrieval | A matching passage carries its page into the prompt. A weak match returns no sources. | [Retrieval decisions](https://github.com/engdareenbassamesleem/ragsource/blob/main/tests/test_service.py#L35) |
| Search ranking | Repeating a word in a query should leave the score unchanged. | [BM25 scoring](https://github.com/engdareenbassamesleem/AI-Chatbot-WebApp/blob/main/tests/test_retrieval.py#L27) |

## 1. Workflow reliability · [FlowMedic AI](https://github.com/engdareenbassamesleem/flowmedic-ai)

**What happens if a poller reads the same failed execution twice?**

The [n8n client](https://github.com/engdareenbassamesleem/flowmedic-ai/blob/main/app/integrations/n8n/client.py) reads execution data. The [monitoring service](https://github.com/engdareenbassamesleem/flowmedic-ai/blob/main/app/services/monitoring.py) records failures, and [health rules](https://github.com/engdareenbassamesleem/flowmedic-ai/blob/main/app/services/health.py) use persisted history to classify workflows. A separate provider proposes a diagnosis for a person to review.

The [repeat-sync test](https://github.com/engdareenbassamesleem/flowmedic-ai/blob/main/tests/test_monitoring.py) expects one new incident on the first pass and zero on the second. The [synthetic demo](https://github.com/engdareenbassamesleem/flowmedic-ai#demo-mode) lets you explore the dashboard without connecting an n8n instance.

## 2. Document retrieval · [RAGSource](https://github.com/engdareenbassamesleem/ragsource)

**When should a PDF assistant decline to answer?**

[Ingestion](https://github.com/engdareenbassamesleem/ragsource/blob/main/src/ragsource/ingestion.py) preserves the document and page. The [question service](https://github.com/engdareenbassamesleem/ragsource/blob/main/src/ragsource/service.py) filters ranked passages by similarity before calling the generator. When all scores fall below the threshold, the service returns an empty source list.

The [offline tests](https://github.com/engdareenbassamesleem/ragsource/blob/main/tests/test_service.py) cover both a page-level match and an unrelated query. Matching a passage does not verify every claim in a generated answer. For an alternative approach with a fixed set of answers, see SourceDesk below.

### Choosing between semantic search and BM25

For long PDFs, RAGSource can retrieve passages even when the question uses different wording. A similarity threshold controls which passages reach the generator. Setting it too high can discard useful context, while setting it too low can admit unrelated text. The offline tests use a deterministic embedder to isolate the retrieval logic. Measuring answer quality would require a separate set of representative questions and expected sources.

For a curated support FAQ, SourceDesk keeps the approved wording intact. BM25 makes matches easy to inspect, but a paraphrase with no shared terms can miss the right entry. The [Arabic example](https://github.com/engdareenbassamesleem/AI-Chatbot-WebApp/blob/main/tests/test_retrieval.py#L23) checks Unicode matching. It does not measure dialect coverage.

## 3. Conversational intake · [Dentivo AI](https://github.com/engdareenbassamesleem/dentivo-ai)

**What separates a booking request from a confirmed appointment?**

Read the [assistant instructions](https://github.com/engdareenbassamesleem/dentivo-ai/blob/main/src/lib/gemini.ts) alongside the [React form and Firestore writes](https://github.com/engdareenbassamesleem/dentivo-ai/blob/main/src/App.tsx). The conversation asks for the service and preferred time. Availability and staff confirmation are separate concerns. Use only fictional data in this local prototype.

## 4. Offline Python tools

Run the following commands in the corresponding cloned repository with Python 3.10 or later.

| Project | Try it | What to verify |
| --- | --- | --- |
| [SourceDesk](https://github.com/engdareenbassamesleem/AI-Chatbot-WebApp) | `python app.py` on port 8766 | Compare a refund question with an unrelated query. Inspect [ranking](https://github.com/engdareenbassamesleem/AI-Chatbot-WebApp/blob/main/retrieval.py) and [matching tests](https://github.com/engdareenbassamesleem/AI-Chatbot-WebApp/blob/main/tests/test_retrieval.py). |
| [Resume Evidence](https://github.com/engdareenbassamesleem/ai-resume-analyzer) | `python analyzer.py examples/resume.txt examples/job.txt` | The sample covers 5 of 8 recognized skills. Check the [evidence logic](https://github.com/engdareenbassamesleem/ai-resume-analyzer/blob/main/analyzer.py) and [boundary tests](https://github.com/engdareenbassamesleem/ai-resume-analyzer/blob/main/tests/test_analyzer.py). |

## 5. Interfaces and workflow studies

- **[Dareen OS](https://github.com/engdareenbassamesleem/Dareen-OS)** combines a React portfolio and a procedural Three.js studio. [Browser checks](https://github.com/engdareenbassamesleem/Dareen-OS/blob/feat/dareen-os-hero/.github/scripts/browser-check.mjs) exercise project links, keyboard interaction, mobile layout, reduced motion and fallback rendering.
- **[Episode planner](https://github.com/engdareenbassamesleem/ai-virtual-influencer-automation./)** creates an offline draft with explicit review and approval states. The [tests](https://github.com/engdareenbassamesleem/ai-virtual-influencer-automation./blob/main/tests/test_pipeline.py) check the initial state before any publishing integration.
- **[GoldCalc Pro](https://github.com/engdareenbassamesleem/gold-calcpro)** demonstrates a calculator with manual inputs and fixed sample conversion factors.
- **[Product landing page](https://github.com/engdareenbassamesleem/-COSRX-Snail-Mucin-Repairing-Serum-landing-page)** explores reusable TypeScript components and responsive product presentation.

[Introduction to Git](https://github.com/engdareenbassamesleem/GitHub-) is a separate GitHub Skills exercise.
