# Audio

> **Placeholder.** The audio system is still the old implementation. A rewrite is
> planned but has not started; this page will be filled in afterwards.

## Current state

- Audio packages (ManagedBass) are referenced by the core project.
- The audio manager has not been integrated with the `Application` module
  lifecycle yet, so it is not documented as a stable API.

## What to expect from the rewrite

- An audio module mounted like the other modules, with the same two-phase
  shutdown.
- Sample / track handles with deterministic disposal, following the resource
  model described in [Application Modules](Application-Modules).
- Thread-safe playback control dispatched from the application thread.

Until then, treat anything under `Legacy/` as internal and subject to change.
