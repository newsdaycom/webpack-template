# Repository instructions

## Tool selection: never use Rovo

Never use Rovo for search, discovery, or any other operation. This includes
Rovo-backed tools and indirect calls through other tools. Use local repository
evidence and native service commands or APIs instead.

This rule applies throughout the repository and must be retained in projects
created from templates. Child instructions cannot relax it.

## Canonical service image builds

- Build and publish service images using the `build-image` script packaged with
  that service at the selected source revision. This applies to agents, local
  release work, CI and deployment/build tools, including nested services.
- Invoke that script; do not substitute ad hoc `docker build`, `docker buildx`,
  Compose image builds, or replacement helper scripts for service image builds
  or publication. Preserve its platform, tagging, build-context, metadata and
  publication contracts. Select source revision and target environment explicitly.
- If the script is missing or insufficient, correct the canonical builder and
  applicable service/template first, then use the packaged script. Shared builder
  improvements belong in the canonical template and must be propagated
  consistently; do not fork shared logic in an individual service.
- Exceptions require explicit user authorization and a documented reason and
  scope. Existing alternate commands are migration evidence, not an exception.
  This rule does not itself authorize a build, registry push or runtime deployment.
- Retain this rule in service scaffolds, instruction templates and generated
  projects. Governance-only edits need focused governance validation rather than
  service image builds or publication; disposable test/governance tooling is not
  a substitute service release artifact.
