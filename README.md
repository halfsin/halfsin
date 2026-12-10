## Jonathan Edward

Self-taught developer in Los Angeles. Three things I have built and deployed, all source here:

**[Lead Qualifier](https://github.com/halfsin/lead-qualifier)** · [live](https://lead-qualifier-sepia.vercel.app)

Takes inbound messages from a contact form, pulls structured fields out of them with an LLM, scores each one, and alerts Slack on the ones worth calling. Most of the work is in the failure paths: the raw message is saved before extraction runs, webhook retries are deduped, the Slack call backs off and retries, and failures get written to the row instead of disappearing into logs.

**[Nimbus Nest Support](https://github.com/halfsin/nimbus-nest-support)** · [live](https://nimbus-nest-support.vercel.app) · [video](https://youtu.be/j_6ZIHSq1bc)

A support assistant that answers only from a company's own documentation and says it does not know when a question falls outside it. Semantic chunking, embeddings, cosine similarity scoring, and a similarity threshold that decides when to refuse rather than guess.

**[LoL Coaching Assistant](https://github.com/halfsin/coaching-chatbot)** · [live](https://lol-coaching-assistant.vercel.app)

The same retrieval architecture applied to a coaching service that was losing leads to slow replies. Answers questions about rates, ranks and availability from the coach's own information, and sends serious inquiries to a booking link.

---

TypeScript · Next.js (App Router) · React · Node · Postgres / Supabase · OpenAI API · Vercel AI SDK · Zod

Open to an apprenticeship or junior engineering role. Los Angeles or remote.

jonathan.devstudio@gmail.com
