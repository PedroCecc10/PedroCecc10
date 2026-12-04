# keep building

Hey, I'm Pedro. I do ops and GTM engineering at [Augment](https://augment.org), an online business school. Based in Paris.

Basically, I build the stuff that keeps the business running: data, automations, RevOps, email, web. I build with AI all day, so I ship on my own what usually takes a whole team.

Workarounds break, so when something goes wrong I go find where it starts and fix it there.

### Stuff I've built

- [Moving 39K tasks a month off Zapier](https://pedrocecc10.github.io/work/zapier-to-worker.html): rebuilt sign-ups and reminders on a Cloudflare Worker. Ran it next to the old setup until the results matched, then switched.
- [Certificates anyone can verify](https://pedrocecc10.github.io/work/verified-certificates.html): a public site to check a certificate is real, plus everything behind it.
- [Fixing what ChatGPT says about us](https://pedrocecc10.github.io/work/ai-visibility.html): AI was giving wrong answers about the school, so I traced them back to the pages feeding them and fixed those.
- [Landing pages from a text file and a photo](https://pedrocecc10.github.io/work/landing-pages.html): drop in the speaker's text and photo, get a live registration page. Every sign-up tracked in BigQuery.
- [Proving a new data pipeline before trusting it](https://pedrocecc10.github.io/work/ads-reporting.html): compared 581 days of ad spend, day by day, before switching.
- [An email system that checks itself](https://pedrocecc10.github.io/work/email-system.html): audited every flow, then built a studio that catches mistakes before anything goes out.
- [Zap Village](https://pedrocecc10.github.io/work/zap-village.html): 144 automations as little robots on a 3D map.

### The code

Clean versions of things I built, with made-up names and data. They all run on your laptop.

- [event-automation-worker](https://github.com/PedroCecc10/event-automation-worker): the Cloudflare Worker that replaced a pile of Zaps for live events.
- [verified-certificates](https://github.com/PedroCecc10/verified-certificates): signed certificates, a public check page, key rotation.
- [pipeline-parity-check](https://github.com/PedroCecc10/pipeline-parity-check): proves the new data pipeline matches the old one, day by day.
- [support-rag-eval](https://github.com/PedroCecc10/support-rag-eval): search for a support desk (keyword + vector), with a test that scores it.
- [email-studio](https://github.com/PedroCecc10/email-studio): MJML emails that get checked before anything is sent.
- [zap-village](https://github.com/PedroCecc10/zap-village): a Zapier account as a 3D village of robots. [Play with it](https://pedrocecc10.github.io/zap-village/).
- [claude-usage-ledger](https://github.com/PedroCecc10/claude-usage-ledger): shows where my AI usage goes, call by call.
- [claude-code-skills](https://github.com/PedroCecc10/claude-code-skills): the skills and hook I use to keep long jobs in small, fresh sessions.
- [gmail-multi-inbox-cli](https://github.com/PedroCecc10/gmail-multi-inbox-cli): a few Gmail inboxes from the terminal. Drafts only, it can't send.
- [scrubbed-backup](https://github.com/PedroCecc10/scrubbed-backup): backs up my work to git with the secrets stripped out. Won't push if one slips through.
- [garmin-cli](https://github.com/PedroCecc10/garmin-cli): my running data from Garmin into SQLite.

### What I use

| | |
|---|---|
| AI | Claude Code, MCP servers, my own skills and hooks, subagents, RAG with pgvector |
| Languages | Python, JavaScript and TypeScript, SQL, Bash |
| Data | BigQuery, Airbyte, Coupler.io, Looker Studio, Postgres, SQLite |
| Automation and hosting | Cloudflare Workers, Zapier, n8n, Vercel, Supabase, Cloud Run, GitHub |
| Revenue and CRM | Stripe, HubSpot, Klaviyo, Intercom, Typeform |
| Web and tracking | Next.js, Framer, Builder.io, Google Tag Manager, Meta Conversions API |
| Design and email | Figma, MJML |
| Outbound | Clay, lemlist |

### Say hi

[Portfolio](https://pedrocecc10.github.io) · [LinkedIn](https://www.linkedin.com/in/pedro-ceccarelli-865451293) · pceccarelli81@gmail.com
