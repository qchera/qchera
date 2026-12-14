# Andrii Kuchera

Full-stack software engineer working with TypeScript, React / Next.js and Node.js / NestJS. Based in Lviv, Ukraine.

[Claude Certified Developer – Foundations](https://www.credly.com/badges/44e3ffb1-ddbf-4423-8375-7b95cb4a1e23/public_url) (Anthropic)

I have three years of commercial experience across fintech, HR-tech, AI products and client websites, currently at Viso Software. I usually own a feature end to end: from talking to the client and designing the data model to integrations (HubSpot, Stripe, OAuth), deployment and keeping production stable. I'm comfortable taking over legacy codebases.

## Selected work

- **Broker research PDF extraction** (Python). Rewrote the Java parsers for 206 brokers in Python as a drop-in replacement, checked with golden tests and diffs against the Java output. Per-broker rules now live in schema-validated YAML: 86 brokers give identical results on 2,698 PDFs. Rules run first, with a fallback to the client's fine-tuned extraction model.
- **Real-time trading platform** for stocks, futures and crypto, about 1,500 monthly active users. I'm the sole developer. After taking it over I found and removed a supply-chain malware injection (an obfuscated loader hidden in the build config), then set up automated code review and security scanning so unchecked code no longer reaches production.
- **US HR and benefits platform.** Built the HubSpot integration that served as the system of record for contacts, policies, enrollments and custom objects. The hard part was staying within rate limits under heavy traffic: batched reads and writes, request throttling, and 429-aware retries with exponential backoff, `Retry-After` and jitter.
- **AI podcast platform for speakers.** Onboarding with LinkedIn OAuth and AI-generated bio and topics. Raised the landing page's Lighthouse performance score from 34 to 90 on desktop, and migrated all services from OpenAI to Gemini with structured output.
- **Product catalog for a building-materials supplier** (Next.js, Supabase), built solo. Cut shared client JS by 41%, render-blocking CSS by 64% and the form bundle by over 70%. Price edits go live right away through a Postgres trigger instead of a 5-minute cache, and 1,100+ tests keep it that way.

## AI in products and in my workflow

- **In products:** production features built on the Claude, OpenAI, Perplexity and Gemini APIs.
- **In my workflow:** Claude Code every day, MCP integrations, and agent-based code review before every merge.

## Stack

- **Frontend:** TypeScript, React, Next.js, TanStack, Redux Toolkit, Zustand, Tailwind CSS
- **Backend:** Node.js, NestJS, Express, Hono, tRPC, Zod, REST, WebSockets
- **Data:** PostgreSQL, Prisma, TypeORM, Supabase, Redis, MongoDB, pgvector
- **Infrastructure:** AWS (Lambda, EC2, S3, RDS, Cognito), Docker, Vercel, Cloudflare, GitHub Actions, Terraform
- **AI:** Claude API, OpenAI API, Vercel AI SDK, MCP, Claude Code
- **Also worked with:** Java (Spring Boot, Spring Security, Hibernate), Python (FastAPI), Kafka, RabbitMQ, Jest, JUnit 5

## Education

B.Sc. in Computer Software Engineering, Lviv Polytechnic National University (in progress)

## Contact

[LinkedIn](https://www.linkedin.com/in/qchera/) · [Telegram](https://t.me/qchera) · [Email](mailto:akuchera7@gmail.com)
