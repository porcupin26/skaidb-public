# skaidb — issues and feature requests

[![skaidb](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fskaidb.org%2Fversion.json&query=%24.server&label=skaidb&prefix=v&color=blue)](https://skaidb.org/docs/install.html)
[![Website](https://img.shields.io/badge/web-skaidb.org-informational)](https://skaidb.org)
[![Docs](https://img.shields.io/badge/docs-skaidb.org%2Fdocs-informational)](https://skaidb.org/docs/)

This is the public tracker for **[skaidb](https://skaidb.org)**, a
schema-less, SQL-speaking, leaderless distributed database. It holds no
code. Use it to:

- **report a bug** in the server, a driver, the BI node, the MQTT broker, the
  web UI or the docs;
- **ask for a feature**;
- **ask a question** the docs do not answer.

→ **[Open an issue](https://github.com/porcupin26/skaidb-public/issues/new/choose)**

A bug in one specific driver can also go to that driver's own repository
(below). If you are not sure where it belongs, file it here.

**Security issues:** please do not open a public issue. Use
[a private vulnerability report](https://github.com/porcupin26/skaidb-public/security/advisories/new)
instead (see [SECURITY.md](SECURITY.md)).

## Server

| | |
|---|---|
| Latest release | [![skaidb](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fskaidb.org%2Fversion.json&query=%24.server&label=skaidb&prefix=v&color=blue)](https://skaidb.org/docs/install.html) |
| Install (apt / rpm / tarball / Docker) | [skaidb.org/docs/install.html](https://skaidb.org/docs/install.html) · [Docker](https://skaidb.org/docs/docker.html) · packages at [repo.dsys.org](https://repo.dsys.org) |
| Documentation | [skaidb.org/docs](https://skaidb.org/docs/) · [SQL reference](https://skaidb.org/docs/query_syntax.html) · [How do I…?](https://skaidb.org/docs/howdoi.html) · [Glossary](https://skaidb.org/docs/glossary.html) |
| Clustering | [clustering](https://skaidb.org/docs/clustering.html) · [resharding](https://skaidb.org/docs/resharding.html) · [global indexes](https://skaidb.org/docs/global_indexes.html) |
| Features | [full-text search](https://skaidb.org/docs/search.html) · [vectors](https://skaidb.org/docs/vector.html) · [time series](https://skaidb.org/docs/timeseries.html) · [geo](https://skaidb.org/docs/geo.html) · [streams](https://skaidb.org/docs/streams.html) · [procedures, jobs, triggers](https://skaidb.org/docs/procedures.html) · [MQTT broker](https://skaidb.org/docs/mqtt.html) · [BI node](https://skaidb.org/docs/bi.html) · [advisor](https://skaidb.org/docs/advisor.html) · [MCP](https://skaidb.org/docs/mcp.html) |
| Operations | [web UI](https://skaidb.org/docs/ui.html) · [metrics](https://skaidb.org/docs/metrics.html) · [Grafana](https://skaidb.org/docs/grafana.html) · [Kerberos](https://skaidb.org/docs/kerberos.html) · [benchmarks](https://skaidb.org/docs/benchmarks.html) |
| Wire protocol | [PROTOCOL](https://skaidb.org/docs/PROTOCOL.html) · [driver conformance suite](https://skaidb.org/conformance/README.md) ([vectors](https://skaidb.org/conformance/vectors.json)) |

## Drivers

Every official driver lives in its own repository, is released from its own
CI, and runs the same [wire-protocol conformance suite](https://skaidb.org/conformance/README.md)
against the server's reference bytes. The badges below are live: the build
of each repository's `main`, its latest release, and the package registry.

| Driver | Docs | Repository | Build | Release | Package |
|---|---|---|---|---|---|
| Python | [python](https://skaidb.org/drivers/python.html) | [skaidb-python](https://github.com/porcupin26/skaidb-python) | [![CI](https://github.com/porcupin26/skaidb-python/actions/workflows/ci.yml/badge.svg)](https://github.com/porcupin26/skaidb-python/actions/workflows/ci.yml) | [![release](https://img.shields.io/github/v/release/porcupin26/skaidb-python?label=)](https://github.com/porcupin26/skaidb-python/releases) | [![PyPI](https://img.shields.io/pypi/v/skaidb)](https://pypi.org/project/skaidb/) |
| Node.js / TypeScript | [nodejs](https://skaidb.org/drivers/nodejs.html) | [skaidb-node](https://github.com/porcupin26/skaidb-node) | [![CI](https://github.com/porcupin26/skaidb-node/actions/workflows/ci.yml/badge.svg)](https://github.com/porcupin26/skaidb-node/actions/workflows/ci.yml) | [![release](https://img.shields.io/github/v/release/porcupin26/skaidb-node?label=)](https://github.com/porcupin26/skaidb-node/releases) | [![npm](https://img.shields.io/npm/v/@skaidb/client)](https://www.npmjs.com/package/@skaidb/client) |
| Go | [go](https://skaidb.org/drivers/go.html) | [skaidb-go](https://github.com/porcupin26/skaidb-go) | [![CI](https://github.com/porcupin26/skaidb-go/actions/workflows/ci.yml/badge.svg)](https://github.com/porcupin26/skaidb-go/actions/workflows/ci.yml) | [![release](https://img.shields.io/github/v/release/porcupin26/skaidb-go?label=)](https://github.com/porcupin26/skaidb-go/releases) | [![Go Reference](https://pkg.go.dev/badge/github.com/porcupin26/skaidb-go.svg)](https://pkg.go.dev/github.com/porcupin26/skaidb-go) |
| Java (JDBC) | [java](https://skaidb.org/drivers/java.html) | [skaidb-java](https://github.com/porcupin26/skaidb-java) | [![CI](https://github.com/porcupin26/skaidb-java/actions/workflows/ci.yml/badge.svg)](https://github.com/porcupin26/skaidb-java/actions/workflows/ci.yml) | [![release](https://img.shields.io/github/v/release/porcupin26/skaidb-java?label=)](https://github.com/porcupin26/skaidb-java/releases) | [![JitPack](https://jitpack.io/v/porcupin26/skaidb-java.svg)](https://jitpack.io/#porcupin26/skaidb-java) |
| .NET (ADO.NET) | [dotnet](https://skaidb.org/drivers/dotnet.html) | [skaidb-dotnet](https://github.com/porcupin26/skaidb-dotnet) | [![CI](https://github.com/porcupin26/skaidb-dotnet/actions/workflows/ci.yml/badge.svg)](https://github.com/porcupin26/skaidb-dotnet/actions/workflows/ci.yml) | [![release](https://img.shields.io/github/v/release/porcupin26/skaidb-dotnet?label=)](https://github.com/porcupin26/skaidb-dotnet/releases) | `.nupkg` on the [release page](https://github.com/porcupin26/skaidb-dotnet/releases/latest) |
| Rust | [rust](https://skaidb.org/drivers/rust.html) | [skaidb-rust](https://github.com/porcupin26/skaidb-rust) | [![CI](https://github.com/porcupin26/skaidb-rust/actions/workflows/ci.yml/badge.svg)](https://github.com/porcupin26/skaidb-rust/actions/workflows/ci.yml) | [![release](https://img.shields.io/github/v/tag/porcupin26/skaidb-rust?label=)](https://github.com/porcupin26/skaidb-rust/tags) | [![crates.io](https://img.shields.io/crates/v/skaidb)](https://crates.io/crates/skaidb) |
| Ruby | [ruby](https://skaidb.org/drivers/ruby.html) | [skaidb-ruby](https://github.com/porcupin26/skaidb-ruby) | [![CI](https://github.com/porcupin26/skaidb-ruby/actions/workflows/ci.yml/badge.svg)](https://github.com/porcupin26/skaidb-ruby/actions/workflows/ci.yml) | [![release](https://img.shields.io/github/v/release/porcupin26/skaidb-ruby?label=)](https://github.com/porcupin26/skaidb-ruby/releases) | [![Gem](https://img.shields.io/gem/v/skaidb)](https://rubygems.org/gems/skaidb) |
| PHP | [php](https://skaidb.org/drivers/php.html) | [skaidb-php](https://github.com/porcupin26/skaidb-php) | [![CI](https://github.com/porcupin26/skaidb-php/actions/workflows/ci.yml/badge.svg)](https://github.com/porcupin26/skaidb-php/actions/workflows/ci.yml) | [![release](https://img.shields.io/github/v/release/porcupin26/skaidb-php?label=)](https://github.com/porcupin26/skaidb-php/releases) | [![Packagist](https://img.shields.io/packagist/v/skaidb/skaidb)](https://packagist.org/packages/skaidb/skaidb) |
| C / C++ | [c](https://skaidb.org/drivers/c.html) | [skaidb-c](https://github.com/porcupin26/skaidb-c) | [![CI](https://github.com/porcupin26/skaidb-c/actions/workflows/ci.yml/badge.svg)](https://github.com/porcupin26/skaidb-c/actions/workflows/ci.yml) | [![release](https://img.shields.io/github/v/release/porcupin26/skaidb-c?label=)](https://github.com/porcupin26/skaidb-c/releases) | prebuilt archives on the [release page](https://github.com/porcupin26/skaidb-c/releases/latest) |

The versions the website currently documents are in
[skaidb.org/version.json](https://skaidb.org/version.json).

## A good bug report

The issue form asks for these; the more of them, the faster the fix.

- **Versions:** `skaidb --version` on the server, and the driver's version
  (every driver reports it; the server's `drivers` table lists what each
  client runs).
- **Deployment:** standalone or cluster (how many members, replication
  factor), witness / BI node, Docker or packages, OS and architecture.
- **Steps to reproduce:** the smallest SQL (or driver code) that shows it —
  `CREATE TABLE`, a few `INSERT`s and the failing statement is ideal.
- **What happened and what you expected**, with the exact error text.
- **Logs:** the lines around the failure from the server log, and the slow
  log for a performance problem.
- If the [advisor](https://skaidb.org/docs/advisor.html) raised a finding
  about it, `CALL advisor.export_bug_report('<id>')` writes a Markdown report
  you can paste — review it first; it describes your cluster.

Never paste passwords, tokens, certificates, keys or private data. Redact
table contents you cannot share; the shape of the data (types, sizes,
counts) is usually enough.

## License

skaidb is licensed under the [SSPL-1.0](https://skaidb.org/LICENSE.txt);
the drivers carry their own licenses in their repositories.
