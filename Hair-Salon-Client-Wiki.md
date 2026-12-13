Hair Salon Client is a Flutter MVP for discovering fictional hair salons and
booking appointments in a demonstration session. It uses Clean Architecture
boundaries and BLoC/Cubit for state management. The project is intended to
connect to Hair Salon Management in the future; it does not currently have a
backend or connect to the desktop application's database.

## Contents

- [Getting started](#getting-started)
- [Using the demo](#using-the-demo)
- [Architecture](#architecture)
- [Location and privacy](#location-and-privacy)
- [Testing and CI](#testing-and-ci)
- [Limitations and roadmap](#limitations-and-roadmap)
- [Contributing](#contributing)
- [Further documentation](#further-documentation)

## Getting started

Install a stable Flutter SDK compatible with Dart `>=3.1.5 <4.0.0`, then run:

```bash
flutter pub get
flutter run
```

The public demo credentials are `demo@hairsalon.app` and `Demo1234`. They are
mock data and must not be used for a real account. Registration and password
recovery are also simulated; no recovery email is sent.

## Using the demo

1. Sign in with the demo credentials or register a temporary demo account.
2. Search the five fictional salons by city or name, or choose to use location.
3. Open a salon, select a service and an available time, and review the booking.
4. Confirm the booking and view it in the bookings section.
5. Cancel an eligible appointment more than 24 hours before it starts; cancelled
   bookings remain in the session history.

Availability is rechecked by the mock before confirmation. It prevents a
duplicate slot within the current session, and retries can reuse an in-memory
idempotency key. These checks do not coordinate bookings between devices.
Signing out or deleting the demo account clears the session's bookings. Session,
profile and booking data are held in memory and disappear when the app restarts.

The interface supports Spanish and English for navigation, parts of
authentication and settings. Other screens and error messages are not yet fully
translated.

## Architecture

Feature pages and BLoC/Cubit components use domain models and repository
contracts. Mock repositories implement those contracts, and `AppDependencies`
is the composition root. Domain code does not depend on Flutter or HTTP.

```mermaid
flowchart LR
  UI[Pages and BLoC / Cubit] --> Domain[Domain models and contracts]
  Mock[In-memory repositories] --> Domain
  Future[Future REST adapters] --> Domain
  Composition[AppDependencies] --> Mock
```

- `lib/features/auth/`: demo authentication, validation and profile contracts.
- `lib/features/salons/`: salon search, data and detail screens.
- `lib/features/bookings/`: availability, booking and cancellation.
- `lib/features/profile/` and `lib/features/settings/`: profile and settings UI.
- `lib/app/`: dependency composition, routing and themes.
- `lib/l10n/`: localization resources and lookup.
- `test/` and `integration_test/`: unit, widget and integration tests.

See [Architecture](docs/architecture.md) for the booking sequence and state
management details. The [API contract](docs/api-contract.md) and
[management mapping](docs/hair-salon-management-mapping.md) describe a future
integration, not a deployed service.

## Location and privacy

Location is optional and is requested when the user chooses to use it. The app
compares the position locally with the centres of Madrid and Valencia and
selects a supported city within approximately 30 km. This is a demo
approximation, not reverse geocoding or distance-ranked salon search. Manual
city search remains available without location permission, and application
settings can be opened to manage the permission.

Coordinates are not sent to a backend. The demo has no real authentication,
email delivery, payments, push notifications or remote account deletion. See
[Privacy and security limits](docs/privacy-security.md) for the boundaries and
requirements of a production implementation.

## Testing and CI

Run the checks used by the GitHub Actions workflow:

```bash
dart format --output=none --set-exit-if-changed lib test integration_test
flutter analyze --no-fatal-infos
flutter test
```

The analysis command reports informational findings without failing the job;
warnings and errors remain fatal. Flutter 3.50.1 reports informational SDK
deprecations described in [decision 0002](docs/decisions/0002-material-sdk-compatibility.md).
The integration flow and mobile-device behavior require separate validation;
see [MVP status](docs/status.md) for recorded results and outstanding checks.

## Limitations and roadmap

- Complete English translations across feature screens and errors.
- Validate booking, accessibility, permissions and recovery paths on Android
  and iOS, and verify setup from a clean checkout.
- Confirm CI results for the current workflow.
- When a backend is available, add real authentication, durable storage,
  server-side authorization and booking concurrency control.

The [project roadmap](PROJECT.md) contains phase-level acceptance criteria.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) and the
[open issues](https://github.com/ManuelAf-ConnectApp/HairSalonClient/issues)
for ways to help. Keep domain code independent of Flutter and infrastructure,
and distinguish simulated behavior from real services in code and docs.

## Further documentation

- [English README](README.md) and [Spanish README](README.es.md)
- [Architecture](docs/architecture.md)
- [Future API contract](docs/api-contract.md)
- [Hair Salon Management mapping](docs/hair-salon-management-mapping.md)
- [Privacy and security](docs/privacy-security.md)
- [MVP status and backlog](docs/status.md)
