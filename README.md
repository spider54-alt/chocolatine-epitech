# Infinite Calc

A calculator evaluating expressions on integers of any size, written twice. It handles any number of operations (`+`, `-`, `*`, `/`, `%`, `^`), the usual priorities, parentheses and unary minus.

| Folder | Version | Stack |
| --- | --- | --- |
| [`cli/`](cli) | Command line | C, Makefile, Clang, Criterion, gcovr, clang-tidy |
| [`gui/`](gui) | Web page | TypeScript, React, Vite, Vitest, ESLint |

Both versions share the same use case and the same algorithms (numbers are decimal strings, no native big integers).

> [!WARNING]
> This code base is **not in a good state**. Your workflow is expected to catch it.

## CLI version (`cli/`)

Requirements: `clang`, `make`, `libcriterion-dev`, `gcovr`, `llvm` (for `llvm-cov`), `libclang-rt-dev`, `clang-tidy`.

| Command | Purpose |
| --- | --- |
| `make` | Build the `infinite_calc` executable |
| `make tests_run` | Build and run the unit tests |
| `make coverage` | Print the coverage report of the last `make tests_run` |
| `make lint` | Check the code quality with `clang-tidy` |
| `make clean` / `make fclean` / `make re` | Usual cleaning rules |

Usage:

```sh
./infinite_calc "(2 + 3) * 4 - 10 / 3"
./infinite_calc 123456789123456789 x 987654321987654321 + 1
```

The arguments are joined with spaces, so the expression can be quoted as a whole or not. Quote it when it contains `*` or parentheses, as the shell interprets them; `x` can be used instead of `*`.
`/` is the integer division, truncated toward zero, and `%` its remainder (same sign as the dividend). `^` is the power: it has the highest priority and is right associative (`2 ^ 3 ^ 2` is `2 ^ 9`, `-2 ^ 2` is `-4`); negative exponents are rejected.
The program exits with `84` on error (invalid expression, division by zero, negative exponent).

## GUI version (`gui/`)

Requirements: Node.js 24 (LTS).

| Command | Purpose |
| --- | --- |
| `npm ci` | Install the dependencies from `package-lock.json` |
| `npm run build` | Type-check and build the site into `dist/` |
| `npm test` | Run the unit tests |
| `npm run coverage` | Run the unit tests and print the coverage report |
| `npm run lint` | Check the code quality with ESLint |
| `npm run dev` | Start a local server to use the calculator |

---

# CI pipeline (Chocolatine)

A GitHub Actions workflow checks the code on every push and mirrors it to the production repository only if everything is valid.

The workflow is in [`.github/workflows/chocolatine.yml`](.github/workflows/chocolatine.yml).

## Overview

```
push ──┬─> check_cli  (build, tests, lint of the C version)   ──┐
       └─> check_gui  (build, tests, lint of the web version) ──┴─> mirror (only if both are green)
```

| Job | What it does |
| --- | --- |
| `check_cli` | Installs the dependencies with `apt`, then runs `make`, `make tests_run` and `make lint` in `cli/` |
| `check_gui` | In a `node:24` container, runs `npm ci`, `npm run build`, `npm test` and `npm run lint` in `gui/` |
| `mirror` | Pushes the whole repository (full history) to the mirror repository |

### Triggers

The workflow runs on every `push` and on every `pull_request`. The `mirror` job only runs on a `push`, never on a pull request.

### Failure behaviour

- A failing check makes the whole run red and **the mirror is never touched** (`needs: [check_cli, check_gui]`).
- The tests and the lint still run when the build fails (`if: ${{ !cancelled() }}`), so a single run shows every problem instead of one at a time. The job stays red anyway.
- In `check_gui`, the tests and the lint are skipped when `npm ci` fails, because their errors would be meaningless without the dependencies.

## Setup

The workflow needs one secret and one variable, in **Settings → Secrets and variables → Actions** of the repository that runs the CI.

| Type | Name | Content |
| --- | --- | --- |
| Secret | `GIT_SSH_PRIVATE_KEY` | Private SSH key allowed to push to the mirror repository |
| Variable | `MIRROR_URL` | SSH URL of the mirror, `git@github.com:<owner>/<repository>.git` |

1. Generate a key dedicated to this project:
   ```sh
   ssh-keygen -t ed25519 -C "chocolatine-mirror" -f ~/.ssh/chocolatine_mirror -N ""
   ```
2. Give the **public** key (`.pub`) write access to the mirror repository:
   - with a deploy key (*Settings → Deploy keys*, "Allow write access") when you administrate the mirror;
   - otherwise add it to your GitHub account (*Settings → SSH and GPG keys*) and, if the organization enforces SAML SSO, click **Configure SSO → Authorize** next to the key.
3. Check that the key works before using it in the CI:
   ```sh
   GIT_SSH_COMMAND="ssh -i ~/.ssh/chocolatine_mirror -o IdentitiesOnly=yes" git ls-remote <MIRROR_URL>
   ```
4. Store the **private** key in the `GIT_SSH_PRIVATE_KEY` secret and the URL in the `MIRROR_URL` variable.

> [!WARNING]
> The private key must never be committed. It only lives in the GitHub secret and in `~/.ssh/` on your machine.

## Design choices

| Choice | Why |
| --- | --- |
| Only `actions/checkout`, `actions/cache` and `yesolutions/mirror-action` | These are the only external actions allowed by the subject. A Docker image is not an action, so `container: node:24` replaces `actions/setup-node` |
| Two independent jobs, running in parallel | C and TypeScript failures are independent, and the pipeline is faster |
| `mirror` depends on both checks (`needs`) | Broken code can never reach the mirror |
| `if: github.event_name == 'push' && vars.MIRROR_URL != ''` on `mirror` | No mirroring on pull requests. The mirror repository has no `MIRROR_URL` variable, so the workflow file copied there does not try to mirror itself |
| `actions/checkout` with `fetch-depth: 0` in `mirror` | The mirror needs the full history, not a shallow clone |
| `actions/cache` on `~/.npm`, keyed on `package-lock.json` | The npm downloads are reused until the dependencies change |
| `permissions: contents: read` | Least privilege for the `GITHUB_TOKEN` |
| `concurrency` with `cancel-in-progress` | A new push cancels the run of an outdated commit |
| `timeout-minutes` on every job | A stuck job cannot burn minutes for hours |
| `runs-on: ubuntu-24.04` instead of `ubuntu-latest` | Reproducible environment, no surprise when `latest` moves |
| `yesolutions/mirror-action` pinned to a version | A moving branch could change the behaviour (or be compromised) without notice |
| Key in a secret, URL in a variable | The key is sensitive, the URL is not. A dedicated key limits the damage if it leaks |

### Known limitations

- `GIT_SSH_NO_VERIFY_HOST: "true"` disables the verification of the GitHub host key. It is convenient but less safe than providing a `known_hosts` entry.
- The C dependencies are installed with `apt` on every run (no cache), which costs about 15 seconds.
- A key associated with a user account gives access to every repository of that account. After the evaluation, remove it from the account.

## Reproduce the checks locally

```sh
# C version
cd cli && make && make tests_run && make lint

# Web version
cd gui && npm ci && npm run build && npm test && npm run lint
```

## Demo scenarios

| Scenario | Expected result |
| --- | --- |
| The CLI does not build | `check_cli` red, `check_gui` green, `mirror` skipped |
| A web test fails | `check_gui` red, `check_cli` green, `mirror` skipped |
| A lint error | The matching check is red, `mirror` skipped |
| Everything is fine | Both checks green, `mirror` runs and the mirror repository is updated |
