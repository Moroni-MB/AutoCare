# AGENTS.md

## Project: AutoCare Companion

AutoCare Companion is a cross-platform mobile app that helps people understand, organize, and maintain the vehicles they own. The app should make vehicle information easy to review, maintenance history easy to record, and upcoming service needs easy to remember.

This document is the project source of truth for scope, product direction, technical decisions, and development checkpoints. Update it when an important project decision changes.

## Product goal

Build a trustworthy, privacy-conscious mobile app for iOS and Android that gives each user a clear overview of their vehicles and their maintenance history.

The first usable release should allow a user to:

1. Create an account and sign in securely.
2. Add, edit, and remove multiple vehicles.
3. Select a vehicle and view its key information on the home screen.
4. Record fuel-ups and maintenance services.
5. Review vehicle-specific history in a chronological timeline.
6. See basic totals and upcoming reminders on the home screen.

The app should be useful before automated manufacturer recommendations are implemented. Recommendations based on public vehicle documentation are a planned later feature, not a requirement for the first release.

## Product principles

- **Useful first:** prioritize accurate records, reminders, and a simple overview over decorative features.
- **Trustworthy:** never present an estimate or recommendation as a confirmed manufacturer requirement.
- **Private by default:** users may access only their own accounts, vehicles, fuel-ups, maintenance records, and reminders.
- **Cross-platform:** share as much business logic and UI code as practical between iOS and Android.
- **Progressive enhancement:** the basic app must work without a 3D vehicle model, external vehicle API, or automated documentation parser.
- **Simple data entry:** recording an oil change or fuel-up should take only a few steps.

## Initial scope

### In scope for the first release

- Email/password account creation and sign-in.
- Sign-out and password reset.
- A user profile with multiple vehicles.
- Vehicle fields: year, make, model, trim, nickname, VIN or other identifier if the user chooses to provide it, current odometer reading, and optional photo.
- A vehicle selector available from the main app experience.
- Home dashboard for the selected vehicle.
- Odometer display.
- Fuel economy fields for average city MPG and highway MPG when known.
- A maintenance summary showing recent services, upcoming reminders, and basic spending totals.
- Fuel-up records containing date, odometer reading, gallons or liters, price per unit, total cost, fuel type, and optional notes.
- Maintenance records containing service title, service type, date, odometer reading, cost, provider, and optional notes.
- A combined vehicle history timeline for fuel-ups and maintenance services.
- Manual service reminders with a due date and/or due odometer reading.
- Edit and delete flows for user-owned vehicle and history records.
- Empty states, loading states, validation messages, and useful error messages.
- Basic accessibility support, including readable contrast, dynamic text where practical, labels for controls, and support for screen readers.

### Planned after the first release

- Manufacturer-based maintenance recommendations.
- Importing recommendations from public owner manuals, maintenance schedules, or other reliable public documentation.
- Automatic calculation of service intervals by time and mileage.
- Push notifications for upcoming services.
- Vehicle images or 3D vehicle models selected by year, make, model, and trim.
- Cloud backup and multi-device synchronization beyond the initial backend.
- Exporting vehicle history as CSV or PDF.
- Sharing a vehicle record with another trusted user.
- Fuel price or location integrations.
- Optional vehicle data integrations such as telematics or OBD-II.

### Out of scope for the first release

- Diagnosing mechanical problems from symptoms.
- Giving safety-critical repair instructions without clear disclaimers and authoritative sources.
- Guaranteeing that a service is required based only on an estimated interval.
- Automatic access to a vehicle's private or manufacturer account.
- Selling parts, booking repair shops, or processing payments.
- Collecting precise location data unless a future feature explicitly requires it and the user opts in.

## Target users

- Vehicle owners who want a simple maintenance log.
- New drivers who need help understanding routine vehicle care.
- Families or individuals who own more than one vehicle.
- People who want a record of maintenance costs and mileage over time.

## Core user experience

### Home dashboard

The home screen is centered on one selected vehicle. It should contain:

- Vehicle name or nickname and basic identifying information.
- A vehicle visual. Start with a reliable fallback card or user-provided photo; treat a 3D model as an enhancement that does not block the dashboard.
- Current odometer reading.
- Average city MPG and highway MPG, with an explicit “not available” state when values are unknown.
- Next upcoming service or reminder.
- Recent maintenance activity.
- Total maintenance spending for the selected vehicle over a useful period, such as all time or the current year.
- Total fuel spending and a basic fuel-up summary when enough records exist.
- A clear action to add a fuel-up, maintenance service, or reminder.

The dashboard must always make it clear which vehicle is selected. Aggregated values must never combine vehicles accidentally.

### Vehicle management

Users should be able to add multiple vehicles, switch between them, edit their information, and remove them after a confirmation step. Deleting a vehicle should clearly explain whether its associated records will also be deleted.

The app should not require a VIN for the first release. If a VIN is accepted, validate its format as appropriate, minimize exposure, and do not display it unnecessarily.

### History screen

The history screen belongs to the selected vehicle and displays fuel-ups and maintenance services together in a timeline sorted from newest to oldest by default. If the product requirement changes to earliest-to-oldest, support that as a sort option rather than hard-coding one assumption.

Each timeline item should show:

- Title.
- Record type, such as Fuel-up, Oil Change, Tire Rotation, or Other Maintenance.
- Service or fuel-up date.
- Odometer reading when available.
- Cost.
- Optional short note or provider.

Provide filters for record type and a way to sort by newest or oldest. The list should have a clear empty state for a vehicle with no records.

### Reminders and recommendations

The first release supports reminders entered by the user. A reminder may be based on a date, an odometer reading, or both.

Future automated recommendations must be treated as a separate source from user-entered reminders. Every recommendation should eventually include:

- The vehicle configuration it applies to.
- The source document or source URL.
- The publication or retrieval date when available.
- The interval or reasoning used.
- A statement that it is informational and should be verified against the owner's manual or a qualified professional.

Do not scrape, summarize, or present public documentation until its licensing, reliability, update process, and source attribution have been reviewed.

## Recommended technical direction

### Mobile framework

Use **React Native with Expo and TypeScript** for the initial implementation.

Reasons:

- One shared application codebase for iOS and Android.
- Physical-device testing can begin with Expo Go or a development build, without requiring a simulator.
- TypeScript provides safer models for vehicles, records, reminders, and API responses.
- React Native has a broad ecosystem for navigation, forms, authentication, secure storage, charts, and notifications.
- Native modules can be introduced later if a feature requires them.

Do not use web-only React as the mobile implementation. If the project later needs deep native integrations, move from Expo-managed features to an Expo development build or bare React Native deliberately and document the reason.

### Suggested application layers

- **Presentation:** React Native screens and reusable components.
- **Navigation:** authenticated and unauthenticated route groups, plus vehicle-aware navigation.
- **State:** server state separated from local UI state. Prefer a typed query/cache solution for remote data and a small store for session and selection state.
- **Domain:** calculations, validation, reminder status, and timeline sorting in testable TypeScript modules.
- **Data access:** a single API client/repository layer. Screens should not contain raw database queries.
- **Backend:** a managed authentication and database service or a small typed API with a relational database. Choose one before implementation and document its authorization model.
- **Security:** secure token storage provided by the platform or a trusted library; never store passwords or long-lived secrets in plain text.

### 3D vehicle visualization

The 3D view is a product enhancement, not a prerequisite for the first vertical slice. Begin with a stable vehicle card and optional static image. Evaluate a glTF/GLB model viewer only after the vehicle dashboard and data model work reliably on both platforms.

If 3D is implemented, it must include:

- A loading and fallback state.
- A model-not-found state.
- Reasonable performance on supported devices.
- No dependency on downloading a large model before the rest of the dashboard becomes usable.

### Data model direction

At minimum, the backend should represent these entities:

- `User`: authentication identity and account metadata.
- `Vehicle`: owner ID, year, make, model, trim, nickname, odometer, MPG values, optional VIN, and timestamps.
- `FuelUp`: owner ID, vehicle ID, date, odometer, quantity, unit, unit price, total cost, fuel type, notes, and timestamps.
- `MaintenanceRecord`: owner ID, vehicle ID, service title/type, date, odometer, cost, provider, notes, and timestamps.
- `Reminder`: owner ID, vehicle ID, title/type, due date, due odometer, status, source, and timestamps.

Every vehicle-specific table must have an owner relationship that can be enforced by backend authorization. The client must not be the only security boundary.

Store monetary values in the smallest currency unit, such as cents, rather than floating-point dollars. Store dates in a consistent server format and convert them for display. Use explicit units for distance, volume, fuel economy, and currency so future localization is possible.

## Privacy and security requirements

- Require authentication before showing private vehicle data.
- Enforce owner-level authorization on every read, create, update, and delete operation.
- Never rely on a vehicle ID supplied by the client without verifying that it belongs to the authenticated user.
- Keep authentication tokens and sensitive local data in secure platform storage.
- Do not log passwords, tokens, VINs, private notes, or full API responses containing personal data.
- Use HTTPS for all network traffic outside local development.
- Validate and sanitize input on both client and server.
- Minimize the data collected. VIN should be optional in the initial release.
- Document account deletion and what happens to associated records.
- Provide a privacy policy before production release.
- Use test accounts and fake vehicle data in development and automated tests.
- Review third-party SDK permissions before adding them.

## Development checkpoints

### Phase 0 — Product and technical foundation

- [ ] Confirm the app name, target audience, supported countries, units, and currency.
- [ ] Confirm the first-release scope and explicitly defer automated recommendations and advanced 3D if necessary.
- [ ] Create the React Native/Expo TypeScript project.
- [ ] Run the starter app on at least one physical iOS device.
- [ ] Confirm the Android development and testing path.
- [ ] Establish formatting, linting, type checking, and a basic test command.
- [ ] Add environment-variable documentation and ensure secrets are not committed.
- [ ] Create the initial navigation and folder structure.

**Checkpoint:** a clean starter app runs on a physical device, and a new contributor can understand how to install, run, lint, type-check, and test it.

### Phase 1 — Authentication and secure account boundary

- [ ] Choose the authentication and backend provider.
- [ ] Implement account creation, sign-in, sign-out, and password reset.
- [ ] Add loading, invalid-credentials, offline, and expired-session states.
- [ ] Store session information securely.
- [ ] Add backend authorization rules for user-owned data.
- [ ] Test that one account cannot read or modify another account’s records.

**Checkpoint:** an authenticated user can enter the app, and cross-account access tests fail safely.

### Phase 2 — Vehicle management

- [ ] Implement the vehicle data model and migrations/schema.
- [ ] Build add, edit, view, switch, and delete vehicle flows.
- [ ] Validate required fields and sensible odometer/MPG values.
- [ ] Add an empty state for users with no vehicles.
- [ ] Persist the selected vehicle safely across app launches where appropriate.
- [ ] Add unit and integration tests for vehicle ownership and switching.

**Checkpoint:** a user can manage multiple vehicles and every vehicle shown belongs to the signed-in user.

### Phase 3 — Home dashboard vertical slice

- [ ] Build the selected-vehicle dashboard with real backend data.
- [ ] Display odometer, city MPG, highway MPG, upcoming reminder, recent activity, and spending summaries.
- [ ] Add clear loading, empty, unavailable, and error states.
- [ ] Ensure all summaries are scoped to the selected vehicle.
- [ ] Add manual refresh and sensible cache behavior.
- [ ] Use a vehicle card or photo as the initial visual fallback.

**Checkpoint:** a user can open the app and understand the selected vehicle’s current status without entering any history.

### Phase 4 — Fuel-up and maintenance records

- [ ] Build reusable forms for fuel-ups and maintenance records.
- [ ] Validate dates, costs, quantities, odometer values, and required titles/types.
- [ ] Implement create, edit, and delete operations.
- [ ] Build the combined timeline for the selected vehicle.
- [ ] Add newest/oldest sorting and record-type filters.
- [ ] Verify that totals and dashboard summaries update after changes.
- [ ] Test duplicate submissions, retries, offline errors, and partial failures.

**Checkpoint:** a user can record a fuel-up or service and immediately find it in the correct vehicle’s timeline and summaries.

### Phase 5 — Manual reminders and notification readiness

- [ ] Build create, edit, complete, and delete reminder flows.
- [ ] Support date-based and odometer-based reminders.
- [ ] Define overdue, upcoming, completed, and dismissed states.
- [ ] Display the next relevant reminder on the dashboard.
- [ ] Design notification permissions and opt-in behavior before enabling push notifications.

**Checkpoint:** reminders are understandable, vehicle-specific, and useful even if push notifications are not yet enabled.

### Phase 6 — Visual quality, accessibility, and reliability

- [ ] Establish a small design system for colors, typography, spacing, cards, buttons, forms, and status messages.
- [ ] Test on a small and large iPhone and at least one Android device.
- [ ] Test slow network, no network, expired sessions, empty data, and backend errors.
- [ ] Test dynamic text, screen-reader labels, touch target sizes, and color contrast.
- [ ] Add analytics only after privacy review and with data minimization.
- [ ] Profile list rendering and dashboard performance.

**Checkpoint:** the first-release flows are understandable and stable on supported physical devices.

### Phase 7 — Recommendation research and 3D enhancement

- [ ] Decide which public documentation sources are permitted and reliable.
- [ ] Design source attribution, update tracking, and conflict handling.
- [ ] Create a recommendation schema separate from user-entered reminders.
- [ ] Build a small, reviewable prototype using a limited set of vehicles.
- [ ] Add explicit “verify with owner's manual” language.
- [ ] Evaluate 3D model licensing, file size, performance, and fallback behavior.
- [ ] Add 3D only if it improves the experience without slowing the core dashboard.

**Checkpoint:** recommendations and 3D are independently useful enhancements and cannot compromise privacy, correctness, or basic app usability.

## Definition of done for features

A feature is complete only when:

- The happy path works on a physical iOS device and the intended Android test device.
- Loading, empty, validation, offline, and error states are handled.
- User-owned data is authorized on the backend.
- The feature has appropriate unit, integration, or end-to-end tests.
- Type checking and linting pass.
- Sensitive information is not exposed in logs or error messages.
- The UI is accessible enough for the supported release.
- The project documentation is updated when behavior, setup, or architecture changes.

## Working rules for coding agents

- Read this file before making project changes.
- Preserve existing user changes and inspect related files before editing them.
- Prefer small, reviewable changes that keep the app runnable.
- Do not add a dependency when a platform API or existing project utility is sufficient.
- Do not hard-code account IDs, vehicle IDs, secrets, service intervals, or manufacturer claims.
- Keep business rules in testable domain modules rather than burying them in screen components.
- Treat user-entered records and automated recommendations as different data sources.
- When a requirement is ambiguous, choose the smallest reversible implementation and document the assumption.
- Before declaring a milestone complete, run formatting, linting, type checking, tests, and a physical-device smoke test when available.
- Update the relevant checkpoint in this file only after the implementation has been verified.

## Suggested initial folder structure

```text
src/
  app/                 # navigation, providers, session bootstrap
  components/          # reusable presentation components
  features/
    auth/
    vehicles/
    dashboard/
    fuelUps/
    maintenance/
    reminders/
  domain/              # types, validation, calculations, sorting
  data/                # API client, repositories, query definitions
  hooks/
  theme/
  utils/
  test/
```

Keep the structure flexible. A feature may be reorganized when the codebase provides evidence that another structure is clearer, but the separation between presentation, domain logic, and data access should remain.

## Open decisions to resolve early

- Backend/authentication provider.
- Whether the first release supports only miles/MPG and USD or includes metric units and localization.
- Whether the timeline default is newest-first or oldest-first.
- Which currencies and date formats are supported.
- Whether a VIN is stored, encrypted, or omitted from the initial release.
- Whether reminders are local-only initially or synchronized through the backend.
- Minimum iOS and Android versions.
- Whether users can attach receipts or photos to maintenance records.
- The source and licensing approach for future vehicle documentation and 3D models.
