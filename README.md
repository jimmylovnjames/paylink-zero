# PayLink Zero

**Autonomous Zero-Touch Multi-Chain Crypto Payment Request Engine**

Revenue flows directly to `0x57822099b3fa0a9bd4770dfdd606184847ae89de` (Rabby wallet).

## Live System
- Worker: https://paylink-zero.workers.dev
- GitHub: This repo

## Core Mechanism
Create shareable payment links. Creator pays micro fee (~$0.04 on Base) to your Rabby wallet. Customer pays directly to recipient. On-chain verification. Zero custody. Zero ads.

## Architecture
- Cloudflare Worker (full stack)
- D1 (payment_requests table)
- KV (gas cache, rate limits)
- Cron (cleanup every 6h)

## Quick Start (for you or forkers)
1. Deploy Worker with Wrangler or MCP
2. Bind D1 + KV
3. Visit live URL and create first request

First revenue possible within minutes of going live.

Built for 24/7 autonomous operation. Exponential growth via referral codes and shareable links.