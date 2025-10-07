Functional Requirements:

* Display clustered pins for Offers and Needs within a bounding box.
* Toggle tabs: Offers / Needs / Both.
* Filter by tags, distance, availability window, language, accessibility notes (e.g., wheelchair‑friendly), safety flags.
* Search: prefix search over title + tags; geospatial radius search; saved searches.
* Privacy: users can set a fuzzy location (e.g., neighborhood) or exact location.
* Create/edit/delete Offer or Need with title, description (markdown), tags, schedule, and location radius.
* Drafts and quick templates; default to public visibility.
* Auto‑tag suggestions (simple TF‑IDF/embedding later; MVP: keyword list).
* Expiration reminders; archive after expiry.
* Express interest → opens a Match with lightweight chat.
* Scheduling proposals (date/time) with calendar ICS export.
* Mark as done → propose minutes → both users confirm to mint a Ledger entry.
* Dispute minutes → escalate to MOD.
* Balance view per user; ledger with filters.
* Transfer minutes as gifts (optional, with limit/day to prevent abuse).
* Reciprocity nudges: display give/receive ratio privately; public display is off by default.
* Create threads, reply, react; tag threads; quote link Offers/Needs.
* Moderation tools: lock thread, pin post, move to category, hide.
* Report content/user; triage inbox for MODs.
* Soft‑delete & shadow‑ban tools; transparency log for administrative actions.
* Keyword and tag limits to prevent spam; rate‑limit posting and DMs.
* Age‑appropriate zones; no paid ads; strict ban on illegal/unsafe services (configurable policy list).
* Email‑magic‑link or phone‑OTP login. Social login optional.
* Minimal profile: handle, pronouns optional, languages, availability notes.
* Consent screens for location and data usage; GDPR/CCPA exports.
* Dashboards: daily active users, new posts, completion rates, dispute queue, tag usage heatmap.
* Configuration: policies, tag taxonomy, map provider keys, SMTP/SMS gateway, closed‑beta invites.
* Data export (CSV/JSON) for Offers/Needs/Ledger.


Elicitation Questions

* Who is eligible to join? Invite‑only, open signup, or community‑sponsored?
* How are moderators selected and rotated? What powers must be auditable?
* Which service categories are prohibited or require extra review?
* Are partial hours allowed (e.g., 15‑minute granularity)? Any weekly caps? 
* Should gifting of hours be allowed? If yes, should there be daily/weekly limits?
* In what cases can admins reverse confirmed ledger entries (fraud, coercion)?
* What is the default location precision (exact vs neighborhood vs city)?
* What identity checks (if any) are acceptable (zero‑knowledge proof, invite trust, community vouch)?
* What content should auto‑trigger review (e.g., minors + in‑person meets)?
* Who curates the initial tag taxonomy and synonyms? Are tags localized per language?
* Should users create free‑form tags, or select from curated sets only?
* Do we need accessibility tags (wheelchair access, sign language) at MVP?
* What forum categories launch with the product? Are DMs allowed without a match?
* Is anonymity allowed in forums? If so, under what constraints?
* Which languages must the application be at launch?
* What are the minimum viable metrics for the admin dashboard?
