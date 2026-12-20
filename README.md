# Awesome Rust AI Coding [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/header/surface.svg?title=awesome-rust-ai-coding&subtitle=Curated+tools%2C+skills%2C+and+guides+for+AI+coding+assistants+with+Rust&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxMDAgMTAwIiB3aWR0aD0iMTAyNCIgaGVpZ2h0PSIxMDI0IiByb2xlPSJpbWciIGFyaWEtbGFiZWw9InJld3JpdGUucnMiPgogIDx0aXRsZT5yZXdyaXRlLnJzIOKAlCBhdmF0YXIsIHRyYW5zcGFyZW50PC90aXRsZT4KICA8ZyB0cmFuc2Zvcm09InRyYW5zbGF0ZSgyMCAyMCkgc2NhbGUoMC42KSI%2BCiAgPHBvbHlnb24gcG9pbnRzPSIxMCwxMCA3OCwxMCAxMCw3OCIgZmlsbD0iIzVjNTM0ZCI%2BPC9wb2x5Z29uPgogIDxwb2x5Z29uIHBvaW50cz0iMTgsOTAgOTAsMTggOTAsOTAiIGZpbGw9IiNiYzQ3MTAiPjwvcG9seWdvbj4KICA8L2c%2BCjwvc3ZnPg%3D%3D&align=center&logoColor=f2723f&bg=0c1015&titleColor=f2723f&subtitleColor=b0b5bd&font=jetbrains-mono&mode=dark" />
  <img alt="rewrite-rs/awesome-rust-ai-coding: curated tools, skills, and guides for AI coding assistants with Rust" src="https://shieldcn.dev/header/surface.svg?title=rewrite-rs%2Fawesome-rust-ai-coding&subtitle=Curated+tools%2C+skills%2C+and+guides+for+AI+coding+assistants+with+Rust&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAxMDAgMTAwIiB3aWR0aD0iMTAyNCIgaGVpZ2h0PSIxMDI0IiByb2xlPSJpbWciIGFyaWEtbGFiZWw9InJld3JpdGUucnMiPgogIDx0aXRsZT5yZXdyaXRlLnJzIOKAlCBhdmF0YXIsIHRyYW5zcGFyZW50PC90aXRsZT4KICA8ZyB0cmFuc2Zvcm09InRyYW5zbGF0ZSgyMCAyMCkgc2NhbGUoMC42KSI%2BCiAgPHBvbHlnb24gcG9pbnRzPSIxMCwxMCA3OCwxMCAxMCw3OCIgZmlsbD0iIzVjNTM0ZCI%2BPC9wb2x5Z29uPgogIDxwb2x5Z29uIHBvaW50cz0iMTgsOTAgOTAsMTggOTAsOTAiIGZpbGw9IiNiYzQ3MTAiPjwvcG9seWdvbj4KICA8L2c%2BCjwvc3ZnPg%3D%3D&align=center&logoColor=5c534d&bg=fcfdff&titleColor=bc4710&subtitleColor=61666e&font=jetbrains-mono&mode=light" />
</picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/group/github/license/rewrite-rs/awesome-rust-ai-coding+github/last-commit/rewrite-rs/awesome-rust-ai-coding+github/stars/rewrite-rs/awesome-rust-ai-coding.svg?variant=secondary&mode=dark" />
    <img alt="License, last commit, stars" src="https://shieldcn.dev/group/github/license/rewrite-rs/awesome-rust-ai-coding+github/last-commit/rewrite-rs/awesome-rust-ai-coding+github/stars/rewrite-rs/awesome-rust-ai-coding.svg?variant=secondary&mode=light" />
  </picture>
</p>

> A curated list of tools, skills, and guides for using AI coding assistants effectively with Rust.

The ownership model, trait system, and strict compiler in Rust make it a hard language for LLMs to write well. Code that compiles is not the same as code that is idiomatic, safe, and clippy-clean. This list collects resources that specifically improve AI-assisted Rust development, not general-purpose coding-assistant lists with Rust as an afterthought.

## Contents

- [Agent Skills & Rulesets](#agent-skills--rulesets)
- [MCP Servers & Tooling](#mcp-servers--tooling)
- [Agent Plugins](#agent-plugins)

## Agent Skills & Rulesets

Skill packs and rule files that steer coding agents toward idiomatic, correct Rust.

- [rewrite-rs/skills](https://github.com/rewrite-rs/skills) - Comprehensive agent skills for writing idiomatic Rust and porting code from other languages (Python, TypeScript, Go, Java, C++, C) into Rust. Works with Claude Code and other skill-compatible agents.

## MCP Servers & Tooling

Model Context Protocol servers that expose Rust tooling to coding agents.

- [isaacphi/mcp-language-server](https://github.com/isaacphi/mcp-language-server) - General-purpose MCP language server (get definition, references, rename, diagnostics) with rust-analyzer support.
- [jbr/cargo-mcp](https://github.com/jbr/cargo-mcp) - MCP server for safe access to Cargo operations, including clippy, check, and test.
- [joshrotenberg/cratesio-mcp](https://github.com/joshrotenberg/cratesio-mcp) - MCP server for querying crates.io: crate search, dependency analysis, download stats, and security audits.
- [snowmead/rust-docs-mcp](https://github.com/snowmead/rust-docs-mcp) - MCP server for agents to explore Rust crate documentation, analyze source code, and inspect dependency structure.
- [terhechte/cursor-rust-tools](https://github.com/terhechte/cursor-rust-tools) - MCP server giving LLMs access to Rust Analyzer, crate docs, and cargo commands.
- [zeenix/rust-analyzer-mcp](https://github.com/zeenix/rust-analyzer-mcp) - MCP server providing rust-analyzer integration: hover info, definitions, references.
- [Vestige](https://github.com/samvallad33/vestige) - Native Rust MCP server and deterministic nervous system for AI coding agents enforcing hard sub-millisecond code rules, signed Strata causal logs, and offline Ed25519 DSSE PR proofs.

## Agent Plugins

Installable plugin packages that bundle Rust tooling and skills into a coding agent.

- [Piebald-AI/claude-code-lsps](https://github.com/Piebald-AI/claude-code-lsps) - Claude Code plugin marketplace with LSP servers, including rust-analyzer.
- [laurigates/claude-plugins](https://github.com/laurigates/claude-plugins) - Includes a `rust-plugin` covering cargo, clippy, nextest, scaffolding, and memory safety.

## Contributing

Contributions welcome! Read the [contribution guidelines](CONTRIBUTING.md) first.

Licensed under [BSD 3-Clause](LICENSE).
