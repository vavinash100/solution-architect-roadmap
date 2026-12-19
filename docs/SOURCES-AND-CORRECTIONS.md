# Sources, method and corrections

The roadmap started from two private sets of study notes (tweet-style cards and PDF notes). They are **not** included in this repository because they belong to their original creators. The documents are original write-ups that follow the topics, then extend them.

## How the AI Learning Notes were read
All 30 unique PDFs are image-only pages, so OCR was run on every page (635 images, about 270,000 words) and the section structure was used, topics and sample pages from that text. Not every line was read of every page, so specific code samples and numbers in the PDFs may differ from what the documents show. The documents keep your topics and order but are original write-ups: use the PDFs as the primary reference where exact content matters. OCR errors (for example "Kubernative", "Al" for "AI") exist in the PDFs' headings as well as in my text extraction and were silently corrected.

## Where I corrected the source notes
| Source | Problem | Handling |
|---|---|---|
| DevSecOps workflow YAML | `on: [pusb, pull_request]` typo | Corrected to `push` in DevSecOps 02 |
| Microservices card 4/10 | "Circuit Balancer" | Correct term is circuit breaker |
| API Design carousel | "Response envelope" contradicts the 11-page set ("don't wrap everything") | Followed the latter plus RFC 9457 |
| MCP cards and `MCP.pdf` | Describe the old `initialize` flow | MCP 04 and 07 explain old vs 2026-07-28 flow |
| DevSecOps gitleaks `v8.30.1` | Could not verify | Check the releases page before pinning |
| `Kubernetive_.pdf` | Spelling "Kubernative"; sections 5 (Services) and 6 (Deployment) repeat as 10 and 11 | Merged into one Services and one Deployment treatment |
| `Lang Chain 2.pdf` | Byte-identical duplicate | Used once |
| Kubernetes Secrets in the notes | Described as secure storage | Documents note they are only base64-encoded unless encrypted and externalised |

## Topics found but not fully covered
| Topic | Reason | Where handled |
|---|---|---|
| System Design tweet cards 21–25 | Missing from the folder | Covered by the PDF pages plus [Added] documents |
| Microservices cards 1/10, 5/10, 7/10 | Missing; numbering inconsistent | Foundations (01) and Data Ownership (06) fill the gaps |
| `GanAI.pdf` (50 pages) | Largest PDF; read via headings and samples | Condensed into AI and ML Foundations 06 |
| Interview PDFs (Q&A) | Questions are numerous; only representative sets were written | AI Interview Preparation answers 10 core questions each and links to study documents |
| DSA notes (Java code) | Code-heavy; examples converted to Python/complexity guidance | Engineering Fundamentals 03 |
| Cloud-provider pricing, quotas and limits | Change frequently | Never stated; "check current pricing" |


