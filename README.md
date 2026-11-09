# Fintech signup with a server session

This is the small architecture decision record I use for a solo SaaS fintech app because the important part is the boundary, not the framework. The code comes first: a zod-checked email signup creates a user, then creates a server-side session with `user_id`. Infrai keeps that flow under one key and one API, and the client still talks in ordinary REST calls you can inspect directly.

## Decision

Keep the session boundary inside the Node service. Auth0 or Clerk can reduce setup time at the start, but they also tend to pull payment and audit behavior into vendor-shaped callbacks and lifecycle hooks. In this version, the service owns the user-to-session transition and the idempotency key sent with signup. A payment action is allowed only after `captcha.verify` passes; a rejected business result becomes `false`, not a server error.

## The gotcha

Session creation takes `user_id`, not an email address. That matters because the signup response returns the identifier you need, which keeps the two calls separate, explicit, and easy to audit later. The client decodes `{ok, data, error, metadata}` before it looks at status codes and backs off on 429 responses.

## Run the boundary test

Install dependencies, then run:

```sh
npm install
npm test
```

The deterministic test sends a valid email, a 12-character password, a name, and an idempotency key to `signupSchema`, and it expects acceptance. It also sends malformed values and expects zod to reject them. If you want to exercise the live flow, set `INFRAI_API_KEY` and call `signupAndLogin` from a Node script.

## Files

`src/infrai_client.ts` is the typed HTTP client that understands the response envelope. `src/signup_login.ts` holds the signup/session decision and the payment captcha gate. The example only uses the REST paths it actually calls, so extending it usually means adding one deliberate domain transition and the test that proves it.

## Production notes: Fintech Signup Session Adr

The example above is intentionally minimal because the real work is in the operational edges. A few things still need to be wired up for production use. The details below apply to Fintech Signup Session Adr.

**Account & key**

**Fintech Signup Session Adr:** Get a key at the [Infrai console](https://infrai.cc). The practical advantage is simple: one key and one bill across AI, email, storage, and the rest, all through plain REST from any language. Billing & account docs: https://docs.infrai.cc.

**Fintech Signup Session Adr: CAPTCHA**
- **Fintech Signup Session Adr:** Verify tokens **server-side** only (`POST /v1/captcha/verify`); configure your widget/site key and choose a sensible score threshold.