<div align="center">

# Jaydatta Bade

**AI Engineer** building production AI agents and RAG systems.

I've shipped AI into legal tech, telecom and life sciences: multi-agent pipelines, self-hosted open models, and retrieval that cites its sources.

Based in Pune, India. Open to AI engineer, AI solutions engineer and forward deployed engineer roles, remote or on-site, and available to start immediately.

[![Portfolio](https://img.shields.io/badge/Portfolio-jaydattabade.com-1f2937?style=flat-square)](https://jaydattabade.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-jaydattabade11-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jaydattabade11/)
[![Email](https://img.shields.io/badge/Email-jaydattabade11%40gmail.com-6b7280?style=flat-square&logo=gmail&logoColor=white)](mailto:jaydattabade11@gmail.com)

</div>

### What I work on

- **Agents that hold up in production.** LangGraph pipelines where rule checks run first, specialist agents do the reading, and a verifier signs off before a person sees the result.
- **Answers you can check.** Quotes matched to the source text, every claim tied to the chunk it cites, and risk scored by rules instead of the model.
- **Models that run where the data lives.** Self-hosted open models on vLLM, tuned for throughput and cost on large volumes of long documents.

### Recent work

- AI engineer at FilersKeepers: QC agents for legal retention records, a pipeline that turns legal documents into structured JSON, and a document tagging tool that uses TypeSafe Jev to match content to an internal taxonomy.
- Before this: KYC document extraction with self-hosted vision models at **Airtel**, and multi-agent and RAG systems at **EY GDS**.

### Featured projects

| Project | What it does | Worth a look because |
| --- | --- | --- |
| [**VendorGate**](https://github.com/Jaydatta-Bade/vendorgate) | First-pass review of a new SaaS or AI vendor in about a minute: contract, policy and AI governance agents work in parallel over A2A, then a person approves. | Rules make the risk call, not the LLM. 95% of risk tiers in range on 30 labelled cases, at $0.0025 a review. |
| [**ClauseLens MCP**](https://github.com/Jaydatta-Bade/clauselens-mcp) | A live MCP server that turns Claude or Cursor into a contract reviewer. | It drops any quote it can't find word for word in the contract. SSRF-hardened, 44 tests. |
| [**AnchorAG**](https://github.com/Jaydatta-Bade/anchorag) | Grounded RAG over 1,200 arXiv papers with simple, hybrid and multi-hop retrieval. | 1.00 citation accuracy on a 50-question test set, and hybrid p95 latency cut from 63.7s to 11.1s. |

### Tools I use most

<img src="https://skillicons.dev/icons?i=python,fastapi,postgres,docker,aws,azure,gcp,pytorch,ts,nextjs,githubactions" alt="Tech stack" />

Also: LangGraph, MCP, A2A, vLLM, pgvector, LangSmith, Modal
