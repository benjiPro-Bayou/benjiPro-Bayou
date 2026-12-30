<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Tessema Binyam-Bayou, software engineer. Banking, payments and messaging." width="100%">
</picture>
</p>

I build systems end to end: Go services on PostgreSQL, with React, Next.js and React Native apps on top. Most of my work is in banking, payments and communication, built for how people work and pay in Ethiopia.

## Selected work

### [Binas Core](https://github.com/benjiPro-Bayou/BinasMicrofinance-Core)
A microfinance and core banking system, in active development. One protected core is designed to hold all the money, and the programs around it can fail without stopping the branches. Offices, sign-in, roles, Vault-managed secrets and a tamper-evident audit trail work today. [What works and what doesn't yet](https://github.com/benjiPro-Bayou/BinasMicrofinance-Core/blob/HEAD/docs/status.md)

`Go` `PostgreSQL` `Vault` `Next.js` `React Native`

### [Loop](https://github.com/benjiPro-Bayou/loop-media)
A short-video social platform that runs on your own servers: a modular Go backend, web and mobile apps, and four staff portals. Coins, gifts and shop orders all settle through a double-entry ledger. The reasoning is written down in [67 decision records](https://github.com/benjiPro-Bayou/loop-media/tree/HEAD/docs/adr).

`Go` `PostgreSQL` `NATS` `OpenSearch` `Keycloak` `Kubernetes` `Next.js` `React Native`

### [BinTalk](https://github.com/benjiPro-Bayou/BinTalk)
Team chat for companies, each in its own isolated workspace. Channels, threads, voice and video calls, messages encrypted at rest, and subscriptions paid through Chapa (Telebirr, CBE Birr and cards).

`Go` `PostgreSQL` `Redis` `WebRTC` `Vault` `Docker`

### [The Smoke Still Finds Me](https://github.com/benjiPro-Bayou/AI-Content-Generation---Film)
An AI short film narrated in Amharic, and the pipeline that makes it. One storyboard file drives every stage, so changing a shot regenerates only that shot.

`Python` `FFmpeg` `Gemini` `FLUX`

**Interface prototypes:** [RemitBridge](https://github.com/benjiPro-Bayou/RemitBridge), sending money to Ethiopia (Next.js), and [Super Awash](https://github.com/benjiPro-Bayou/SuperAwash-MobileBanking), a mobile banking app built around chat (React Native).

## How I work

- **The contract comes first.** In Binas Core and Loop, the API is agreed in OpenAPI, and code is generated from it.
- **Money and access get the hardest tests.** In Binas Core and Loop, they run against a real PostgreSQL in containers.
- **Limits are written down.** Binas Core, Loop and BinTalk each say plainly what is finished and what isn't.
