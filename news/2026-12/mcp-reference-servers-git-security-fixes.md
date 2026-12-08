# MCP reference servers: Git security fixes

**Rank:** 2  
**Release date:** 2026-12-05  
**Area:** Agentic AI & Harnesses  
**Primary source:** Model Context Protocol reference-server release notes  
**Availability:** Public source and the `mcp-server-git` 2026.12.5 package on PyPI. 

## What Changed

The Git reference server hardened tool-side Git operations against repository-controlled execution paths. One fix addresses signing configuration, including `gpg.program`, that could cause Git to invoke an attacker-selected program during affected operations. Another addresses `git_add` traversing submodules, where configured filters could execute commands. These are host-side execution boundaries, not merely model-visible prompt injection. 

## Why It Matters

Operators handling untrusted repositories should upgrade the Git server and examine other tool servers that invoke Git. The advisories also provide concrete cases for security regression tests around repository configuration, signing and filters.

## Evidence

**Kind:** Primary release and maintainer security advisories  
**Independently validated:** no

The maintainers published advisories describing the affected paths and fixes alongside the public release. This briefing did not independently reproduce the vulnerabilities or verify the patches. 

## Links

- [Reference-server release](https://github.com/modelcontextprotocol/servers/releases/tag/v2.7.0) (release notes)
- [Signing-program advisory](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-3r4g-w7c3-fqrx) (security advisory)
- [Submodule-filter advisory](https://github.com/modelcontextprotocol/servers/security/advisories/GHSA-72h3-v69g-xwxj) (security advisory)
- [Git server README](https://github.com/modelcontextprotocol/servers/blob/main/src/git/README.md) (repository documentation)
- [mcp-server-git 2026.12.5](https://pypi.org/project/mcp-server-git/2026.12.5/) (package)

## Assessment

- **Technical novelty:** meaningful — the fixes target execution induced by Git configuration and filters across a tool-server trust boundary.
- **Practical significance:** high — operators exposing Git tools to untrusted repositories should evaluate the upgrade and add regression tests.
- **Confidence:** medium — the release, package and maintainer advisories were checked, but patch effectiveness remains independently unverified.

## GitHub signal

**Ideas worth investigating:**

- Treat repository-controlled Git configuration as an execution boundary.
- Test signing-program and submodule-filter execution paths.
- Add regression tests for tool-server operations on untrusted repositories.
