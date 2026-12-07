# V1 Product Brief — Personal Portfolio and Web Development Business Platform

- **Status:** PM baseline for implementation planning
- **Planning baseline:** 7 December 2026
- **Owner:** Abhishek Mishra

## Product Decision

Build a focused personal portfolio and client inquiry website. V1 must establish credibility through real work and make it easy for a prospective client to request a conversation. Keep the implementation small enough to launch and operate reliably.

> **Content integrity rule:** This brief records product decisions. It does not authorize publishing personal information, client work, images, testimonials, or contact details that have not been verified and approved by the owner.

## Audience and Offer

- **Primary audience:** Small businesses in India seeking a professional website.
- **Secondary audience:** Startup founders seeking a focused web application or MVP.
- **Additional audience:** Recruiters and engineering peers assessing Abhishek's technical experience.

### V1 Services

- Business websites
- Portfolio and landing pages
- Focused web applications
- Website redesign and maintenance (supporting service)

E-commerce services are deferred until there is a suitable project example and a clearly defined delivery package.

### Pricing Decision

Use custom quotes for V1. Explain the discovery and estimation process; do not publish unverified prices.

## Visitor Experience and Pages

- **Home:** Clear offer, short introduction, selected work, service summary, and calls to action.
- **About:** Verified background, working approach, and skills without inflated proficiency claims.
- **Services:** Scope, deliverables, process, and who each service fits.
- **Work:** Real projects with concise problem and solution summaries.
- **Case studies:** Context, constraints, implementation choices, trade-offs, and outcomes where substantiated.
- **Contact:** Inquiry form, response expectation, and approved contact channels.

Target up to three strong project examples (publish fewer if fewer are ready). Never invent work, outcomes, client identities, testimonials, or metrics. Use images and logos only with explicit permission.

## Inquiry Flow

Required and optional fields to scope an initial conversation:

- Full name (required)
- Email (required)
- Phone or WhatsApp (optional)
- Project type (required)
- Budget range (required)
- Target timeline (required)
- Project description (required)

Requirements:
- Server-side validation on all inputs
- Clear privacy notice and receipt confirmation
- Durable storage in PostgreSQL with a generated reference number
- Email delivery failures must never lose the inquiry; failures must be visible in the admin inbox and manually retryable

## V1 Admin

- Protected inquiry inbox only (review submission, view reference and status/audit history, update status, retry failed notifications).
- No public registration.
- Keep project, service, FAQ, and testimonial content in the codebase for V1; defer custom CMS CRUD until update frequency justifies it.

## Out of Scope for V1

- Online payments, invoicing, client portals, and project management
- E-commerce implementation as a promoted service
- Public accounts or multi-tenant access
- Custom CMS for all public content
- Complex CRM automation
- Microservices, Kubernetes, Kafka, Elasticsearch, or GraphQL
- Fabricated testimonials, client logos, project outcomes, or proficiency claims

## Delivery Sequence and Exit Criteria

1. **Content and offer:** Approve service descriptions, verified biography and skills, project materials and rights, inquiry destination, and privacy wording.
2. **Vertical slice:** Store one real project in PostgreSQL, expose it through the Spring Boot API, and render it from Next.js.
3. **Public site:** Complete agreed pages and case studies; verify mobile layout, keyboard access, metadata, and links.
4. **Inquiry workflow:** Verify server validation, durable storage, reference generation, retryable notifications, rate controls, and the protected inbox.
5. **Launch readiness:** Demonstrate full visitor journey, admin access controls, backup restoration, monitoring, and rollback procedure.

## Owner Facts Required Before Publication

All items below remain `PENDING OWNER VERIFICATION` and must not be guessed:

| Area | Status | Notes |
|---|---|---|
| Accurate biography, location/market wording, skills, and availability | Pending owner verification | |
| Service inclusions, exclusions, and delivery expectations | Pending owner verification | |
| Real project descriptions, links, screenshots, and usage permissions | Pending owner verification | Up to 3 verified projects |
| Inquiry destination email and public phone, WhatsApp, or booking link | Pending owner verification | |
| Privacy notice, data retention period, and final inquiry form wording | Pending owner verification | |
| Domain and final brand presentation | Pending owner verification | |
