<h1 align="center">
    <img width="99" alt="Rust logo" src="https://raw.githubusercontent.com/jamesgober/rust-collection/72baabd71f00e14aa9184efcb16fa3deddda3a0a/assets/rust-logo.svg">
    <br>
    <b>agent-prompt</b>
    <br>
    <sub><sup>PROMPT ASSEMBLY FOR AI AGENTS</sup></sub>
</h1>

<div align="center">
    <a href="https://crates.io/crates/agent-prompt"><img alt="Crates.io" src="https://img.shields.io/crates/v/agent-prompt"></a>
    <a href="https://crates.io/crates/agent-prompt"><img alt="Downloads" src="https://img.shields.io/crates/d/agent-prompt?color=%230099ff"></a>
    <a href="https://docs.rs/agent-prompt"><img alt="docs.rs" src="https://img.shields.io/docsrs/agent-prompt"></a>
    <a href="https://github.com/jamesgober/agent-prompt/actions"><img alt="CI" src="https://github.com/jamesgober/agent-prompt/actions/workflows/ci.yml/badge.svg"></a>
    <a href="https://github.com/rust-lang/rfcs/blob/master/text/2495-min-rust-version.md"><img alt="MSRV" src="https://img.shields.io/badge/MSRV-1.85%2B-blue"></a>
</div>

<br>

<div align="left">
    <p>
        <strong>agent-prompt</strong> turns the messy, error-prone job of building an LLM prompt into a typed, testable pipeline. You define templates with named slots, fill them with typed values, and assemble the final context with full awareness of the target model's token budget &mdash; system instructions, conversation history, few-shot examples, and the user query, trimmed to fit by an explicit policy rather than by luck.
    </p>
    <p>
        It is Phase-1 foundation for the <code>agent-*</code> suite: zero dependencies on the rest of the stack, so it can be built, shipped, and depended on immediately. The provider layer and engine build on top; this crate just produces the bytes they send.
    </p>
    <br>
    <hr>
    <p>
        <strong>MSRV is 1.85+</strong> (Rust 2024 edition). Typed templates. Per-model token counting. Window-aware assembly.
    </p>
    <blockquote>
        <strong>Status: pre-1.0, in active development.</strong> The public API is being designed across the 0.x series and frozen at <code>1.0.0</code>. See <a href="./CHANGELOG.md"><code>CHANGELOG.md</code></a>.
    </blockquote>
</div>

<hr>
<br>

<h2>What it does</h2>

- **Templating** &mdash; named-slot prompt templates with typed variable substitution
- **Per-model token counting** &mdash; count tokens against a specific model's tokenizer, not a rough heuristic
- **Context-window-aware assembly** &mdash; fit system + history + few-shot + query inside a model's window, trimming by policy
- **Few-shot injection** &mdash; select and inject example pairs under a token budget
- **No runtime lock-in** &mdash; pure assembly; you decide which provider sends the result


<br>

## Installation

```toml
[dependencies]
agent-prompt = "0.1"
```

<br>

## Status

This is the <code>v0.1.0</code> scaffold: structure, tooling, and quality gates are in place; the implementation lands across the 0.x series per the <a href="./dev/ROADMAP.md"><code>ROADMAP</code></a> and <a href="./docs/API.md"><code>docs/API.md</code></a>.

<hr>
<br>

## Where It Fits

`agent-prompt` is Phase-1 foundation for the agent stack. It feeds:

- `agent-tools` &mdash; tool/function definitions injected into the prompt
- `agent-provider` &mdash; consumes assembled prompts and sends them
- `agent-engine` &mdash; drives the reason/act loop that calls this each turn

It stays standalone: usable in any Rust project that builds LLM prompts, agent or not.

<br>

## Contributing

See <a href="./dev/DIRECTIVES.md"><code>dev/DIRECTIVES.md</code></a> for engineering standards and the definition of done. Before a PR: `cargo fmt --all`, `cargo clippy --all-targets --all-features -- -D warnings`, and `cargo test --all-features` must be clean.

<br>

<div id="license">
    <h2>License</h2>
    <p>Licensed under either of</p>
    <ul>
        <li><b>Apache License, Version 2.0</b> &mdash; <a href="./LICENSE-APACHE">LICENSE-APACHE</a></li>
        <li><b>MIT License</b> &mdash; <a href="./LICENSE-MIT">LICENSE-MIT</a></li>
    </ul>
    <p>at your option.</p>
</div>

<div align="center">
  <h2></h2>
  <sup>COPYRIGHT <small>&copy;</small> 2026 <strong>JAMES GOBER.</strong></sup>
</div>
