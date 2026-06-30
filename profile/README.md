<p align="center"><img src="https://raw.githubusercontent.com/go-ruby-complex/brand/main/social/go-ruby-complex.png" alt="go-ruby-complex" width="640"></p>

<h1 align="center">go-ruby-complex</h1>
<p align="center"><strong>Ruby's Complex number in pure Go — exact on the numeric tower, MRI byte-exact, no cgo.</strong></p>

<p align="center">
  🌐 <a href="https://go-ruby-complex.github.io">Website</a> ·
  📚 <a href="https://go-ruby-complex.github.io/docs/">Documentation</a>
</p>

<p align="center">
  <a href="https://go-ruby-complex.github.io/docs/"><img alt="Docs" src="https://img.shields.io/badge/docs-mkdocs--material-9B1C2E?style=flat-square"></a>
  <a href="https://github.com/go-ruby-complex/complex/blob/main/LICENSE"><img alt="License: BSD-3-Clause" src="https://img.shields.io/badge/license-BSD--3--Clause-blue?style=flat-square"></a>
  <img alt="Go 1.26.4+" src="https://img.shields.io/badge/go-1.26.4%2B-00ADD8?style=flat-square&logo=go&logoColor=white">
  <img alt="Coverage 100%" src="https://img.shields.io/badge/coverage-100%25-1a7f37?style=flat-square">
</p>

---

go-ruby-complex is a pure-Go (no cgo) reimplementation of Ruby's **`Complex`** — the `a+bi` number, byte-exact with MRI's `inspect` / `to_s` and arithmetic, **without any Ruby runtime**. Unlike Go's built-in `complex128`, Ruby's `Complex` keeps its two parts on the **numeric tower**: an Integer part stays an arbitrary-precision Integer, a Rational part stays Rational, and only a Float part becomes Float. So `Complex(1,2)*Complex(1,2)` is the *exact* `(-3+4i)`, and only operations that intrinsically need a float (`abs`, `arg`, non-integer `**`) produce floats. It was **extracted from rbgo's internals into a reusable standalone library** and is bound by `rbgo` as a native module, the same pattern as go-ruby-rational and go-ruby-regexp — differential-tested against MRI, 100% coverage, CI green across 6 arches and 3 OSes.

## Repositories

| Repo | What it is |
|------|------------|
| [**complex**](https://github.com/go-ruby-complex/complex) | the library: Ruby's Complex in pure Go |
| [**docs**](https://github.com/go-ruby-complex/docs) | MkDocs Material documentation, versioned with [mike], served at [/docs/](https://go-ruby-complex.github.io/docs/) |
| [**go-ruby-complex.github.io**](https://github.com/go-ruby-complex/go-ruby-complex.github.io) | the Hugo landing page |
| [**brand**](https://github.com/go-ruby-complex/brand) | logos and brand assets |

## Principles

- **Pure Go, zero cgo.** Cross-compiles and embeds anywhere; a static binary by
  default.
- **Extracted from rbgo, reusable by anyone.** A standalone library lifted from
  rbgo's internals; `rbgo` binds it as a native module, the same pattern as the
  sibling go-ruby-* modules.
- **MRI byte-exact.** Output matches reference Ruby exactly, validated by a
  differential oracle against the `ruby` binary.
- **Standalone & reusable.** No dependency on the Ruby runtime; the dependency
  runs the other way.
- **100% test coverage** is the target, enforced as a CI gate.

## Status

**Complete — MRI byte-exact.** A wide corpus of constructors, arithmetic, conversions and string parses built here and compared byte-for-byte against the system `ruby`'s `inspect` / `to_s`; 100% coverage, gofmt + go vet clean, green across all six 64-bit Go arches and three OSes.

Differential-tested against MRI at 100% coverage, `gofmt` + `go vet` clean, CI
green across the six 64-bit Go targets (amd64, arm64, riscv64, loong64, ppc64le,
s390x). It is bound into the
[go-embedded-ruby](https://github.com/go-embedded-ruby/ruby) (`rbgo`) ecosystem
as a native module.

BSD-3-Clause.

[mike]: https://github.com/jimporter/mike
