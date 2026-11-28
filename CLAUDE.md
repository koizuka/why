# why

コマンドがどのパッケージマネージャーでインストールされたかを特定するCLIツール。

## プロジェクト構造

```
src/
├── main.rs          # CLIエントリーポイント
├── lib.rs           # ライブラリルート
├── cli.rs           # clap引数定義
├── error.rs         # エラー型定義
├── detector/        # コマンド検出ロジック
│   ├── mod.rs
│   ├── path_resolver.rs    # which crate でパス解決
│   └── symlink_analyzer.rs # シンボリックリンク追跡
├── package_managers/ # 各パッケージマネージャー検出
│   ├── mod.rs       # PackageManagerDetector trait
│   ├── node_global.rs # npm/bun/yarn/pnpm 共通の node_modules 抽出ヘルパー
│   ├── homebrew.rs  # macOS/Linux
│   ├── npm.rs       # クロスプラットフォーム
│   ├── bun.rs       # クロスプラットフォーム
│   ├── cargo.rs     # クロスプラットフォーム
│   ├── pipx.rs      # クロスプラットフォーム
│   ├── go.rs        # クロスプラットフォーム (go install)
│   ├── yarn.rs      # クロスプラットフォーム (yarn global)
│   ├── pnpm.rs      # クロスプラットフォーム (pnpm global)
│   ├── gem.rs       # クロスプラットフォーム (RubyGems)
│   ├── mise.rs      # クロスプラットフォーム
│   ├── n.rs         # macOS/Linux (Node version manager)
│   ├── nix.rs       # macOS/Linux
│   ├── apt.rs       # Linux (Debian/Ubuntu)
│   ├── snap.rs      # Linux
│   ├── chocolatey.rs # Windows
│   ├── winget.rs    # Windows
│   ├── scoop.rs     # Windows
│   └── system.rs    # OS標準コマンド
└── platform/
    └── mod.rs       # プラットフォーム判定
```

## 開発コマンド

```bash
cargo build           # ビルド
cargo test            # テスト実行
cargo clippy          # Lint
cargo fmt             # フォーマット
cargo run -- <command> # 実行 (例: cargo run -- git)
```

## CI/CD

- GitHub Actions で Ubuntu/macOS/Windows をテスト
- タグプッシュ (`v*`) で自動リリース

## 対応パッケージマネージャー

- Homebrew (macOS, Linux)
- n (Node version manager, macOS/Linux)
- npm -g
- bun -g
- yarn -g
- pnpm -g
- gem (RubyGems, クロスプラットフォーム)
- mise (クロスプラットフォーム)
- Cargo (クロスプラットフォーム)
- pipx (クロスプラットフォーム)
- go install (クロスプラットフォーム)
- Nix (macOS, Linux)
- apt (Debian/Ubuntu)
- Snap (Linux)
- Chocolatey (Windows)
- Winget (Windows)
- Scoop (Windows)
- OS標準 (System)

## Dependency Updates (Dependabot)

- Dependabot は `cargo` と GitHub Actions を週次でチェック（どちらも 7 日 cooldown）
- `.github/workflows/dependabot-auto-merge.yml` が Dependabot PR に auto-merge (merge commit) を設定する。**semver-major は除外**。必須チェック `All checks passed`（ruleset `main`）が通るとマージされる
- リリースは `v*` タグ push 時のみなので、問題のある更新はリリース前に main 上で気づける
- semver-major は手動でレビュー・マージ
- CI に job を追加したら `ci.yml` の `all-checks` の `needs` にも追加すること
