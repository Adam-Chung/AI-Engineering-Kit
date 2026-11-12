---
name: angular-signal-conventions
description: "Choose Angular Signals/RxJS state, computed/linkedSignal/effect/untracked, and component/service member ordering. Use when writing or reviewing Angular stateful components or services."
---

# Angular Signal Conventions

Check the installed Angular version and surrounding patterns before using newer APIs.

| Need | Use |
|---|---|
| Local state | signal |
| Read-only derived value | computed |
| Source-dependent state that users can override | linkedSignal, when supported |
| External DOM, storage or third-party side effect | effect or an appropriate render effect |
| Async operators or subscription contract | RxJS; name observables x$ |
| Observable consumed as a signal | toSignal |

- Do not use effects solely to copy state; improve the source of truth or use computed/linkedSignal.
- Effects track signals read during execution. Use untracked for incidental reads, never to hide required dependencies.
- Use onCleanup to release timers, sockets and external instances, not as a state-copy reset switch.
- Change detection alone does not imply equal signal values retrigger effects; inspect equality and dependencies. Signals need no unsubscribe, but subscriptions and external resources still need cleanup.
- Component/directive order: constants → inject → input/model/output → queries → state → derived state → effects → lifecycle → feature-grouped methods.
- Service order: constants → inject → state → derived state/readonly observables → constructor → lifecycle → public API/helpers. Keep semantic variants such as Subject, x$, getter and adapter adjacent.
- Template-facing members must not be private. Prefer signal inputs/outputs where supported; do not force an unrelated full migration.
- Use kebab-case filenames and the project's existing suffix convention.

Sources: [Signals](https://angular.dev/guide/signals), [Effects](https://angular.dev/guide/signals/effect).
