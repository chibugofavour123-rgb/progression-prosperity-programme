# Architecture Notes

## Status

These are initial design constraints, not a final technical architecture. The implementation stack has not yet been selected.

## Product shape

PPP is envisioned as a responsive personal application with modular areas sharing a consistent task, reminder and progress model.

Potential high-level components:

1. **Presentation layer:** dashboard, navigation, forms, lists and accessible views.
2. **Application logic:** validation, prioritisation, reminders and progress calculations.
3. **Data layer:** structured records for goals, tasks, appointments, learning, projects and finances.
4. **Integration boundary:** optional connections to external services, isolated from core functionality.
5. **Export and backup:** user-accessible export and a documented recovery process.

## Initial data domains

- Goals and milestones
- Tasks and follow-ups
- Reminders and recurring routines
- Career opportunities and applications
- Courses, skills and learning records
- Projects and notes
- Content plans and platform activity
- Budgets, transactions and savings goals
- Appointments and important dates

The exact schema should be refined before implementation. Sensitive data should be minimised and separated where practical.

## Technical selection criteria

The chosen stack should:
- support a maintainable, testable application;
- have a credible free or self-hostable path for an individual user;
- avoid mandatory paid APIs;
- support authentication and appropriate access controls;
- make data export and backup practical;
- have good documentation and an active ecosystem;
- avoid locking core functionality to one AI provider.

## Integration safety

External integrations should be optional and off by default. Start with the least-privileged access possible, such as read-only scopes where available. Do not send messages, publish posts, submit applications, modify external records or make payments without a separate explicit user action and confirmation.

## Deployment

No hosting provider or deployment target has been selected. A provider's free tier may change; verify current limits before making it a project dependency.
