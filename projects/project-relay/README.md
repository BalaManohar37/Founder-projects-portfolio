# Project Relay

**A partner-led concept for responsible use of voluntarily contributed, unused internet bandwidth.**

## Vision

Explore whether people can opt in to contribute unused connectivity through a transparent system, with any eventual commercial network use handled only through properly authorized infrastructure partners.

## Strategy

The selected direction is to build the platform and contributor experience while evaluating licensed, legitimate network partners for any real traffic handling. The project must not bypass internet-provider terms, local law, network controls, or the rights of the connection owner.

## Prototype direction

The initial scope is monitoring-first. It is intended to study device health, connection quality, contributor controls, and transparent status reporting before any bandwidth-routing capability is considered.

Initial technology direction:
- React, TypeScript, Vite, and Tailwind for the web interface.
- Cloudflare Workers and D1 for backend services and data.
- A Windows .NET contributor application for local monitoring.

This is the planned architecture direction; it does not imply that a production network or paid contributor service is operating.

## Non-negotiable safeguards

- Explicit, informed, revocable contributor consent.
- Clear disclosure of what is measured, shared, and potentially transmitted.
- No hidden traffic routing or silent installation.
- No access to personal files, browsing content, credentials, or unrelated device data.
- Strong authentication, authorization, encryption, and auditability.
- Abuse prevention, rate limits, partner controls, and incident response.
- Legal and ISP/contract review before any live traffic-sharing capability.
- No earnings or payout claims until a compliant, tested partner model exists.

## Current status

**Research and monitoring-first prototype planning.** Partner due diligence, legal review, threat modelling, and technical validation remain necessary.

## Next milestones

1. Define a threat model and data-minimization policy.
2. Build a local-only monitoring prototype.
3. Document exactly what telemetry is collected and why.
4. Test consent, pause, uninstall, and revocation controls.
5. Evaluate qualified infrastructure partners and legal requirements.
6. Only consider network traffic functionality after independent review and explicit authorization.
