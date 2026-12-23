I was the founding engineer and CTO of **23 Street**, a New York fintech that has since wound
down. Nine of the projects I built there are in **[public-showcase](https://github.com/dvdfdrnyk/public-showcase)**,
each with its source, sample data, a one-command start and a technical deep dive.

### Projects

| Project | What it is | Live |
|---|---|---|
| [B2B Underwriting API](https://github.com/dvdfdrnyk/public-showcase/tree/main/b2b-api) | An API that turns a borrower's brokerage holdings into an underwriting report for lenders, depth of information returned depending on their subscription tier |  |
| [Card API](https://github.com/dvdfdrnyk/public-showcase/tree/main/card-api) | The Standard Card's backend: links a brokerage, checks the holdings can back credit, and streams the risk verdict to the card app |  |
| [Card app](https://github.com/dvdfdrnyk/public-showcase/tree/main/card-app) | The cardholder app for a portfolio-backed credit card: portfolio and credit-line dashboard, card, positions, brokerage linking, and a live risk verdict | [Demo](https://davidfedornyak-card-demo.vercel.app) |
| [Cloud platform](https://github.com/dvdfdrnyk/public-showcase/tree/main/cloud-platform) | 23 Street's AWS infrastructure as code: 16-stack CDK in TypeScript, organization guardrails, a three-tier VPC, Aurora, Redis and EKS across management, staging and production accounts, plus Kubernetes manifests |  |
| [Marketing website](https://github.com/dvdfdrnyk/public-showcase/tree/main/marketing-website) | The Standard Card's marketing site: a three.js card render made to ISO spec from its real design and measured performance work | [Demo](https://davidfedornyak-23street-site.vercel.app) |
| [risk-core](https://github.com/dvdfdrnyk/public-showcase/tree/main/risk-core) | The shared risk and eligibility engine library: tools to decide whether holdings can back credit, to measure a portfolio's VaR, and to set the credit limit |  |
| [Risk engine monitor](https://github.com/dvdfdrnyk/public-showcase/tree/main/risk-engine) | The dev/ops view: live verdict for all cardholders against a market simulation where VaR and the credit limit move each tick |  |
| [TeamSync](https://github.com/dvdfdrnyk/public-showcase/tree/main/teamsync) | The team visibility dashboard: a project tracker of everyone's work, with activity graphs, todos, update threads, and a daily digest built to show non-coding teammates the engineering work | [Live](https://teamsync.23street.com) (access code) |
| [Underwriting system](https://github.com/dvdfdrnyk/public-showcase/tree/main/underwriting-system) | A broker desk for MCA underwriting: parses bank statements with penny reconciliation, fraud signals, and lender matching for review and send | [Demo](https://davidfedornyak-underwriting-demo.vercel.app) |

Each project's planning documents show how it was planned, built and verified with my AI-assisted
(agentic) workflow, phase by phase.
