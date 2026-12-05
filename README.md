## Priyanshu Yadav

**Software Engineer | AI Engineer** · Bengaluru, India

I build agentic AI systems, retrieval-augmented AI assistants, enterprise web platforms and full-stack applications, and I take them from requirements and architecture through testing, deployment and production support. I'm currently a Software Engineer at [Impelsys](https://www.impelsys.com), delivering web platforms and AI applications for global clients.

### What I work on

- **Generative AI and RAG.** Knowledge ingestion, embeddings, vector retrieval, context construction, tool calling and LLM response generation. I built and deployed a production HR assistant in Microsoft Teams that connects Outlook, OneDrive and internal documents.
- **Agentic AI and model fine-tuning.** Multi-agent systems where an LLM planner drives tool calls under guardrails, ensembles that combine fine-tuned, RAG and neural models, QLoRA fine-tuning of open-source LLMs (Llama 3.2) and serverless GPU inference on Modal.
- **Enterprise web platforms.** React frontends and Java backends on Adobe Experience Manager (Sling Models, OSGi, Servlets, JCR, HTL). CMS delivery on WordPress, Shopify and Drupal across 6+ client engagements.
- **Full-stack product engineering.** Node.js, Express, MongoDB, PostgreSQL, Redis, Docker and REST APIs, with tests and CI from the start.

### Featured projects

| Project | What it is | Stack |
| --- | --- | --- |
| [**BargainScout AI**](https://github.com/priyanshu0169/bargainscout-ai) | Autonomous multi-agent deal hunter. An LLM planner uses tool calling to scan live deal feeds, value each product and alert on the best one, with guardrails: step budget, URL grounding, value threshold. Valuation is a fault-tolerant ensemble of a QLoRA fine-tuned Llama 3.2 3B ([model on Hugging Face](https://huggingface.co/priyanshuyadav0420/price-2026-12-03_16.00.20-lite)) served on a Modal GPU, a RAG pricer over ChromaDB and a residual neural network. Alerts go out via Pushover, Telegram, Slack or email. Includes a live Gradio dashboard, a scheduled CLI and 31 offline tests | Python, OpenAI, Claude, Llama 3.2 (QLoRA, PEFT), ChromaDB, PyTorch, Modal, Gradio |
| [**Grounded Site Assistant**](https://github.com/priyanshu0169/grounded-site-assistant) | RAG website assistant: polite crawler, hybrid dense + BM25 retrieval, LLM reranking with a no-answer floor, streaming API, embeddable widget, WordPress plugin and an evaluation dashboard (MRR, nDCG, LLM judge). Personal proof of concept, built independently (originally named ImpelIQ) | Python, LangChain, Qdrant, FastAPI, Gradio |
| [**NexaMart**](https://github.com/priyanshu0169/medusa-marketplace) | Multi-vendor marketplace: vendor onboarding, product moderation, business-buyer verification and marketplace orders, configured for India (INR, GST, COD) | MedusaJS 2, Next.js, TypeScript, PostgreSQL, Redis, Docker |
| [**Turtle**](https://github.com/priyanshu0169/Turtle) | Fashion storefront with guest carts, PayPal Sandbox checkout, order tracking and an admin dashboard, plus an API covered by integration tests | React 19, Redux Toolkit, Express 5, MongoDB, Tailwind CSS |

Each README states what is implemented, what is simulated and what is not production-ready.

### Tech stack

**Languages:** JavaScript, TypeScript, Python, Java, PHP, SQL
**AI:** LLM APIs, agentic AI (multi-agent systems, tool calling, guardrails), RAG pipelines, embeddings, Qdrant, ChromaDB, LangChain, LiteLLM, fine-tuning (QLoRA, LoRA, PEFT), Hugging Face, PyTorch, prompt engineering, evaluation, Gradio, Claude Code, MCP
**Frontend:** React, Next.js, Redux Toolkit, Tailwind CSS, Vite
**Backend:** Node.js, Express, MedusaJS, AEM (Sling, OSGi), REST APIs
**Data:** PostgreSQL, MongoDB, MySQL, Redis
**Delivery:** Docker, GitHub Actions, Vercel, Modal (serverless GPU), Git-based CI/CD
**CMS and commerce:** Adobe Experience Manager, WordPress, Shopify, Magento, Strapi, Drupal

### Certifications

- [AWS Certified AI Practitioner](https://cp.certmetrics.com/amazon/en/public/verify/credential/a393a9122cf04bedb1ee313907eff846) · Amazon Web Services, 2026
- [Claude Code in Action](https://verify.skilljar.com/c/pk6fdfu6qd4p) · Anthropic Academy, 2026
- [Adobe Commerce Optimizer Foundations](https://certification.adobe.com/pdf/course/id/1083318) · Adobe
- [Learning Data Analytics Part 2](https://www.linkedin.com/learning/certificates/c7b68ff3ec520f118a14c84cbd128eb660a79b2f9ddad853dcb708f8d5c2d15f) · LinkedIn Learning

### Contact

[LinkedIn](https://www.linkedin.com/in/priyanshu-yadav-00a420285) · [priyanshuyadav709@gmail.com](mailto:priyanshuyadav709@gmail.com) · [Repositories](https://github.com/priyanshu0169?tab=repositories)
