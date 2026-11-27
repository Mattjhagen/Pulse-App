# **MMG Field — Technical Product Overview**

### **AI-first field sales intelligence and workforce automation platform**

## **1. Product overview**

MMG Field is a native, AI-first mobile application designed to unify the daily operations of door-to-door sales representatives into a single intelligent workspace.

Unlike traditional CRM and workforce management applications, Field uses artificial intelligence as its central orchestration engine. It combines conversation intelligence, location awareness, automated data entry, CRM synchronization, scheduling, performance analytics and continuous personalized sales coaching.

The application is designed to operate independently or as part of the broader MMG enterprise software ecosystem.

Its primary objective is to eliminate administrative friction so representatives can focus on selling while AI handles documentation, organization and professional development.

**Product philosophy: Listen. Understand. Act. Coach.**

## **2. Technology stack**

| Layer                          | Technology                                             |
| ------------------------------ | ------------------------------------------------------ |
| Mobile application             | React Native / Expo                                    |
| Programming language           | TypeScript                                             |
| Native navigation              | Expo Router                                            |
| Android distribution           | Locally compiled signed APKs                           |
| iOS distribution               | Future native release                                  |
| Web application                | Next.js 16                                             |
| Backend runtime                | Node.js                                                |
| Backend communication          | REST APIs                                              |
| Database                       | PostgreSQL architecture with existing demo persistence |
| Native session storage         | Secure device storage                                  |
| Particle rendering             | Proposed React Native Skia / GPU-accelerated rendering |
| Animation                      | Proposed Reanimated                                    |
| AI architecture                | Provider-independent orchestration                     |
| Infrastructure                 | Self-hosted Ubuntu Linux                               |
| Hosting hardware               | Dell PowerEdge R510                                    |
| Reverse proxy and connectivity | Cloudflare Tunnel                                      |
| Process management             | systemd                                                |
| Version control                | Private GitHub repository                              |
| Development                    | Codex-assisted engineering                             |

The application architecture is intended to support both cloud-based and locally hosted AI models without becoming permanently dependent on a single AI provider.

## **3. System architecture**

# **MMG FIELD**

Native Android / iOS client

Audio · GPS · User interaction · Local storage

**Secure API gateway**

Authentication · Authorization · Validation

## **MMG Intelligence Engine**

AI orchestration and contextual reasoning

Speech processing

Contextual memory

Tool execution

Policy enforcement

Territory

CRM

Calendar

Sales

Coaching

Messaging

**Data and persistence layer**

PostgreSQL · Secure audio storage · Event history

### **External integration layer**

[image](https://www.google.com/s2/favicons?domain=https://salesforce.com\&sz=32)

&#x20;Salesforce

[image](https://www.google.com/s2/favicons?domain=https://hubspot.com\&sz=32)

&#x20;HubSpot

[image](https://www.google.com/s2/favicons?domain=https://calendar.google.com\&sz=32)

&#x20;Google Calendar

[image](https://www.google.com/s2/favicons?domain=https://outlook.com\&sz=32)

&#x20;Outlook

Third-party field sales systems · Custom APIs

Target system architecture. Several components remain planned rather than implemented.

## **4. Native mobile interface**

The visual identity is inspired by Super Ivy, with an immersive, minimalist interface designed to feel like a natural extension of the phone.

[Purple Apps - iPhone and iPad Apps by David Picknell](https://images.openai.com/static-rsc-4/ObNqR40gV3F8i195cuEw-GluE4pnKoYz1jOGZGrqSBc9wpPrMazIJz3rdOqSn_NEeegHmIGpJz9e32ZqS7MWlJAWvpL85AYXGqslGMKEV3Ni6pCAVQEx4ITEAFrKqp9-OGgB9lwTsqQXeVAPNR_yTKepYgIVcvW9CbNWjJzdwkM?purpose=inline)

**MMG Field design language**

- OLED-black backgrounds.
- Animated three-dimensional gold particle orb.
- Floating translucent navigation dock.
- Native gesture-driven bottom sheets.
- Contextual menus.
- Haptic feedback.
- Audio-reactive animations.
- Compact performance metrics.
- Edge-to-edge native presentation.

The particle orb is the primary interaction point between the representative and the AI. It contains no microphone icon, buttons or text internally. Instead, its movement communicates application state, responding dynamically to sound during authorized recording and eventually to AI-generated speech.

The interface targets mobile viewports of 390 × 844 and 360 × 640 logical points, with adaptive scaling, accessible touch targets and native safe-area handling.

## **5. Central AI orchestration engine**

The intelligence engine is responsible for understanding representative activity and converting natural-language interactions into structured, executable business operations.

Its proposed internal architecture consists of:

| Component             | Responsibility                                                 |
| --------------------- | -------------------------------------------------------------- |
| Speech-to-text engine | Transcribes recorded conversations                             |
| Language model        | Understands context and intent                                 |
| Entity extraction     | Identifies names, addresses, dates and customer information    |
| Context engine        | Associates interactions with representative and territory data |
| Memory service        | Retains relevant authorized historical context                 |
| Tool registry         | Defines available business operations                          |
| Policy engine         | Enforces permissions and automation rules                      |
| Task executor         | Performs validated business actions                            |
| Event processor       | Coordinates activity and synchronization                       |
| Coaching engine       | Generates personalized sales feedback                          |
| Speech synthesis      | Provides future conversational voice responses                 |

The AI does not directly execute arbitrary database queries. It requests structured operations through a controlled tool interface, with deterministic backend validation.

Example proposed tools:

```
interface FieldIntelligenceTools {
  logDoorKnock(input: DoorKnockInput): Promise<Result>;
  createLead(input: LeadInput): Promise<Result>;
  updateLead(input: LeadUpdate): Promise<Result>;
  scheduleCallback(input: CallbackInput): Promise<Result>;
  searchCRM(input: CRMQuery): Promise<Result>;
  syncCRM(input: SyncRequest): Promise<Result>;
  getPerformance(input: PerformanceQuery): Promise<Result>;
  generateCoaching(input: CoachingContext): Promise<Result>;
  summarizeInteraction(input: InteractionInput): Promise<Result>;
}
```

Every action must be authorized, validated, auditable and correctable.

## **6. Conversation intelligence**

Inspired by Siro, Field will provide native conversation recording, transcription and analysis without requiring representatives to switch applications.

The proposed processing pipeline:

Authorized conversation recording

Encrypted audio persistence

Speech-to-text transcription

AI contextual analysis

Structured information extraction

Validation and permission checks

Business action execution

Personalized coaching

Audio processing will support recording duration, pause and resume, playback, background recording where authorized, interruption handling and secure offline upload queues.

The future intelligence engine will identify sales objections, customer interests, purchase intent, pricing discussions, follow-up requests and opportunities for representative improvement.

## **7. Example intelligent workflow**

Consider a representative knocking on a customer's door and having the following consented conversation.

EXAMPLE CUSTOMER INTERACTION

"I'm currently paying Cox $85 a month. Your fiber service sounds interesting, but my husband isn't home right now. Could you come back Tuesday around six?"

**AI-extracted information**

| Current provider      | Cox                               |
| --------------------- | --------------------------------- |
| Current monthly cost  | $85                               |
| Customer interest     | Fiber internet                    |
| Objection             | Decision-maker unavailable        |
| Disposition           | Callback requested                |
| Requested appointment | Tuesday, 6 PM                     |
| Address               | Requires GPS/address verification |

**Proposed automated actions**

Log completed door knock

Create or update lead

Schedule verified callback

Synchronize with connected CRM

Generate sales coaching feedback

**AI coaching example**

You successfully identified the customer's current provider and monthly spending. Next time, try asking about their current service speed and reliability before arranging the callback. That will help you prepare a more relevant recommendation.

Illustrative workflow. External writes require appropriate authorization, and ambiguous scheduling details require clarification.

This entire workflow could eventually happen with minimal manual data entry.

## **8. Intelligent territory management**

Field will use authorized location services and interaction context to assist with field activity tracking.

The location engine will support GPS coordinates, reverse geocoding, assigned territory boundaries, visited addresses, scheduled revisits, map visualization and location-associated customer interactions.

Potential door-knock events will be determined using multiple sources of evidence rather than treating GPS proximity or an isolated sound as proof of a visit.

Proposed event structure:

```
{
  "event_type": "door_knock",
  "representative_id": "rep_001",
  "timestamp": "2026-11-27T14:30:00-06:00",
  "location": {
    "latitude": 41.25,
    "longitude": -96.01,
    "accuracy_meters": 8
  },
  "interaction_id": "interaction_001",
  "disposition": "callback_requested",
  "source": "ai_assisted",
  "verification_status": "pending_review",
  "sync_status": "pending"
}
```

Location collection will be restricted to authorized work sessions, with representative-visible controls and correction mechanisms.

## **9. Universal CRM and calendar connectors**

One of Field's most commercially important architectural features is its ability to coexist with a company's existing software.

Organizations will not be required to migrate their entire CRM infrastructure to MMG before adopting Field.

**Field Intelligence**

**Universal connector interface**

OAuth · Field mapping · Validation · Synchronization

[image](https://www.google.com/s2/favicons?domain=https://salesforce.com\&sz=32)

Salesforce

[image](https://www.google.com/s2/favicons?domain=https://hubspot.com\&sz=32)

HubSpot

[image](https://www.google.com/s2/favicons?domain=https://calendar.google.com\&sz=32)

Google Calendar

[image](https://www.google.com/s2/favicons?domain=https://outlook.com\&sz=32)

Microsoft Outlook

&#x20;MMG CRM

&#x20;Custom APIs

The connector framework will support OAuth authentication, secure credential storage, configurable field mapping, external record identifiers, bidirectional synchronization where appropriate, duplicate prevention, rate limiting, conflict resolution, retries and audit logging.

This creates a modular adoption strategy in which organizations can initially use Field alongside their current CRM and gradually migrate to the broader MMG platform.

## **10. Continuous AI sales coaching**

Field will provide personalized, evidence-based professional development throughout the representative's workday.

1. **Morning briefing**

   Review territory assignments, daily goals, appointments and personalized preparation.
2. **During field operations**

   Record authorized interactions, extract leads, log activity and organize follow-ups.
3. **Between conversations**

   Identify successful techniques, missed opportunities and relevant objection-handling strategies.
4. **Periodic debriefing**

   Provide configurable reviews, such as every two hours, analyzing actual performance and conversation outcomes.
5. **End-of-day review**

   Summarize accomplishments, conversion metrics, improvement opportunities and tomorrow's commitments.
6. **Long-term development**

   Deliver personalized roleplay, training recommendations and progress tracking.

Coaching will be designed to support representatives rather than function primarily as a management surveillance mechanism. AI assessments will not automatically determine disciplinary or termination decisions.

## **11. Data architecture**

The proposed database architecture separates operational business records from conversation intelligence and AI-generated actions.

| Data entity         | Purpose                                 |
| ------------------- | --------------------------------------- |
| `organizations`     | Enterprise tenant boundaries            |
| `users`             | Identity and account management         |
| `roles`             | Authorization and permissions           |
| `representatives`   | Workforce profiles                      |
| `territories`       | Geographic assignments                  |
| `work_sessions`     | Authorized field activity periods       |
| `door_knocks`       | Individual visit records                |
| `interactions`      | Customer conversation metadata          |
| `recordings`        | Protected audio references              |
| `transcripts`       | Conversation text                       |
| `leads`             | Customer opportunities                  |
| `appointments`      | Callbacks and scheduling                |
| `sales`             | Sales and installation records          |
| `commissions`       | Representative earnings                 |
| `coaching_sessions` | AI-generated development feedback       |
| `ai_actions`        | Proposed and executed AI operations     |
| `integrations`      | Connected external services             |
| `sync_queue`        | Pending synchronization operations      |
| `audit_logs`        | Security and operational accountability |

These are proposed logical entities, not a verified list of existing database tables.

## **12. Offline-first architecture**

Field must remain operational in neighborhoods with unreliable cellular connectivity.

The application will support encrypted local persistence, cached authorized territory data, pending recordings, local activity logging, lead drafts and callback drafts.

Synchronization will use persistent queues, idempotency identifiers, retry policies and conflict resolution.

**Native client**Local encrypted records

**Persistent synchronization queue**Retry · Deduplication · Validation

**MMG backend**Authoritative business records

Core manual operations must remain available even when AI processing is unavailable.

## **13. Security and privacy**

The security architecture is intended to include enterprise-grade authentication, role-based authorization, tenant isolation, encrypted storage and transmission, secure native session management, configurable recording consent, auditable access, recording retention and deletion controls.

Additional requirements include server-side AI action validation, protection against conversation-based prompt injection, restricted integration credentials and prevention of cross-account data leakage.

Recording must be visibly indicated and appropriately consented. Customer conversations must not be transmitted to external AI providers until the appropriate privacy requirements and provider configuration are approved.

## **14. The broader MMG ecosystem**

**MMG Field**

AI-powered representative workspace, recording, territory, CRM and coaching.

Current development priority

**MMG Command**

Executive intelligence, recruitment, workforce management, performance, commissions and administration.

Development temporarily frozen

**MMG Connect**

Enterprise messaging, team collaboration, announcements and workforce communication.

Development temporarily frozen

Three distinct applications sharing a common enterprise backend and future intelligence engine.

## **15. Current development status**

| Component                                  | Status                             |
| ------------------------------------------ | ---------------------------------- |
| Enterprise web platform                    | Built                              |
| Shared backend and APIs                    | Operational demo                   |
| Three native Android applications          | Compiled                           |
| Local signed APK build pipeline            | Operational                        |
| Distinct application branding              | Verified                           |
| Native authentication                      | Previously verified                |
| Field v7 authenticated rendering           | Regression identified              |
| Field v8 stabilization                     | In development, pending acceptance |
| Premium native redesign                    | Specified                          |
| Animated recording orb                     | Designed                           |
| Native conversation recording              | Planned                            |
| AI orchestration engine                    | Architecture defined               |
| Automatic lead generation                  | Planned                            |
| Intelligent calendar                       | Planned                            |
| GPS-assisted activity tracking             | Planned                            |
| Salesforce and CRM connectors              | Planned                            |
| Continuous AI coaching                     | Planned                            |
| Native iOS distribution                    | Deferred                           |
| Production database and security hardening | Incomplete                         |

## **16. Long-term commercialization**

The architecture is designed to evolve into a multi-tenant enterprise SaaS product that can serve industries beyond fiber internet sales, including residential solar, telecommunications, security systems, roofing, insurance, home improvement and other direct-sales organizations.

Potential revenue models include per-representative subscriptions, enterprise licensing, AI usage tiers, premium conversation intelligence, CRM integration packages and deployment or customization services.

MMG could become the first enterprise customer without being the only intended market.

## **Executive technical summary**

**MMG Field is an AI-native, mobile-first sales enablement platform combining conversational intelligence, autonomous administrative assistance, geospatial activity tracking, enterprise CRM interoperability and continuous personalized sales coaching within a unified native mobile experience.**

Its central intelligence engine transforms authorized real-world customer conversations into structured business intelligence and validated operational actions.

Rather than requiring representatives to manually manage software, Field manages routine software workflows on their behalf.

The long-term objective is to create an intelligent operating environment for the entire direct-sales industry.

**The representative sells. Field listens, understands, organizes and coaches.**

The current technical blockers are authenticated rendering stability, physical acceptance of the next Android build, production-grade persistence and selection of AI providers. The architecture described above reflects our agreed product roadmap, not a claim that all capabilities have already been implemented.
