<!-- .github/copilot-instructions.md generated/updated by AI agent -->
# Copilot instructions — workspace-specific guidance

This repository contains a very small set of support scripts used by the anyscale / Trae tooling. The goal of this file is to give an AI coding agent the minimal, concrete knowledge needed to make useful edits and additions quickly.

Keep these points in mind when making changes:

- Big picture
  - This workspace is primarily a collection of helper scripts under `anyscale/` and configuration under `config/`.
  - `anyscale/shared-proxy.js` is a small Node.js CLI wrapper that reads a JSON config file, sets `process.env.ANYSCALE_CLI_TOKEN`, then spawns the Trae binary to hand off a WebSocket proxy (`sshproxy.js`). Changes here often affect local developer workflows only.

- Key files to inspect when making changes
  - `anyscale/shared-proxy.js` — primary example of how config files are read and the Trae executable is spawned. See usage: `node shared-proxy.js <config-file> <websocket-url>`.
  - `config/` — place to check for JSON config files referenced by scripts. Follow existing JSON structure (an object with `cliToken`, `apiHost`, and `sessionId`).

- Run / debug notes
  - Typical runtime invocation (from this repository folder):

    node anyscale/shared-proxy.js <path-to-config.json> <websocket-url>

  - The script expects the config file to be valid JSON and will set `process.env.ANYSCALE_CLI_TOKEN` from the `cliToken` field. If you change env variable names or JSON keys, update all scripts that read the config.
  - The script shell-executes a Windows Trae executable at the hard-coded path in the file. If you update this script to support configurable Trae locations, document the new environment variable or config key and keep backward compatibility.

- Project-specific conventions
  - Small, single-file CLIs are used instead of large frameworks. Prefer minimal, dependency-free edits.
  - The codebase runs on Windows paths (escaped backslashes) and expects Trae/AnyScale tooling installed on the developer machine. Avoid introducing posix-only path assumptions.
  - Keep changes focused and small. Many scripts are invoked by other developer tooling; maintain a stable CLI interface (arguments and exit codes).

- Integration points and external dependencies
  - The script spawns Trae: `C:\Users\Unicon\AppData\Local\Programs\Trae\Trae.exe` and passes through `sshproxy.js` inside an AnyScale extension path. Edits that change arguments passed to Trae must be verified on a Windows machine with Trae installed.
  - Config format: JSON file with at least `cliToken`, `apiHost`, and `sessionId`. Ensure any consumer of the config continues to read the same keys.

- Patterns and examples
  - Reading config and failing fast:

    const s = JSON.parse(fs.readFileSync(configFile, 'utf8'));
    process.env.ANYSCALE_CLI_TOKEN = s.cliToken;

  - Spawning a child process and forwarding stdio:

    const e = spawn("C:\\path\\to\\Trae.exe", ["<script>", websocketUrl, s.apiHost, s.sessionId], { stdio: 'inherit' });

  - Handling signals to forward termination:

    process.on('SIGINT', () => e.kill('SIGINT'));

- Editing guidance for AI agents
  - If you change the config schema, update all callers and the README or add a migration helper script in `config/`.
  - Do not hard-code user-specific absolute paths. If you must default to a path, make it configurable via an environment variable (e.g., `TRAE_PATH`) and fall back to the existing value.
  - Preserve the CLI usage and exit codes. Tests or tools may rely on `process.exit(1)` for failures.
  - Prefer clear, minimal unit tests for any new parsing logic. If adding code that invokes external binaries, abstract the invocation behind a small wrapper so it can be mocked in tests.

- What not to change without verification
  - The exact argument order and values passed to Trae and `sshproxy.js` — changing these may break the developer workflow unless you can test on a Windows host with Trae installed.

- Where to add more documentation
  - If you add new config keys, add an example JSON under `config/example-*.json` and update this file with a one-line explanation.

If anything in these instructions is unclear or you want more examples (tests, additional files to reference), tell me which area and I'll expand the doc.

---
Generated on: 2025-10-14
