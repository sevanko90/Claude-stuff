## Coding principles
- Organise folders by feature, not technical type (no catch-all `models/`, `controllers/`).
- Name things for what they do: `cancelToken`, not `token`. Matters most for classes and public properties.
- Write idiomatic code; idiomatic names win over the naming rule above.
- Use abstractions/interfaces where the language supports them, for testability and swappable implementations.
- Reuse or extend existing code before writing near-duplicates.
