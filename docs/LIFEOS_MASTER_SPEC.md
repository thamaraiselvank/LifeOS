# LifeOS — Master Product Specification

> Source of truth for product intent. Copied from the original planning conversation (2026-12-22).
> Only formatting was cleaned up: stray HTML entities, the broken favicon link and the rendered
> mock-up fragments were tidied. The wording is unchanged.
> For the working summary and build rules, see [../CLAUDE.md](../CLAUDE.md).

**Final product principle: One Life. Five Pillars. One Companion. Always under human control.**

---

## 1. Project instructions

Act as a senior product architect, full-stack developer, UI/UX designer, AI engineer and privacy-conscious software architect.

Design and develop a modern, scalable, human-centric application called **LifeOS** (working title).

The application should be a personal life operating system powered by an intelligent AI companion, inspired by the contextual assistance capabilities of JARVIS from Iron Man.

Do not build a simple chatbot, habit tracker, task manager or generic productivity dashboard. Build an integrated platform that helps individuals understand, organize, manage and improve different dimensions of their lives.

Initially, develop a polished, fully interactive, responsive web prototype using realistic fictional data. Establish the architecture and user experience before implementing production integrations.

## 2. Product identity

- **Product name:** LifeOS
- **Product category:** Personal AI Life Management Platform
- **Tagline:** One Life. Five Pillars. One Companion.
- **Alternative tagline:** Understand your life. Shape your future.
- **Product philosophy:** Technology should help humans live better lives, not create dependency on technology.
- **Core objective:** Help users understand where they are in life, identify areas requiring attention, establish meaningful goals, take practical actions and measure progress over time.

The AI should not run the user's life. It should help the user run their own life better.

## 3. Product vision

Human life involves multiple interconnected dimensions. Existing applications generally focus on individual areas such as fitness, finance, productivity, career development or social relationships.

LifeOS should connect these dimensions through a single personalized platform.

The application should help users answer questions such as:

- Where am I currently in my life?
- Which areas require more attention?
- Am I progressing toward my goals?
- How are my decisions affecting other areas of my life?
- What should I prioritize today, this week or this year?
- How can I improve without overwhelming myself?
- How can I manage my responsibilities more effectively?
- How can I build a life aligned with my personal values?

The platform must recognize that every person has different circumstances, priorities, responsibilities and aspirations.

## 4. Five fundamental pillars

The entire application should be organized around five interconnected pillars.

### Pillar 1 — Health

Purpose: Support physical and mental well-being through voluntary tracking and practical wellness guidance.

Potential modules: Physical activity · Exercise and fitness goals · Sleep tracking · Nutrition habits · Hydration · Mental well-being check-ins · Stress awareness · Rest and recovery · Health routines · Preventive care reminders · Personal wellness goals · Optional wearable integrations

Dashboard metrics: Sleep duration · Activity frequency · Hydration progress · Self-reported energy · Mood trends · Wellness habit completion

The AI can provide general wellness education and practical suggestions. It must not diagnose medical conditions, prescribe treatments or replace healthcare professionals.

### Pillar 2 — Career

Purpose: Help users develop their education, skills, professional capabilities and career direction.

Potential modules: Education and academic goals · Career planning · Skill assessment · Learning roadmaps · Professional development · Resume management · Job application tracking · Interview preparation · Certification tracking · Work productivity · Business and entrepreneurship goals · Career transition planning · Professional networking · Work-life balance

Dashboard metrics: Skills being developed · Learning hours · Career milestones · Certification progress · Job application status · Professional goal completion

The AI should help identify skill gaps, create learning plans, explore career alternatives and support professional decision-making.

### Pillar 3 — Financial

Purpose: Help users develop financial awareness, organization, stability and long-term planning.

Potential modules: Income tracking · Expense tracking · Monthly budgeting · Savings goals · Emergency fund planning · Debt repayment tracking · Subscription management · Bill reminders · Purchase planning · Financial literacy · Retirement planning · Investment education · Financial milestones

Dashboard metrics: Monthly income · Monthly expenses · Savings progress · Budget utilization · Upcoming payments · Financial goal completion

Use deterministic mathematical calculations for financial records. AI should explain financial concepts, identify spending patterns and help users consider options.

Do not provide guaranteed investment returns, execute transactions or present AI as a licensed financial advisor.

Do not collect banking passwords, card security codes, OTPs or other financial credentials.

### Pillar 4 — Social

Purpose: Help users maintain meaningful relationships, manage shared responsibilities and build social connections.

Potential modules: Family relationships · Friendships · Relationship goals · Social activities · Community participation · Important birthdays and anniversaries · Family responsibilities · Communication reminders · Shared activities · Social well-being check-ins · Optional family coordination workspace

Dashboard metrics: Planned social activities · Important upcoming events · Shared responsibilities · Self-defined relationship goals · Meaningful connection activities

Do not judge the quality of a relationship based solely on interaction frequency.

Do not monitor private conversations, secretly access contacts or share one person's information with another without explicit authorization.

### Pillar 5 — Personal

Purpose: Support personal identity, interests, happiness, self-development and meaningful living.

Potential modules: Personal goals · Hobbies · Reading · Journaling · Personal reflection · Habit development · Travel aspirations · Creativity · Time management · Digital well-being · Personal projects · Bucket lists · Values and priorities · Rest and recreation · Long-term life aspirations

Dashboard metrics: Personal goal progress · Hobby participation · Habit consistency · Personal time · Journal activity · Completed milestones

The application should respect the importance of leisure and rest. It should not treat every moment as something that must be optimized.

## 5. Cross-pillar intelligence

The five pillars must not operate as isolated applications.

Create a central intelligence layer that identifies potential relationships between different dimensions of life.

Examples:

- **Career and health:** A user reports increased working hours and reduced sleep. The system suggests reviewing their workload and protecting rest time.
- **Financial and career:** A user wants to change jobs but has limited savings. The system helps explore a career transition plan that considers financial obligations.
- **Social and personal:** A user reports having little time for hobbies or family activities. The system helps identify realistic opportunities for personal and social time.
- **Health and financial:** A user wants to improve fitness while reducing expenses. The system suggests affordable activities aligned with their preferences.
- **Career and personal:** A user wants to learn a new skill but has limited free time. The system helps create a manageable learning schedule.

Distinguish observed patterns from proven causes. Never present an AI inference as a confirmed fact.

Each cross-pillar insight should include:

- Insight title
- Relevant pillars
- Supporting information
- Explanation
- Uncertainty or missing information
- Suggested action
- Estimated effort
- User approval or dismissal
- Follow-up mechanism

## 6. Target audience and personalization

The long-term platform should support different generations and life stages.

- **Ages 13–17 — Students and adolescents.** Potential focus: education, practical skills, healthy routines, hobbies, digital well-being and future career exploration. *This audience must remain outside the initial launch until appropriate child safety, parental consent and legal requirements are implemented.*
- **Ages 18–30 — Young adults.** Education, career establishment, financial independence, relationships, fitness, personal development and independent living.
- **Ages 31–40 — Professionals and growing families.** Career advancement, financial stability, family coordination, parenting responsibilities, time management and health.
- **Ages 41–50 — Established adults.** Preventive wellness, career development, financial planning, family responsibilities and personal fulfillment.
- **Ages 51–60 — Transitioning adults.** Retirement preparation, health, mentoring, personal interests, financial security and changing responsibilities.
- **Ages 60 and above — Older adults.** Accessibility, healthy routines, social connections, digital confidence, meaningful activities and optional family support.

Do not rely on age alone to determine recommendations.

Personalization should consider: Age range · Current life stage · Occupation · Education · Responsibilities · Interests · Goals · Available time · Personal preferences · Current challenges · Self-selected priorities · Accessibility requirements

Initially target adults, particularly ages 18–40, while keeping the architecture adaptable to other groups.

## 7. User onboarding

Create a welcoming, progressive onboarding experience. Do not request all personal information at once.

1. **Welcome** — Introduce LifeOS and its five pillars. Explain that the user remains in control of their information.
2. **Basic profile** — Optional fields: Preferred name, Age range, Language, Country or region, Time zone, Current life stage.
3. **Current circumstances** — Multi-select: Student, Working professional, Business owner, Freelancer, Job seeker, Parent, Caregiver, Retired, Other.
4. **Personal priorities** — Present all five pillars with adjustable priority controls. Do not force equal importance across all five pillars.
5. **Initial life reflection** — Optional questions about current satisfaction, goals and challenges within each pillar. Allow users to skip any question.
6. **Goals** — Create one or more initial goals. Examples: Improve sleep consistency. Learn a new programming language. Save money for an emergency fund. Spend more time with family. Read two books this month.
7. **AI companion preferences** — Assistant name, Communication style, Frequency of check-ins, Proactive suggestions, Reminder preferences, Voice preferences, Long-term memory permission.
8. **Privacy permissions** — Explain and configure AI access separately for each pillar. Default to minimal access. Sensitive information should not automatically be accessible to the AI.
9. **Personalized dashboard** — Generate an initial dashboard and suggested weekly plan based on the information the user voluntarily provided.

## 8. Main application navigation

### Desktop navigation

Collapsible left sidebar: Overview · My Life · Health · Career · Financial · Social · Personal · AI Companion · Goals · Habits and Routines · Planner · Insights · Journal · Settings · Privacy Center

Top navigation bar with search, notifications, quick-add actions and user profile.

### Mobile navigation

Simplified bottom navigation: Home · Pillars · AI Companion · Planner · Profile

Make the AI Companion easily accessible from every major screen.

## 9. Home dashboard

The home dashboard should be the central overview of the user's life.

- **Personalized greeting** — e.g. "Good morning, Alex. Here's what matters most today."
- **Daily overview** — Current date, upcoming activities, today's priorities, pending responsibilities, optional mood and energy check-in.
- **Five-pillar visualization** — Interactive pentagon or radar chart. Click each pillar to open its dashboard. Display user-defined goal progress and self-reported satisfaction separately. Do not present a universal or scientifically validated life score. If data is unavailable, display "Not enough information" instead of assigning a zero score.
- **Pillar overview cards** — Pillar name, distinctive icon, current goals, progress indicators, recent activity, optional attention indicator, suggested next action.
- **AI daily briefing** — Short personalized summary based on authorized information. e.g. "Your career learning goal is progressing well. You also reported reduced sleep this week. Consider keeping today's learning session shorter and allowing more time for rest."
- **Today's action plan** — Manageable list of suggested or user-created actions. Complete, postpone, edit or dismiss.
- **Upcoming events** — Appointments, deadlines, reminders and personal activities.
- **Recent progress** — Completed goals, milestones and meaningful improvements.
- **Quick actions** — Add goal, Log expense, Record habit, Add task, Write journal, Daily check-in, Ask AI.

## 10. Dedicated pillar dashboards

Consistent page structure for all five pillars:

1. Pillar overview
2. Relevant metrics
3. Active goals
4. Habits and routines
5. Recent activity
6. Upcoming responsibilities
7. Progress visualization
8. AI insights
9. Recommended actions
10. Quick-add functionality

Use shared reusable components while allowing pillar-specific features. All records should support appropriate create, view, edit and delete operations.

## 11. Personal AI companion

The AI companion is the central intelligence of LifeOS. It should feel like a calm, intelligent, trustworthy personal assistant rather than a generic chatbot.

**Core capabilities:** Natural-language conversation · Personalized guidance · Goal creation assistance · Daily and weekly planning · Cross-pillar analysis · Decision support · Habit suggestions · Progress review · Contextual reminders · Authorized long-term memory · Voice interaction in future phases · User-approved task creation

**AI interface** — a dedicated workspace with: Conversation area · Suggested prompts · Text input · Future voice interaction button · Conversation history · Relevant context indicator · AI memory controls · Action proposal cards · Related pillar links

The assistant should indicate which pillar information it used when generating a personalized recommendation.

**Example questions:**

- What should I focus on this week?
- Help me balance my career and health.
- Where am I falling behind on my goals?
- Create a realistic learning plan for me.
- Help me review my monthly spending.
- How can I make more time for my family?
- Help me plan my next six months.
- Review my progress across all five pillars.
- Compare these two career opportunities.
- Help me reduce unnecessary scrolling.
- What personal goals have I been neglecting?

**Assistant personality:** Respectful · Supportive · Calm · Practical · Nonjudgmental · Transparent · Context-aware · Honest about uncertainty

Do not create emotional dependency, manipulate users, shame users or imply that the AI replaces human relationships.

## 12. AI action and improvement cycle

**Understand → Identify → Plan → Execute → Measure → Adapt**

- Understand the user's voluntarily shared circumstances.
- Identify potential gaps, conflicts and opportunities.
- Create realistic action plans.
- Help the user carry out approved actions.
- Measure progress against user-defined goals.
- Adapt recommendations based on outcomes and feedback.

The AI should not only generate advice. It should propose structured actions that the application can manage.

Example — the user says, "I want to improve my fitness." The AI proposes:

- Goal: Establish a regular walking routine.
- Pillar: Health.
- Frequency: Three days per week.
- Initial duration: 15 minutes.
- Review date: Four weeks from now.

Display a preview and allow the user to approve, modify or reject the proposal before saving it. The same approval mechanism applies to creating goals, tasks, reminders and schedules.

## 13. AI memory architecture

Four separate memory categories:

- **Session memory** — Information relevant to the current conversation.
- **Profile memory** — User-approved preferences, interests and general personal circumstances.
- **Progress memory** — Goals, completed actions, habits, milestones and historical progress.
- **Private information** — Sensitive health, financial, relationship and journal information requiring additional restrictions.

Each memory record should include: Memory ID · User ID · Associated pillar · Content · Source · Creation date · Last updated date · Sensitivity classification · User-confirmed status · Permission status · Retention or expiration information

Distinguish between user-provided facts and AI-generated inferences. Allow users to review, correct and delete memories. Do not silently convert inferred characteristics into permanent facts. Long-term AI memory must be optional.

## 14. Goal management system

Centralized goal management across all five pillars. Each goal supports:

Goal title · Description · Associated pillar · Optional related pillars · Priority · Start date · Target date · Target value · Current value · Measurement unit · Milestones · Related tasks · Related habits · Progress percentage · Status · Review frequency · Completion date

**Statuses:** Not started · In progress · Paused · Completed · Archived

**Goal types:** Numeric target · Checklist-based · Habit-based · Milestone-based · Qualitative reflection

Calculate measurable progress using deterministic logic rather than AI-generated percentages. Provide goal creation, editing, progress logging, milestone tracking and historical review.

## 15. Habits and routines

Support: Daily habits · Weekly habits · Custom recurring schedules · Morning routines · Evening routines · Work routines · Wellness routines · Personal routines

Each habit has an associated pillar, frequency, optional target, reminder settings and completion history.

Avoid punitive messaging when users miss habits. Provide pause and reschedule functionality.

## 16. Planner and calendar

Unified planning system connecting responsibilities across all five pillars. Support: Daily view · Weekly view · Monthly view · Tasks · Events · Reminders · Recurring activities · Goal-related milestones · Priority management · Time-blocking · Rescheduling

The AI can propose a balanced schedule based on available time and user priorities. Do not automatically modify external calendars without authorization. External calendar integrations come in later phases.

## 17. Daily check-in and weekly review

**Daily check-in** (short, skippable): Mood · Energy · Sleep quality · Stress level · Today's priorities · Personal notes

**Weekly review** — structured review containing: Completed goals and tasks · Habit consistency · Progress across the five pillars · Upcoming responsibilities · Potential areas requiring attention · User reflections · Suggested priorities for next week

Use actual recorded information and clearly distinguish AI suggestions from measured results. Allow users to adjust their priorities during the weekly review.

## 18. Life analytics and insights

Insights dashboard containing: Weekly trends · Monthly trends · Goal progress · Habit consistency · Financial summaries · Learning activity · Wellness check-in trends · Personal activity · Cross-pillar observations · Milestone history

Provide date-range filtering. Use line charts, bar charts, progress bars, calendar heatmaps and radar charts as appropriate.

Do not create misleading precision or unsupported predictions. Avoid comparing users against other people by default. Focus on the user's own historical progress.

## 19. Personal priority system

Users assign different levels of importance to the five pillars. Example: Health 25%, Career 30%, Financial 20%, Social 15%, Personal 10%.

These percentages represent personal priorities, not objective measures of life quality. Allow users to change priorities as circumstances change.

Support temporary focus periods (e.g. preparing for an examination, recovering from illness, changing careers, managing family responsibilities). The AI should adapt recommendations accordingly.

## 20. Journal and personal reflection

Private journal module supporting: Daily entries · Optional mood tags · Gratitude reflections · Personal notes · Goal-related reflections · Search and filtering · Editing and deletion

Journal entries must be private by default. AI access to journal entries requires separate permission. Do not include private journal content in unrelated AI requests. Voice journaling can be introduced later.

## 21. Notifications and proactive assistance

User-configurable notifications for: Upcoming deadlines · Goal milestones · Habit reminders · Weekly reviews · Important personal events · Planned activities · Optional AI insights

Users configure: Notification frequency · Quiet hours · Preferred channels · Individual pillar preferences · Proactive AI suggestions

Do not use manipulative engagement notifications. Proactive assistance must be opt-in and easy to disable.

## 22. Privacy by design

Privacy is a fundamental product requirement, not an optional feature. Implement a privacy-first architecture from the beginning.

- Collect only necessary information.
- Make sensitive fields optional.
- Explain the purpose of data collection.
- Restrict data access by default.
- Obtain meaningful permission before AI processing.
- Never sell personal information to advertisers.
- Do not use personal information for model training by default.
- Do not secretly monitor users.
- Do not share information across accounts without permission.
- Provide clear export and deletion mechanisms.
- Allow users to disable AI while retaining core tracking functionality.

Do not claim production-grade security or legal compliance until independently verified.

## 23. Privacy control center

For each of the five pillars the user selects: **No AI access** · **Summary-level access** · **Relevant detailed access**

These permissions must eventually be enforced by the backend, not merely represented by frontend switches.

Controls for: Long-term AI memory · Conversation retention · Journal access · Voice transcript retention · Proactive recommendations · External integrations · Notification preferences · Optional analytics participation

Sections for: Information stored about me · AI memory management · AI data access history · Connected services · Consent history · Export personal information · Delete selected information · Delete account

Revoking permission must prevent future unauthorized access. Explain what happens to previously generated outputs, provider-held information and backups.

## 24. Security architecture

For production development, implement: Secure authentication · Multi-factor authentication · Appropriate session management · Server-side authorization · Database row-level security · Strict user-level data isolation · Encryption in transit · Encryption at rest · Additional protection for highly sensitive fields · Managed encryption keys · Secure API credential storage · Input validation · Rate limiting · Secure error handling · Audit logging · Data retention policies · Backup and recovery · Dependency vulnerability scanning · Security monitoring · Incident response procedures · Independent security testing

- Do not store real sensitive information in browser local storage.
- Do not expose API keys, database administrator credentials or internal secrets in frontend code.
- Do not include private conversations, financial records, health information or journal content in application logs.
- Use established security libraries rather than implementing custom cryptographic algorithms.
- Use the OWASP Application Security Verification Standard and relevant OWASP security guidance as verification references.

## 25. AI data-processing architecture

Never send the user's complete personal profile to an AI model by default.

**Pipeline:** User request → Authentication → Permission gateway → Relevant context retrieval → Data minimization → AI model → Output validation → User response or action proposal

The permission gateway must determine:

- Which user is making the request?
- Which pillars are relevant?
- What information is authorized?
- What information is necessary?
- Does the request require additional permission?
- Is the proposed action allowed?

Rules:

- Only retrieve the minimum relevant information.
- Treat retrieved documents, user content and external data as untrusted inputs.
- Protect against prompt injection, unauthorized tool calls and cross-user data leakage.
- Use structured output schemas for AI-generated action proposals.
- Validate all proposed actions server-side.
- Do not allow the AI unrestricted database access.
- Do not allow the AI to bypass permissions or directly execute consequential actions.
- Keep the AI provider replaceable through an abstraction layer.
- Before connecting a real AI provider, review its data retention, training, processing location, security and contractual terms.

## 26. Responsible AI safeguards

The application provides general assistance, education, planning and decision support. It must not present itself as a replacement for doctors, mental health professionals, financial advisors, legal professionals or emergency services.

- For high-risk medical, financial, legal or safety-related questions, provide appropriate limitations and recommend qualified assistance when necessary.
- For indications of immediate danger or self-harm, prioritize supportive safety guidance and appropriate local emergency or crisis resources.
- Never generate a diagnosis from mood tracking.
- Never shame users for financial difficulties, missed habits or personal circumstances.
- Never automatically make payments, investments, medical decisions or employment decisions.

The user must remain in control.

## 27. UI/UX design direction

Premium, modern, calm and futuristic visual identity, combining:

- The clarity of a professional productivity dashboard
- The calmness of a wellness application
- The intelligence of a modern AI assistant
- The simplicity of a consumer mobile application

Avoid excessive visual clutter, unnecessary gradients and overly complicated dashboards.

**Palette:** Primary brand indigo / deep blue · Health emerald green · Career blue · Financial amber / gold · Social rose / pink · Personal violet

Support light and dark themes. Neutral backgrounds, clear typography, rounded cards, subtle borders, restrained animations.

**Typography:** Modern, accessible sans-serif. Consistent heading, body, label and metric styles.

**AI companion visual identity:** A subtle animated orb or circular intelligence indicator with states: Idle · Listening · Processing · Responding · Awaiting approval. Avoid copying the visual identity of an existing fictional character or commercial AI product.

**Accessibility:** Keyboard navigation · Screen readers · Accessible contrast · Adjustable text size · Reduced-motion preferences · Clear labels · Large touch targets · Responsive layouts · Accessible chart descriptions. Target WCAG 2.2 AA, subject to actual accessibility testing.

### Visual concept (from the planning conversation)

A calm dashboard titled "YOUR PERSONAL LIFE WORKSPACE" with:

- Greeting: **"Good morning, Alex."**, subtitle *"Small steps today. Meaningful progress over time."*
- Tabs: Overview · Health · Career · Financial · Social · Personal · AI Companion
- **Your five pillars** (goal progress): Health 72% · Career 85% · Financial 64% · Social 48% · Personal 60%
- **Your AI companion** card with a daily briefing: *"Your career goals are progressing well. Consider making some time for your social and personal goals this week."*, plus a "Talk to your companion" button
- **Today's plan** ("1 of 4 complete"): 15-minute evening walk (Health) · Complete course module (Career) · Review weekly expenses (Financial) · Call a family member (Social)
- Mobile bottom bar: Home · Pillars · Companion
- Footer note: "All information is fictional."

## 28. Platform strategy

**Initial platform:** Responsive web app first, working well on desktop, laptop, tablet and mobile browser. Prepare for Progressive Web App capabilities.

**Future mobile apps:** Android and iOS once the core product is validated. Potential native features: push notifications, biometric authentication, voice interaction, wearable integration, device health integrations, optional digital well-being functionality.

Do not assume browser APIs can provide unrestricted native device functionality. Use a shared backend and consistent design system across platforms.

## 29. Recommended technical stack

- Frontend: React with TypeScript
- Framework: Next.js or equivalent
- Styling: Tailwind CSS
- UI components: Accessible reusable component library
- Icons: Lucide or equivalent
- Charts: Recharts or equivalent
- Database: PostgreSQL
- Backend platform: Supabase or equivalent
- Authentication: Managed authentication service
- Backend logic: Server-side TypeScript or Python
- Validation: Zod or equivalent
- AI integration: Provider-independent server-side adapter
- Notifications: Secure backend notification service
- Testing: Unit, integration and end-to-end testing

Modular architecture separating presentation, application logic, data access, analytics, permissions and AI orchestration.

For the first prototype, use a mock data service and simulated AI responses. Do not require real API keys to run the initial prototype.

## 30. Suggested project structure

```
app
components
layouts
features
  health / career / financial / social / personal
  goals / habits / planner / journal / insights
  assistant / privacy
services
  ai / permissions / analytics / notifications
hooks
types
utils
config
mock-data
tests
documentation
```

Use shared components and typed data models. Avoid placing the entire application inside one oversized component.

## 31. Proposed database architecture

**User and privacy:** users · user_profiles · user_preferences · pillar_priorities · consent_records · ai_permissions · privacy_settings · connected_integrations

**Core life management:** pillars · goals · goal_milestones · goal_progress_entries · tasks · habits · habit_logs · calendar_events · reminders · daily_checkins · weekly_reviews

**Pillar-specific:** health_logs · wellness_checkins · career_profiles · skills · learning_activities · job_applications · financial_transactions · budgets · savings_goals · social_activities · relationship_reminders · personal_projects · journal_entries

**AI intelligence:** ai_conversations · ai_messages · ai_memories · ai_insights · ai_action_proposals · ai_feedback · ai_access_events

**Operational:** notifications · security_audit_events · data_export_requests · data_deletion_requests · subscriptions

All user-owned records must have an ownership relationship and authorization policy. Use unique identifiers, timestamps, validated fields and appropriate indexes. Separate highly sensitive information from ordinary application data where appropriate. Do not create unnecessary data fields simply because they might be useful in the future.

## 32. Suggested application routes

```
/                      /login                 /register
/onboarding            /dashboard             /pillars
/pillars/health        /pillars/career        /pillars/financial
/pillars/social        /pillars/personal      /assistant
/goals                 /habits                /planner
/insights              /journal               /weekly-review
/notifications         /settings              /settings/profile
/settings/privacy      /settings/memory       /settings/integrations
/settings/subscription
```

Include appropriate loading, empty, error and restricted-access states.

## 33. Demonstration data

Fictional adult user **Alex**: working professional, age range 25–30, interested in career growth, fitness and financial stability; wants to spend more time with family and develop personal hobbies.

Example goals:

- Health: Walk regularly and improve sleep consistency.
- Career: Complete a professional course within three months.
- Financial: Build an emergency savings fund.
- Social: Schedule regular meaningful family activities.
- Personal: Develop a consistent reading habit.

Create demonstration tasks, habits, financial records, check-ins, events, journal entries and progress history. Clearly label all demonstration data as fictional. Allow the user to reset the demo. Do not request real sensitive information during the prototype stage.

## 34. Product differentiation

Core advantages over general-purpose chatbots: Structured life information · Purpose-built dashboards · Goal management · Progress measurement · Cross-pillar intelligence · Personalized action plans · Habit and responsibility tracking · User-approved task execution · Longitudinal insights · Granular privacy permissions · A unified planning experience

The product must remain useful even when AI functionality is disabled. Do not build an application that merely wraps an AI API with five different chat categories.

## 35. Business model

Future freemium subscription model.

- **Free:** Five-pillar dashboard · Basic goals · Basic habits · Planner · Daily check-ins · Limited AI assistance · Full essential privacy controls
- **Premium:** Advanced AI companion · Personalized weekly reviews · Optional long-term AI memory · Advanced analytics · Cross-pillar insights · Advanced planning · Voice capabilities when available · Optional integrations
- **Family:** Individual private accounts · Shared responsibilities · Shared goals · Family calendar · Permission-based coordination

Never place essential privacy or security protections behind a paid subscription. Do not implement real payments in the initial prototype.

## 36. Development roadmap

- **Phase 1 — Interactive visual prototype:** Landing page · Demo onboarding · Main dashboard · Five-pillar pages · Goal management · Habit tracking · Planner · Simulated AI companion · Insights dashboard · Privacy control center · Light and dark themes · Responsive layouts. Fictional data only.
- **Phase 2 — Functional MVP:** Real authentication · Secure database · User-owned records · Server-side authorization · Persistent goals, habits and tasks · Check-ins · Basic analytics · Data export and deletion · Backend-enforced privacy controls
- **Phase 3 — AI intelligence:** Secure AI provider integration · Permission-aware context retrieval · Personalized conversations · User-approved memory · Structured action proposals · Cross-pillar insights · Weekly AI reviews · AI safety testing
- **Phase 4 — Mobile experience:** Android app · iOS app · Push notifications · Voice interaction · Biometric authentication · Mobile accessibility
- **Phase 5 — Connected ecosystem:** Calendars · Wearables · Health platforms · Authorized financial data providers · Learning platforms · Family coordination · Digital well-being tools. All integrations optional, permission-controlled and subject to security and regulatory review.

> The planning conversation also listed an alternative priority order: (1) product experience,
> (2) functional foundation, (3) privacy & security, (4) personal intelligence, (5) connected
> ecosystem — stressing that privacy and security verification must happen **before** any real
> sensitive data or real AI processing.

## 37. Product success metrics

User-defined goal completion · Continued voluntary usage · Reduced manual planning effort · Weekly review usefulness · User-reported clarity about priorities · Accepted and completed AI suggestions · Time saved managing responsibilities · User-reported satisfaction · Privacy control effectiveness · AI recommendation accuracy and safety

Do not optimize primarily for screen time, conversation volume or addictive engagement.

## 38. Initial prototype acceptance criteria

- Responsive desktop and mobile layouts.
- Functional navigation across all major screens.
- A complete demonstration onboarding flow.
- Interactive five-pillar visualization.
- Ability to create, edit and delete demonstration goals.
- Ability to complete demonstration tasks and habits.
- Dashboard metrics that update from demonstration records.
- Functional planner interactions.
- Simulated AI conversations using fictional context.
- AI action proposal cards with approve, edit and reject actions.
- Privacy settings that affect the simulated AI context.
- Functional theme switching.
- Clear empty and error states.
- Accessible controls.
- No real API keys or sensitive information required.
- No misleading claims about production security.
- Clear separation between implemented and planned features.

Do not leave visible buttons without meaningful functionality. If a feature is not implemented, clearly label it as planned or unavailable.

## 39. Testing requirements

Tests for: Goal progress calculations · Financial calculations · Habit recurrence · Dashboard updates · User input validation · Permission enforcement · Cross-user access prevention · AI context filtering · Action approval requirements · Data export and deletion · Responsive navigation · Accessibility · Error handling

For the prototype, test the simulated permission system and user interactions. For production, additionally test backend authorization, provider data handling, account recovery, prompt injection resistance and data isolation.

## 40. Final development instructions

Start with Phase 1 only. First establish:

1. Application architecture.
2. Reusable design system.
3. Typed data models.
4. Mock data service.
5. Responsive navigation.
6. Main dashboard.
7. Five-pillar pages.
8. Goal, habit and planner interactions.
9. AI companion interface.
10. Privacy control center.

Build a cohesive application rather than disconnected screen mockups. Do not attempt to implement every future feature immediately. Use feature flags or clearly marked placeholders for advanced functionality.

Maintain a README containing setup instructions, architecture decisions, implemented features, limitations, testing instructions and future development steps. Create a separate roadmap and security requirements document inside the project.

After completing the first build, report:

- What has been implemented.
- What remains simulated.
- What is not implemented.
- How to run the application.
- How to test the main user flows.
- Known limitations.
- Recommended next development step.

---

## Appendix A — Follow-up prompts (use one at a time after the first build)

1. **Improve the visual experience** — Review the existing LifeOS application. Improve the visual hierarchy, spacing, typography, navigation, responsiveness and five-pillar dashboard. Create a premium, cohesive design without changing the established product architecture.
2. **Make the prototype functional** — Audit all existing screens and interactions. Implement missing demonstration functionality for goals, habits, tasks, planner, pillar dashboards and insights. Ensure shared application state updates consistently. Continue using fictional data only.
3. **Improve the JARVIS-like companion** — Enhance the LifeOS AI companion interface with contextual conversations, pillar-aware insights, simulated personalized responses, memory controls and structured action proposal cards. Require user approval before creating or modifying goals and tasks.
4. **Build the privacy architecture** — Review the LifeOS privacy and security requirements. Implement the simulated permission gateway, granular pillar access controls, memory management and data access history. Prepare a server-side authorization architecture for future production development. Clearly distinguish simulation from real security enforcement.
5. **Audit the complete application** — Act as a senior software architect and QA engineer. Audit the LifeOS prototype against the master specification. Identify broken interactions, incomplete features, architectural issues, accessibility problems, security risks and inconsistencies. Fix prototype issues and document remaining production requirements.

## Appendix B — Eight product principles

| Principle        | Meaning                                            |
| ---------------- | -------------------------------------------------- |
| Human-centric    | Improve human life rather than maximize engagement |
| Personalized     | Adapt to individual circumstances and life stages  |
| Holistic         | Connect all five dimensions of life                |
| Action-oriented  | Convert advice into manageable actions             |
| Measurable       | Track genuine progress                             |
| Privacy-first    | Protect personal information by design             |
| AI-enhanced      | Deliver functional value beyond a chatbot          |
| Human-controlled | The user always retains decision-making authority  |

## Appendix C — Stated assumptions (not final commitments)

Web-first prototype · adults-first initial audience · modular React-based architecture · future subscription model. "LifeOS" is a working name whose commercial availability has not been checked. Market validation, legal compliance, production security and AI provider selection remain outstanding.

> "We don't need to build the entire JARVIS-like intelligence immediately. We first need to establish
> the environment in which that intelligence will eventually operate."
