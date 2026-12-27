<p align="center">
  <img src="fiber-banner.png" alt="Fiber" width="640">
</p>

<p align="center">
  <b>One stack for Flutter apps and their Dart backends.</b><br>
  Typed services, a widget kit that follows each device family, local-first packages, and lints that keep it all consistent.
</p>

<p align="center">
  <a href="https://fiber.tools">fiber.tools</a> ·
  <a href="https://pub.dev/publishers/fiberstudio.app/packages">pub.dev</a>
</p>

---

### The app and its services

| Package | What it does |
|---|---|
| [fiber_app](https://pub.dev/packages/fiber_app) | Navigation and generated routes, typed assets and strings, a theme per device family, and the widgets every screen reads. |
| [fiber_services](https://pub.dev/packages/fiber_services) | Services from your `@Service` classes, typed preferences, a persistent job queue, the device, and test doubles. |
| [fiber_app_spec](https://pub.dev/packages/fiber_app_spec) | One description of every widget, facet and theme part, so the kit and its tools agree on each parameter. |
| [fiber_app_lints](https://pub.dev/packages/fiber_app_lints) · [fiber_services_lints](https://pub.dev/packages/fiber_services_lints) | Analyzer plugins that check screens, assets, strings, services and jobs in the editor. |

### On the device, local-first

| Package | What it does |
|---|---|
| [fiber_database](https://pub.dev/packages/fiber_database) | One encrypted SQLite database shared by every package that stores data. |
| [fiber_analytika](https://pub.dev/packages/fiber_analytika) | Sessions, screens, journeys, funnels and replays, recorded on the device. |
| [fiber_network_media](https://pub.dev/packages/fiber_network_media) | Images and files downloaded once and kept under a budget, in an encrypted store. |
| [fiber_chrono](https://pub.dev/packages/fiber_chrono) | Every service call timed, with its call tree and device context. |
| [fiber_blackbox](https://pub.dev/packages/fiber_blackbox) | Dart, Flutter and native crashes with their stack trace and context. |
| [fiber_log](https://pub.dev/packages/fiber_log) | Logs per launch in the encrypted database, exported to replay a bug. |
| [fiber_opaldb_dart](https://pub.dev/packages/fiber_opaldb_dart) | Typed models, queries, changes and sync for the opaldb engine. |

### The backend

| Package | What it does |
|---|---|
| [fiber_scribe_backend](https://github.com/d-fiber/fiber_scribe_backend) | Routes written as Dart classes, served by the compiled scribe engine. |
| [fiber_scribe_services](https://github.com/d-fiber/fiber_scribe_services) | `@Service` classes, a generated registry and test doubles for the server. |

### Foundations

| Package | What it does |
|---|---|
| [fiber_parity](https://pub.dev/packages/fiber_parity) | Value equality without code generation. |
| [fiber_observable](https://pub.dev/packages/fiber_observable) | Typed values and collections a view reads now and follows after. |
| [fiber_json](https://pub.dev/packages/fiber_json) | Models that read and write themselves as JSON. |
| [fiber_env](https://pub.dev/packages/fiber_env) | Typed compile-time constants from a `.env` file. |
| [fiber_lint](https://pub.dev/packages/fiber_lint) | The lint rules every Fiber project starts from. |
