Structure:

- `lint-canary/` - Files that break lint rules on purpose. `lint:canary` fails when a linter stops reporting them. Do not fix them.

tests/

- tests/unit/ : Contains unit tests that run in a Node.js environment using Vitest. These tests focus on individual functions and modules without browser dependencies. Should be fast and isolated.

Each subdirectory should follow same structure as src/ for easy mapping between source files and tests.
