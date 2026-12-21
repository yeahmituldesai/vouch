<p align="center">
  <img src="docs/vouch_banner.png" alt="Vouch" width="100%" />
</p>

<h3 align="center">Validate product ideas before you build them.</h3>

<p align="center">
  <a href="https://github.com/yeahmituldesai/vouch/releases/latest"><img src="https://img.shields.io/badge/release-vO1-black" alt="Release vO1" /></a>
  <a href="https://github.com/yeahmituldesai/vouch/releases/download/vO1/vouch.apk"><img src="https://img.shields.io/badge/Android-vouch.apk-3DDC84?logo=android&logoColor=white" alt="Download vouch.apk" /></a>
</p>

<p align="center">
  <a href="https://github.com/yeahmituldesai/vouch/releases/download/vO1/vouch.apk"><strong>Download vouch.apk (vO1)</strong></a> •
  <a href="https://github.com/yeahmituldesai/vouch/releases/latest">Release Notes</a> •
  <a href="#use-case">Use Case</a> •
  <a href="#tech-stack">Tech Stack</a> •
  <a href="#architecture">Architecture</a>
</p>

<p align="center">
  <sub>Android install: download <code>vouch.apk</code>, allow <em>Install unknown apps</em> if prompted, and sign in with Google.</sub>
</p>

---

## Use Case

Pitch an idea with a target goal and deadline before writing code. Early adopters vouch, comment, follow founders, and signal purchase intent (or place refundable pre-orders).

- **Beta Mode:** zero-friction demand validation (*"I'm interested"*).
- **Payments Mode:** Razorpay pre-orders with webhook verification and automatic refunds if the goal is missed.

---

## Tech Stack

| Layer | Stack |
|---|---|
| **Mobile** | React Native `0.88`, Expo `SDK 58`, TypeScript, React Navigation, SecureStore, Sentry |
| **Backend** | Node `20+`, TypeScript, Express, Zod, JWT, Helmet, Rate Limiter |
| **Database** | PostgreSQL (`pg`, parameterized SQL, 10 migrations) |
| **Storage** | Cloudflare R2 / Supabase Storage (`@aws-sdk/client-s3`) |
| **Payments & Push** | Razorpay (orders, webhooks, refunds), FCM HTTP v1 |
| **Infra & CI** | Render, GitHub Actions |

---

## Architecture

<p align="center">
  <img src="docs/vouch_architecture.png" alt="Vouch Architecture" width="100%" />
</p>
