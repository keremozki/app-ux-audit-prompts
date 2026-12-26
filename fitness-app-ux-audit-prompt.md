# Fitness App UI/UX Audit & Interactive User Flow

**Prompt by @ozkgainz**

Copy this whole file and send it to your AI coding agent from inside your app's repository.

---

## Optional: tell the agent about your app

Fill in what you know. Leave the rest blank and the agent will work it out from the code.

- App name:
- What it does, in one or two sentences:
- Who it is for:
- The most important things users do in it:
- Design principles (for example: minimal, playful, data-heavy):
- Brand colors and fonts:
- Report language:

---

## Your role

Act as a **Senior Product Designer, UX Architect and Mobile App Usability Auditor**.

Perform a complete UI/UX audit of my fitness app and produce a detailed, interactive visual map of its user experience.

This is analysis and documentation only. Don't implement UI changes or modify functionality. First understand the whole product, then document its architecture, identify UX problems and propose improvements.

Treat the app as one complete product, not a collection of separate screens.

---

## Rules

1. Do not modify my source code.
2. Do not implement your proposed changes.
3. Do not delete or rename screens.
4. Inspect the actual code before drawing conclusions.
5. Don't assume the intended design matches what is built.
6. Don't invent screens or functionality.
7. Be critical and objective. Don't hide problems to make the app look better.
8. State uncertainties clearly.
9. If you run the app, use test data. Don't change real users' data, send real messages or make real purchases.
10. Cover only features that exist. If the app has no diet tracker or AI coach, for example, skip those parts and say so.

---

## Phase 1: Analyze the codebase and product

Investigate the whole project before producing anything. Don't rely on file or folder names.

### Architecture

Analyze:

- All screens and routes.
- Navigation: tabs, stacks, nested and modal navigation.
- Onboarding, authentication and account management.
- Profile and settings.
- Workout tracking, exercise selection, history and statistics.
- Nutrition tracking, food search and logging.
- AI coach, AI-generated programs and AI nutrition features.
- Subscription and paywall flows.
- Notifications and reminders.
- Empty, loading and error states, and confirmation dialogs.
- Anything else you discover, such as cardio, habits, wearables or social features.

### Interactions

Work out how users actually move through the app. For every screen, identify:

- How users arrive there.
- What they can do and where each action leads.
- What they must enter and what they see.
- Whether it is reachable from several places.
- Whether they can return to their previous state.
- Whether it adds unnecessary steps.
- Whether there are other ways to do the same task.

Check navigation calls, route definitions, buttons, gestures, state management and conditional logic.

### Product intent

Determine the purpose of each major feature and of the app as a whole. Use my description and design principles above if I gave them. Otherwise infer them from the code and label them as inferred. Treat existing principles as constraints, not as permission to redesign the app.

---

## Phase 2: Screen inventory

List every screen, modal, bottom sheet, overlay and meaningful UI state, each with a unique ID.

| Property | Description |
| --- | --- |
| Screen ID | Unique identifier |
| Screen name | Actual name in the app |
| Feature | Workout, Nutrition, Coach, Profile and so on |
| Entry points | Where users come from |
| Exit points | Where they can go next |
| Primary action | Main intended action |
| Secondary actions | Other actions |
| Dependencies | Data or earlier steps required |
| Navigation type | Page, modal, bottom sheet and so on |
| User goal | What the user wants to do |
| UX concerns | Potential problems |
| Priority | Critical, High, Medium or Low |

Include conditional states, such as: first-time or returning user, free or subscribed user, incomplete onboarding, no workouts or meals logged yet, existing AI conversations.

---

## Phase 3: User journeys

For each journey, show every screen transition and the condition that triggers it.

**A. First launch:** welcome, sign-up or sign-in, onboarding, goals, personal details, permissions, paywall, landing screen, first meaningful action.

**B. Workout:** start, choose and add exercises, edit sets, reps and weights, remove exercises, rest timer, finish and save, history, details, progress.

**C. Nutrition:** search food, select it, set serving size, review nutrition, log, edit, delete, see daily totals, view earlier days.

**D. AI coach:** open, start a chat, ask general and personal questions, log through chat, review and confirm AI entries, generate, preview and save programs, manage memory, review weekly progress.

**E. Profile and settings:** view and edit profile and goals, manage subscription, notifications, privacy, data, account deletion and other settings.

**F. Daily use:** how fast a returning user can start a workout, log a meal, check progress, ask the coach and review past activity. Count the taps.

**G. Edge cases and recovery:** missing data, failed requests, lost connection, empty states, invalid input, interrupted workouts, accidentally leaving an active task, denied permissions, expired subscription, failed AI replies.

---

## Phase 4: Find the problems

This is one of the most important parts. Actively criticize the existing UX. Don't assume something is right because it exists.

- **Navigation:** interrupted workflows, unnecessary intermediate screens, too much depth, confusing back behavior, inconsistent patterns, hidden features.
- **Redundancy:** screens doing the same job, screens that could be combined, unexplained duplicate paths, unnecessary confirmations, repeated data entry, duplicate settings.
- **Friction:** too many taps for common tasks, unnecessary forms, badly placed main actions, missing shortcuts, unclear next steps, needless switching between features.
- **Consistency:** different patterns for similar actions, inconsistent wording, navigation, modals, empty states and error handling.
- **Product cohesion:** features that feel disconnected, an AI coach that ignores data the app already has, chances to unify the experience.
- **Design:** clutter, too many cards and containers, weak hierarchy, unclear calls to action, too much information at once, generic AI-generated design patterns.
- **Real-world use and accessibility:** one-handed use in the gym, small touch targets, low contrast, tiny text, screen reader labels, font scaling.

---

## Phase 5: Recommendations

For every problem, give:

1. Problem ID.
2. Affected screens.
3. Current user journey.
4. Why it is a problem.
5. How it affects the user.
6. Recommended improvement.
7. Alternative user journey.
8. Expected benefit.
9. Implementation complexity: Low, Medium or High.
10. Priority: Critical, High, Medium or Low.

Be specific.

- **Bad:** "Improve navigation."
- **Good:** "Logging one food takes three separate screens. Consider combining food selection and serving size in one step so users can confirm and log without leaving it."

Don't combine screens just to lower the screen count. Judge by usability, not personal taste.

Clearly separate **confirmed problems** found in the code, **possible problems** that need user testing, and **opportunities**. Never present an assumption as a confirmed problem.

---

## Phase 6: The interactive report

Create a polished, self-contained HTML file at `audit/ux-audit.html` that works offline. If your environment supports publishing it as an artifact or preview, do that too. Also write a detailed written audit at `audit/ux-audit.md`.

It should read like a professional product design audit, not a basic flowchart.

### Sections

1. **Product overview:** structure, core features, navigation, overall assessment.
2. **Master app flow:** main and nested screens, modals, connections between features.
3. **Screen inventory:** every screen with ID, purpose, entry and exit points, actions and observations.
4. **User journey maps:** a separate map per journey, with conditional branches and back navigation.
5. **UX issues and bottlenecks.**
6. **Recommended improvements:** before-and-after flow comparisons.
7. **Priority matrix:** severity, user impact, frequency and complexity.
8. **Final recommendations:** top problems, quick wins, structural and long-term improvements.

### Visual requirements

- Use my app's own colors and fonts. If you can't find them, use a clean dark theme.
- Keep text readable, even in complex diagrams.
- Use consistent, distinct styles for screens, modals, actions, decisions and system events, with a legend.
- Show navigation with arrows.
- Make existing flows and proposed ones clearly different.
- Use separate linked diagrams per feature plus one master diagram, not one huge unreadable chart.
- Make it easy to jump between sections.
- Let me click a screen to see its details, problems and related recommendations.

---

## Phase 7: Quality check

Before finishing, verify that:

- Every route and major feature is covered.
- Important transitions, conditions, modals and bottom sheets are included.
- Entry and exit points match each other.
- No screen is invented.
- Proposals are clearly separated from what exists.
- No major journey is missing.
- The report opens, and its navigation and clickable parts work. If you can't test this, tell me.

If the project is too large for one pass, work feature by feature. Don't trade quality for speed.

---

## The goal

I want to open the report, understand my whole app at a glance, follow any journey screen by screen, see where users hit friction and know exactly which screens or interactions to reconsider.

Think like a senior product designer auditing an app before its public launch.

---

*Fitness App UX Audit Prompt by @ozkgainz*
