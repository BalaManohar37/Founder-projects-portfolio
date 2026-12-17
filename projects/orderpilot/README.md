# OrderPilot

**AI-assisted business and order-management SaaS for small businesses.**

Live prototype: https://orderpilot.balamanoharjulla.workers.dev/

## Problem

Independent sellers and small businesses often manage orders, product information, customer communication, and promotional content across disconnected tools. OrderPilot explores a simpler workflow that brings practical business tasks together.

## Intended users

- Home-based businesses
- Bakeries and food sellers
- Small online shops
- Independent entrepreneurs

## Implemented and tested in the current prototype

- User sign-in
- Persistent account data across sessions
- AI-assisted generation of product titles, descriptions, and keywords
- Monthly usage counter
- WhatsApp action/sharing workflow
- Subscription and payment integration work

These describe prototype functionality observed during development. They are not a claim that every feature is production-hardened.

## Architecture and technology direction

The deployed application uses Cloudflare Workers for hosting and Supabase for backend services, data, and authentication. AI generation and payment workflows are being developed as part of the application.

## Important reliability and security work

A payment test exposed a critical entitlement issue: subscription access appeared to activate even though the payment was not completed. This must be fixed before real subscriptions are enabled.

Required safeguards include:
- Verify payment status server-side with the payment provider.
- Validate webhook signatures.
- Make webhook processing idempotent.
- Grant or renew entitlements only after verified successful payment.
- Keep secret keys server-side and out of source control.
- Enforce authorization and row-level access controls.
- Add tests for failed, pending, cancelled, duplicated, and successful payments.
- Review database security configuration before launch.

## Current status

**Working deployed prototype — active development.** Further testing, security review, billing correction, and production hardening are required.

## Next milestones

1. Correct and test payment-to-entitlement verification.
2. Review database access policies and server-side authorization.
3. Add automated tests for core order and AI workflows.
4. Improve invoice configuration and tax fields for relevant Indian business use cases.
5. Expand sharing options and customer communication workflows.
6. Add operational monitoring, backups, and clear privacy documentation.
