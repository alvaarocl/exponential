# Álvaro Carpintero

I study Computer Engineering at Universidad Carlos III de Madrid and build software. My current work focuses on Open2Agents, Knode and haaarness: agentic commerce, shared memory for AI agents, and a workspace for working with coding agents.

These are team projects with shared responsibilities across the product. I present them as things we built together, rather than claiming sole ownership of individual components.

## What I am looking for

I am interested in both Launchpad opportunities in Spain and the Fellowship in the United States. While studying Computer Engineering at UC3M, I am looking for a paid internship or a part-time software engineering role in Madrid or remotely. I am also interested in relocating to the US through the Fellowship, even before completing my degree, and would like to explore eligibility and timing with the team.

## Selected projects

### Open2Agents

**Team co-founder.** I work across product definition and technical implementation: identifying the sectors and use cases we should focus on, understanding what people ask for, defining how the product works, and building the technical demo that demonstrates the purchase flow end to end. Our team won Start Camp 2026, where I also worked on the demo and pitch.

Open2Agents prepares ecommerce stores for AI shopping agents. It tells people, crawlers and buying agents apart (and which AI company operates each agent), shows which pages and data agents read and what they take away, checks how an agent sees the store (prices, product data, llms.txt, robots.txt), and lets the store ask the person for confirmation before an agent completes a purchase.

The demo video focuses on that last part. In the demonstration store, a normal “buy this” request triggers a confirmation step from the store integration, even without asking the agent to double-check in the prompt. The result is recorded in a verifiable evidence chain. The demo uses fictional products and test keys; no money is charged.

Product technologies: TypeScript, Cloudflare Workers, MCP and signed purchase mandates.

- [Demo video (1 min)](https://youtu.be/p_79u4_8HpU)
- [Product](https://open2agents.com)
- [Try the demo store](https://tienda.open2agents.com)
- [Demo activity and purchase evidence](https://tienda.open2agents.com/open2agents)
- [Agent instructions](https://tienda.open2agents.com/llms.txt)
- [Open core](https://github.com/open2agents/core)

### Knode

**Team co-builder and user.** Knode gives AI agents access to shared local memory through MCP, with a native app for people to inspect and organise it.

A decision saved through one connection can be retrieved through another, instead of repeatedly copying project context between sessions. The demo uses a separate space with fictional project notes.

Product technologies: Rust, Swift/SwiftUI, SQLite and MCP.

- [Demo video (40 s)](https://youtu.be/j2bUWb-vmKg)
- [Product](https://knode.md)
- [Public source](https://github.com/knodemd/knode). The first release is not out yet and we are working to ship it as soon as possible; meanwhile it builds on a Mac: [how to try it](https://github.com/alvaarocl/exponential/blob/main/DEMO_GUIDE.md#try-it-from-source-mac)

### haaarness - laaabs.

**Team co-builder.** A workspace for coding agents organised by projects, conversations, worktrees and persistent terminals, with threads and tools for reviewing changes. A companion iPhone app extends the workflow.

The walkthrough shows how the work is organised: switching projects, split terminals, a built-in browser preview, launching Claude Code on a task, reviewing its diff, and pairing the iPhone app to follow the agent from the phone.

Product technologies: Rust daemon, native Swift Mac app and SwiftUI iPhone app. We are about to launch it publicly, with a signed Mac app to download from [laaabs.com](https://laaabs.com) and the code on [GitHub](https://github.com/bylaaabs/haaarness); it may already be out when you read this. Until then the repository is private: early read access and a live walkthrough are available on request.

- [Demo video (75 s)](https://youtu.be/YvYem_iABFg)
- [laaabs.](https://laaabs.com)

## Additional work

**Priv8** is a team prototype built for Hackfinance 2026. It replaces sensitive screen data with typed tokens before an AI agent sees it. Its demonstration uses fictional data and recorded agent responses. It is an additional technical example, rather than a startup I am currently pursuing. [Project](https://priv8.es).

I am also involved in entrepreneurship events through Start UC3M. What drives me is seeing people use what we build and learning while building with friends.

## Links

- [Portfolio](https://alvarocarpintero.com)
- [GitHub](https://github.com/alvaarocl)
- [X](https://x.com/alvaarocl_)
