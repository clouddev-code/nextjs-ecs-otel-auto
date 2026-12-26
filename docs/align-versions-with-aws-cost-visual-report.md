# バージョン整合: aws-cost-visual-report に合わせる

- ブランチ: `chore/align-versions-with-aws-cost-visual-report`（`main` = `0031281` から作成）
- 参照元: https://github.com/clouddev-code/aws-cost-visual-report （`frontend/` と `cdk/` の package.json / package-lock.json の解決済みバージョン）

## 変更内容

### app/

| パッケージ | 変更前 | 変更後 | 参照元 |
|---|---|---|---|
| next | 16.3.4 | **16.5.3** | 16.5.3 |
| react / react-dom | 19.2.0 | **19.3.1** | 19.3.1 |
| @types/react | 19.2.2 | **19.3.4** | 19.3.4（lock） |
| @types/react-dom | 19.2.1 | **19.3.0** | 19.3.0（lock） |
| typescript | 5.5.4 | **5.9.3** | 5.9.3（lock, `^5`） |
| @types/node | 20.14.0 | **22.20.8** | 24.19.5 ※ |

追加で `npm audit fix` を実行し、transitive 依存の `source-map-js` を 1.2.1 から 1.3.0 に上げた（GHSA-68fv-2mgg-jv7q, high）。lockfile だけの変更で、audit の結果は 0 件。

### infra/

| パッケージ | 変更前 | 変更後 | 参照元 |
|---|---|---|---|
| aws-cdk (CLI) | 2.160.0 | **2.1149.0** | 2.1149.0 |
| aws-cdk-lib | 2.160.0 | **2.278.0** | 2.278.0 |
| constructs | ^10.3.0 | **^10.5.0**（10.8.1 に解決） | ^10.5.0 |
| typescript | 5.5.4 | **5.9.3** | ~7.0.2 ※ |
| @types/node | 20.14.0 | **22.20.8** | ^26.2.0 ※ |

### 意図的に揃えなかったもの（※）

- **@types/node**: 参照元は Node 24 ランタイム（Lambda `nodejs24.x`）向けの 24 系。こちらの実行環境は `node:22.x-slim` なので 22 系の最新に合わせた。Node 24 へ移行するときに一緒に上げる。
- **infra の TypeScript 7**: 参照元は `tsx` で実行しているが、こちらは `ts-node`（`cdk.json` の `app`）を使っている。TS 7 のネイティブコンパイラと ts-node の組み合わせは前提にできないため、5 系最新の 5.9.3 に留めた。
- **infra の minimatch（low ×2）**: `aws-cdk-lib` に bundled された依存で、修正には `npm audit fix --force`（aws-cdk-lib のバージョン変更）が必要なため、今回は対応しない。

## 検証結果

- `app`: `npm run build` 成功（`/`, `/about`, `/api/hello`）
- `infra`: `tsc --noEmit` 成功、`cdk synth` 成功
- **テンプレート差分（aws-cdk-lib 2.160.0 → 2.278.0、スタックコードは同一）**
  - リソース論理 ID の追加・削除: なし
  - 差分: VPC エンドポイント 5 つ（EcrApi / EcrDkr / S3 / Ssm / XRay）に `Name` タグが追加される
  - タグのみの変更なので in-place 更新になり、置換は起きない
- synth の警告（今回の変更が原因ではない）: `containerInsights` が deprecated（`containerInsightsV2` を推奨）、`minHealthyPercent` が未設定

## 補足

- 作業ツリーには `chore/node-22.23.5` の未コミット変更（`README.md`, `app/Dockerfile`, `infra/lib/otel-ecs-stack.ts`, `docs/*.md`）がそのまま残っている。このブランチでは触らず、ステージもしていない。
- 上記の synth / テンプレート差分は、未コミットの `otel-ecs-stack.ts` を含めた状態で比較した。
- デプロイ前には、ご自身の環境で `cdk diff` を実行して確認すること。
