# Contributing to k8s-rightsizer

First off, thank you for considering contributing! It's people like you that make `k8s-rightsizer` a great tool.

## How to contribute
1. **Fork** the repository.
2. **Clone** your fork (`git clone ...`).
3. **Create a branch** for your feature or bugfix (`git checkout -b feature/amazing-feature`).
4. **Make your changes**. Ensure your code follows Go best practices.
5. **Run tests**: `make test`.
6. **Commit** your changes using [Conventional Commits](https://www.conventionalcommits.org/).
7. **Push** to your fork and **open a Pull Request**.

## Local Development
- You will need **Go 1.25+**.
- We recommend using **minikube** to test the Job execution locally.
- Use `make build-bin` to compile the binary.

## Dependabot branch updates
The Dependabot workflow merges the PR's base branch into the Dependabot branch,
runs `make test`, and pushes the merge only if the tests pass. It does not merge
the PR itself. Conflicts or changes to either branch during the run require a
new run.

Configure the Actions secret `DEPENDABOT_MERGE_TOKEN` with a fine-grained token
for this repository with **Contents** and **Workflows** read and write access.
Workflows access is needed for Dependabot PRs that update GitHub Actions. The
token's account must be allowed to push to Dependabot branches. The token is
used only in a separate job that does not execute the PR's code.

## Security
If you find a security vulnerability, please do NOT open an issue. Email security@k8srightsizer.com instead.
