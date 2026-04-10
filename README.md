# Repolex Knowledge Graph of jshttp/range-parser

RDF knowledge graph data for [jshttp/range-parser](https://github.com/jshttp/range-parser), parsed by [repolex](https://repolex.ai).

> **Note**: This data is experimental and subject to change without notice.

## How to use this data

The easiest way to get started is to install the [lexq](https://github.com/repolex-ai/lexq) query tool using [uv](https://docs.astral.sh/uv/getting-started/installation/).

If you have uv installed, just copy/paste this into your terminal:

```bash
uv tool install git+https://github.com/repolex-ai/lexq
```

This installs lexq onto your system, in your user context. Verify the install:

```bash
lexq --help
```

**lexq is designed to be used primarily by LLMs in a terminal.** Start up your favorite LLM and ask it to use the lexq tool. It's that easy!

To load this repo's data:

```bash
lexq download jshttp/range-parser
```

This will automatically download essential data files from the last parsed commit. Consult `lexq --moreinfo` for other options, including downloading multiple commits, blobs, etc.

## Data structure

All data is stored as gzip-compressed [N-Quads](https://www.w3.org/TR/n-quads/) (`.nq.gz`), a standard RDF format that can be loaded into any triplestore or graph database.

```
.
├── aggregate
│   ├── ast
│   │   └── 0665aca31639d799dee1d35fb10970799559ec48
│   │       └── chunk-001.nq.gz
│   ├── lsp
│   │   └── 0665aca31639d799dee1d35fb10970799559ec48.nq.gz
│   └── repolex
│       └── 0665aca31639d799dee1d35fb10970799559ec48
│           └── chunk-001.nq.gz
├── blob
│   ├── 0c288480304ccba1f193d723c35eef10c81f9d11.nq.gz
│   ├── 1b2437590aa09837190b4974f4a5fc934198f56f.nq.gz
│   ├── 29c15b08432d05cdf6bdc4b9cd1dbd78348408d5.nq.gz
│   ├── 359995436311ca2c69c0d05c1b7ad389aa63e9b9.nq.gz
│   ├── 5e01eef466849ab7f41e786632cb607927bc68b1.nq.gz
│   ├── 62562b74a3b5a79e82ca417b02e0f597d85f5e2f.nq.gz
│   ├── 83b2eb6b324ea4337111a6276caabc3fa10882e5.nq.gz
│   ├── b5d3eec2b3c6ffb5eabe29754538d23f737049d5.nq.gz
│   ├── ba2a97b57acafe13673b76a624a59ebceadb2849.nq.gz
│   ├── e3578aadfd3a97c6ef9d74f46e07314d775c9c61.nq.gz
│   └── fd1944cd1138981d6350080b879ff752743ac1b4.nq.gz
├── branch
│   └── branch.nq.gz
├── commit
│   └── commit.nq.gz
├── dep
│   └── 0665aca31639d799dee1d35fb10970799559ec48.nq.gz
├── filetree
│   └── 0665aca31639d799dee1d35fb10970799559ec48.nq.gz
├── issue
│   └── issue.nq.gz
├── pr
│   └── pr.nq.gz
└── tag
    └── tag.nq.gz

15 directories, 21 files
```

| Directory | What it contains |
|-----------|-----------------|
| `blob/` | Per-file AST graphs, content-addressed by git blob SHA. Each file in the source repo gets its own graph. |
| `aggregate/ast/` | Combined AST graph per parsed commit. Merges all blob graphs for a snapshot of the entire codebase at that point. |
| `aggregate/lsp/` | Language Server Protocol enrichment: resolved symbols, definitions, references, and type information. |
| `aggregate/dataflow/` | Interprocedural data flow edges between functions and modules. |
| `aggregate/repolex/` | Combined graph (AST + LSP + dataflow) per commit. |
| `commit/` | Git commit metadata (author, date, message, parent links). |
| `branch/` | Branch metadata. |
| `tag/` | Tag metadata. |
| `filetree/` | File tree snapshots per commit (which files existed and their blob SHAs). |

## Source repository

[jshttp/range-parser](https://github.com/jshttp/range-parser)

---
*Parsed on 2026-04-10 by [repolex](https://repolex.ai)*
