# SabiHustle

"Wetin you sabi? We go you business plan." Users enter their skills, budget, and country;
the app calls Claude to generate a personalized business dossier (3 ideas, startup costs,
marketing plan, profit estimate).

- Free-tier hosting: Vercel
- Subscription paywall: Paystack (monthly, non-owner users only) — works natively for
  Nigerian cards, bank transfer, and USSD with no foreign business entity required
- Rate limiting + subscription cache: Upstash Redis (free tier)
- AI generation: Anthropic API

Owner emails (you) bypass payment and rate limits entirely.

> **Why Paystack instead of Stripe?** Stripe does not currently support direct signup
> for businesses registered in Nigeria — you'd need a foreign entity (e.g. a US LLC) to
> use it. Paystack (which Stripe acquired in 2020) is built for Nigeria natively:
> local cards, bank transfer, USSD, and recurring billing, with no workaround needed.

---

## 1. Get your accounts (all have free tiers)

| Service | What it's for | Free tier |
|---|---|---|
| [Vercel](https://vercel.com) | Hosting | Yes, generous for this app's traffic |
| [Anthropic Console](https://console.anthropic.com) | AI generation | Pay-as-you-go, no monthly fee |
| [Paystack](https://paystack.com) | Subscription billing | Free to integrate, ~1.5% + ₦100 per local charge (capped) |
| [Upstash](https://upstash.com) | Redis (rate limiting + subscription cache) | Yes, 10K commands/day free |

## 2. Set up Paystack

1. Sign up at [paystack.com](https://paystack.com) with your Nigerian business or
   individual details — no foreign entity needed.
2. Go to **Payments → Plans → Create Plan**. Set a name (e.g. "SabiHustle Monthly"),
   an amount (in Naira), and interval "Monthly." Save it and copy the **Plan Code**
   (starts with `PLN_...`) — this is `PAYSTACK_PLAN_CODE`.
3. Go to **Settings → API Keys & Webhooks** and copy your **Secret Key** — this is
   `PAYSTACK_SECRET_KEY`. Use the **test key** (`sk_test_...`) while developing, switch
   to `sk_live_...` when you go live.
4. Stay on this page — you'll add the webhook URL here in step 4, after you have a
   deployed URL.

## 3. Set up Upstash Redis

1. Create a free database at [upstash.com](https://upstash.com) (choose the Redis product).
2. From the database dashboard, copy the **REST URL** and **REST Token** —
   these are `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN`.

## 4. Deploy to Vercel

1. Push this folder to a GitHub repo.
2. In Vercel, click **Add New → Project**, import the repo.
3. Before the first deploy, add all environment variables from `.env.example`
   under **Settings → Environment Variables**:
   - `ANTHROPIC_API_KEY`
   - `ANTHROPIC_MODEL` (optional, defaults to `claude-sonnet-4-6`)
   - `PAYSTACK_SECRET_KEY`
   - `PAYSTACK_PLAN_CODE`
   - `UPSTASH_REDIS_REST_URL`
   - `UPSTASH_REDIS_REST_TOKEN`
   - `OWNER_EMAILS` — your own email(s), comma-separated, to bypass payment
   - `NEXT_PUBLIC_APP_URL` — fill in after your first deploy gives you a URL
     (e.g. `https://sabihustle.vercel.app`)
4. Deploy. Grab the resulting URL and update `NEXT_PUBLIC_APP_URL`, then redeploy.

## 5. Connect the Paystack webhook

The webhook is what marks a user as "active" after they pay, and "canceled" if a
recurring charge fails repeatedly — without it, no one's subscription would ever activate.

1. In the Paystack Dashboard, go to **Settings → API Keys & Webhooks**.
2. Set the **Webhook URL** to: `https://your-app.vercel.app/api/webhook`
3. Save. No separate signing secret is needed — the webhook is verified using your
   `PAYSTACK_SECRET_KEY`, which you've already set.

## 6. Test it end to end

1. Visit your deployed URL.
2. Enter your **own** email (from `OWNER_EMAILS`) — you should be able to generate
   immediately, no payment needed.
3. Enter a different email — you should be redirected to Paystack's payment page. Use
   Paystack's [test card](https://paystack.com/docs/payments/test-payments) in test mode
   to complete a subscription.
4. After paying, go back to the app and generate again with that same email — it should
   now work, since the webhook marked it "active."

Switch `PAYSTACK_SECRET_KEY` to your live key when you're ready to charge real users.

---

## How the gating works

Every request to `/api/generate` is checked in this order:

1. **Owner bypass** — if the submitted email is in `OWNER_EMAILS`, skip straight to
   generation. No payment, no rate limit.
2. **Subscription check** — otherwise, look up the email's status in Redis. If it's not
   `"active"`, return a 402 with a checkout link instead of calling Claude.
3. **Rate limit** — even paying subscribers are capped (default: 10 generations/day/email)
   so no single account can run up unbounded Anthropic API cost. Adjust the limit in
   `lib/redis.js` (`getGenerateLimiter`).
4. **Generate** — only after passing all three does the app call the Anthropic API.

This order matters: the rate limiter never even runs for non-subscribers, and the
Anthropic API is only ever called after both checks pass — so an unpaid or over-limit
user can never trigger a paid API call.

## Cost notes

At current Anthropic pricing, each generation costs roughly $0.005–$0.02 depending on the
model you choose (`ANTHROPIC_MODEL` in your env vars). At a modest monthly price with a
10/day generation cap, your worst-case AI cost per subscriber per month is well under
your subscription revenue. Switch to `claude-haiku-4-5-20251001` for the cheapest option
if quality holds up for your users; check `https://docs.claude.com` for current model IDs
and pricing before launch, as these change over time.

## Local development

```bash
npm install
cp .env.example .env.local   # fill in your keys
npm run dev
```

Paystack webhooks won't reach `localhost` directly — use a tunneling tool like
[ngrok](https://ngrok.com) and point the Paystack webhook URL at the tunnel to test the
payment flow locally.
