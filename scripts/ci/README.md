# 開発時の検証

Python 3.14 以上と uv が必要です。

リポジトリの root で実行します。

```bash
./scripts/ci/verify.sh full
```

依存は `uv sync --locked --all-groups` で同期します。

型検査には ty を使います。対象と Python の版は `pyproject.toml` の `[tool.ty.environment]` と `[tool.ty.src]` で決まります。
開発中に型検査だけを実行する場合は次を使います。最終確認には上の検証入口を使います。

```bash
uv run --locked ty check
```

Pyright のために求めていた Node.js の要件（[Issue #13](https://github.com/usaturn/wabun-rst-ulint/issues/13)）は、
ty への移行（[Issue #17](https://github.com/usaturn/wabun-rst-ulint/issues/17)）で不要になりました。
