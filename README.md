# tree-sitter-hocon

[![CI](https://github.com/grammar-grove/tree-sitter-hocon/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-hocon/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for HOCON, maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Forked from [antosha417/tree-sitter-hocon](https://github.com/antosha417/tree-sitter-hocon) and detached from its fork
network. Upstream changes are merged in by hand; the [polyrepo](https://github.com/grammar-grove/polyrepo) records the
last synced commit.

`grammar.js` extends the JSON grammar; `grammar/json.js` is vendored from
[tree-sitter-json](https://github.com/grammar-grove/tree-sitter-json) at the revision listed in `bases.toml`.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

[MIT](LICENSE), with the upstream authors' and tree-sitter-json copyrights retained.
