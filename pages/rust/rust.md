---
title: Rust
layout: default
---

# Rust <a id="top" data-name="TOP"></a>

## コメント <a id="comment" data-name="コメント"></a>

```rust
// 行末までコメント
/* 複数行コメント可能 (入れ子にもできる) */
```

### ドキュメントコメント

| 記法 | 対象 |
| --- | --- |
| `///` | 直後の要素 (関数・構造体など) のドキュメント |
| `//!` | 書いたモジュールやクレート全体のドキュメント (ファイルの先頭に書く) |

Markdown で書け、`cargo doc --open` で HTML のドキュメントとして確認できる。

```rust
/// 2つの数を足す。
fn add(a: i32, b: i32) -> i32 {
    a + b
}
```

---

## 導入 <a id="introduction" data-name="導入"></a>

### インストール

#### ビルドツールの準備

Rust のビルドにはリンカとして C コンパイラ (`cc`) が必要で、C のコードを含むクレートのビルドにも使われる。あらかじめインストールしておかないとビルドエラーになることがある (以下は Ubuntu / Debian 系の例)。

```bash
sudo apt update
sudo apt install -y build-essential curl gcc
```

#### rustup スクリプトの実行

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

対話なしで既定の設定のままインストールするには、末尾を `sh -s -- -y` にする。

#### 環境変数の反映

```bash
source "$HOME/.cargo/env"
```

#### 動作確認

```bash
rustc --version
cargo --version
```

### 追加コンポーネント

必須級の公式コンポーネント。

```bash
# コード自動整形ツール (rustfmt)
rustup component add rustfmt

# 静的解析・リンター (clippy)
rustup component add clippy

# IDE・エディタ向け言語サーバー (rust-analyzer)
rustup component add rust-analyzer
```

<pre><code class="tips">既定のプロファイルには rustfmt と clippy が含まれているため、通常は追加不要 (rustup show で確認できる)。
rust-analyzer は VS Code 拡張機能などにも同梱されている。標準ライブラリのソースへジャンプしたい場合は、rust-src コンポーネントも追加する。</code></pre>

---

## rustup <a id="rustup" data-name="rustup"></a>

Rust という言語・開発環境そのものを管理するツール。

| コマンド | 説明 |
| --- | --- |
| `rustup update` | Rust のツールチェーンを最新バージョンに更新する<br>定期的に更新した方がよい |
| `rustup show` | インストールされている Rust のバージョンや、アクティブなツールチェーン、<br>追加コンポーネントの状態を確認する |
| `rustup component add rustfmt`<br>`rustup component add clippy`<br>`rustup component add rust-analyzer` | 必須級のツール (コード整形、静的解析、言語サーバー) を導入する |
| `rustup target add wasm32-unknown-unknown`<br>`rustup target list --installed` | クロスコンパイル (他の OS/環境向けビルド) 用のターゲットの追加と、導入済みターゲットの確認 |
| `rustup self update` | rustup 自体のアップデート |
| `rustup toolchain install nightly`<br>`rustup toolchain list` | stable 以外のツールチェーン (nightly / beta / 特定バージョン) の導入と、導入済みツールチェーンの確認 |
| `rustup default stable` | 既定で使うツールチェーンを切り替える |
| `rustup override set nightly` | カレントディレクトリ (プロジェクト) でだけ別のツールチェーンを使う |
| `rustup doc`<br>`rustup doc --std` | ローカルにインストール済みのドキュメント (標準ライブラリ、The Book など) をブラウザで開く。オフラインでも読める |

---

## cargo <a id="cargo" data-name="cargo"></a>

個別のプロジェクトやコードを管理するツール。

| コマンド | 説明 |
| --- | --- |
| `cargo new プロジェクト名` | プロジェクト名で新たにプロジェクトディレクトリを作る |
| `cargo init` | カレントディレクトリをプロジェクトディレクトリとする |
| `cargo run` | プロジェクトのビルドと実行を1ステップで行う<br>プログラムへの引数は `cargo run -- 引数` のように `--` の後ろに書く |
| `cargo build` | プロジェクトをビルドする |
| `cargo build --release` | 最適化を有効にしたリリースビルドを行う |
| `cargo check` | バイナリを生成せずにビルドして、エラーチェックができる |
| `cargo test` | テストを実行する |
| `cargo add クレート名` | 依存クレートを Cargo.toml に追加する |
| `cargo fmt` | rustfmt でコードを整形する |
| `cargo clippy` | clippy で静的解析 (リント) を行う |
| `cargo doc --open` | ドキュメントを生成してブラウザで開く (依存クレートの分も含まれる) |
| `cargo update` | Cargo.lock の依存クレートを、Cargo.toml が許す範囲で最新にする |
| `cargo tree` | 依存関係をツリーで表示する |
| `cargo clean` | `target` ディレクトリ (ビルド成果物) を削除する |

### 自作ツールをインストールする

<span class="code-like">cargo install</span> は、バイナリ crate をリリースビルドして、PATH の通った場所にインストールする。これにより、その時点の実行ファイルをターミナルから使用できるようになる。

- バイナリターゲット (実行ファイル) がある必要がある
    - `src/main.rs` がある (または `src/bin/` 配下にファイルがある)
    - または Cargo.toml に `[[bin]]` セクションが定義されている
- デフォルトで `~/.cargo/bin` に実行ファイルが配置される

Rust アプリケーション (バイナリ crate) を `cargo install` でインストールする方法は大別して3つある (ローカルディレクトリ、GitHub、crates.io)。

#### ローカルディレクトリからインストール

プロジェクトのルートディレクトリで以下を実行。

```bash
cargo install --path .
```

<div class="subtitle2">インストールするディレクトリを指定する</div>

`--root` でディレクトリを指定。

```bash
# ホームディレクトリ直下の bin/ にインストールする
cargo install --path . --root ~
```

<div class="subtitle2">既に同じ名前でインストールされているものを上書き</div>

`--force` オプションで上書き。

```bash
cargo install --path . --root ~ --force
```

<div class="subtitle2">アンインストール</div>

Cargo.toml に記載してあるパッケージ名を指定する。

```bash
cargo uninstall <パッケージ名>
```

`--root` を指定してインストールした場合は、アンインストール時にも同じ `--root` を指定する (`cargo uninstall --root ~ <パッケージ名>`)。

#### GitHub からインストール

```bash
cargo install --git https://github.com/username/repository_name.git
```

<div class="subtitle2">特定のコミットやブランチやタグを指定するオプション</div>

| 指定したい対象 | オプション | コマンド例 |
| --- | --- | --- |
| 特定のコミット | `--rev` | `cargo install --git <URL> --rev 1a2b3c4d` |
| 特定のブランチ | `--branch` | `cargo install --git <URL> --branch develop` |
| 特定のタグ | `--tag` | `cargo install --git <URL> --tag v1.0.0` |

#### crates.io からインストール

crates.io に公開されているバイナリ crate は、クレート名を指定するだけでインストールできる。

```bash
cargo install ripgrep
```

| 指定したい対象 | オプション | コマンド例 |
| --- | --- | --- |
| 特定のバージョン | `--version` | `cargo install ripgrep --version 14.1.0` |
| Cargo.lock の通りに依存を解決する | `--locked` | `cargo install ripgrep --locked` |

`cargo install --list` で、インストール済みのツールを確認できる。

---

## パッケージ <a id="package" data-name="パッケージ"></a>

Rust のコードは 3階層 (package, crate, module) で管理する。この章では、外側の package から順に、内側の module までを説明する。

```text
workspace (複数の package をまとめる。任意)
└─ package ........ Cargo.toml が1つ。cargo が扱う単位 (ビルド・テスト・公開)
    └─ crate ...... rustc がまとめてコンパイルする単位 (lib か bin)
        └─ module . crate の中を整理する名前空間・公開範囲の境界
            └─ item (関数・構造体・enum・trait・定数など)
```

| 知りたいこと | 読む節 |
| --- | --- |
| package / crate / module の関係、ファイル配置の約束 | 全体像、ファイル配置とターゲット |
| Cargo.toml の書き方、依存関係、Cargo.lock | Cargo.toml、依存関係 |
| ビルド設定 (最適化など)、リント、依存の差し替え、`.cargo/config.toml` との違い | Cargo.toml の「[profile] を掘り下げる」以降 |
| 機能の ON / OFF | フィーチャ |
| `mod`、`use`、`pub` の意味とエラーの原因 | module、可視性 pub、use、つまずきやすい点 |
| `main.rs` と `lib.rs` の関係 | lib と bin を分ける |
| 複数の package をまとめて管理したい | ワークスペース |
| crates.io への公開 | 公開 (publish) |

### 全体像

3つの単位は、それぞれ「誰が扱うか」が違う。

| 単位 | 一言でいうと | 扱うのは | 作り方 | 名前の決まり方 |
| --- | --- | --- | --- | --- |
| package | 1つの Cargo.toml で定義される、cargo の管理単位 | cargo | Cargo.toml を置く (`cargo new`) | `[package]` の `name` |
| crate | コンパイルの単位。1つの crate から、1つの実行ファイルか、ライブラリが生まれる | rustc | crate root のファイルを置く (`lib.rs` / `main.rs` など) | 下の「名前の決まり方」を参照 |
| module | crate の中を整理する名前空間。公開範囲 (`pub`) の境界にもなる | rustc | `mod` で宣言する | `mod` に書いた名前 |

```text
my_app/
├─ Cargo.toml
└─ src/
     ├─ lib.rs
     └─ main.rs
```

であれば

```text
package: my_app
├─ library crate → lib.rs
└─ binary crate  → main.rs
```

となる。

- 1つの package には、library crate を最大1つ、binary crate をいくつでも含められる
- ただし、crate は最低1つ必要 (何もない package は作れない)
- crate は、中に module をいくつでも持てる。module の中にさらに module を持つこともできる

「package」は cargo の言葉で、「crate」は rustc の言葉である。普段「クレートを追加する」と言うときは、実際には他人の package の library crate を依存に追加している。1つの package から出てくる library crate は1つだけなので、日常的には package と crate を区別せずに呼ぶことが多い。

#### 名前の決まり方

| 対象 | 名前 |
| --- | --- |
| package | `[package]` の `name` |
| library crate | package 名。`-` は `_` に置き換わる (`my-core` → `my_core`) |
| `src/main.rs` の binary crate | package 名 (実行ファイル名は `-` のまま。コード上の crate 名は `_`) |
| `src/bin/foo.rs` の binary crate | `foo` |
| module | `mod` に書いた名前 (ファイル名と一致させる) |

コード上で `use my_core::greet;` のように書く先頭の名前は、依存先の library crate の名前である。

### ファイル配置とターゲット

cargo は、決まった場所のファイルを見つけて、自動で crate (ターゲット) として扱う。Cargo.toml に何も書かなくても、次の配置の約束に従えば動く。

| 配置 | 種類 | 実行・利用の方法 |
| --- | --- | --- |
| `src/lib.rs` | library crate | 他の crate から `use` して使う |
| `src/main.rs` | binary crate | `cargo run` |
| `src/bin/foo.rs` | binary crate (`foo`) | `cargo run --bin foo` |
| `src/bin/foo/main.rs` | binary crate (`foo`)。複数ファイルに分けたいとき | `cargo run --bin foo` |
| `examples/*.rs` | サンプルコード (それぞれ独立した binary crate) | `cargo run --example foo` |
| `tests/*.rs` | 結合テスト (1ファイルが1つの crate) | `cargo test` |
| `benches/*.rs` | ベンチマーク | `cargo bench` |
| `build.rs` | ビルドスクリプト (ビルドの前に実行される) | 自動 |

```text
my_app/
├─ Cargo.toml
├─ build.rs            ← ビルドスクリプト
├─ src/
│   ├─ lib.rs          ← library crate の root
│   ├─ main.rs         ← binary crate の root
│   └─ bin/
│       ├─ simple.rs   ← binary crate
│       └─ tool/
│           ├─ main.rs ← binary crate の root
│           └─ args.rs
├─ examples/
│   └─ demo.rs
├─ tests/
│   ├─ basic.rs        ← 1ファイルが1つの crate
│   └─ common/
│       └─ mod.rs      ← テスト間で共有する補助コード (単独ではテストにならない)
└─ benches/
    └─ speed.rs
```

`tests/` の直下の `.rs` ファイルは、1つずつが別の crate になる。補助コードを共有したいときは、`tests/common/mod.rs` のようにサブディレクトリに置く (直下に置くと、それ自体がテストとして実行される)。

<div class="subtitle2">配置を変えたいとき</div>

crate root の場所や crate 名を変えたいときは、Cargo.toml に `[lib]` や `[[bin]]` を書く。

```toml
[package]
name = "my_app"
default-run = "my_cli"   # binary が複数あるとき、cargo run の対象を決める

[lib]
name = "my_lib"          # library crate の名前を、package 名とは別にする
path = "src/lib.rs"

[[bin]]                  # [[ ]] は、同じセクションを複数書ける (配列) という意味
name = "my_cli"
path = "src/cli_main.rs"

[[bin]]
name = "my_server"
path = "src/server_main.rs"
```

`src/bin/` に置く方法と使い分けたいときは、「開発」の章の「複数のバイナリクレートを切り替える」も参照。

#### crate の種類

通常は library crate (lib) と binary crate (bin) の2種類だけ考えればよい。

| 種類 | 役割 |
| --- | --- |
| library crate | 他の crate から使われるコードの集まり (既定は `rlib` 形式) |
| binary crate | `fn main` を持ち、実行ファイルになる |
| proc-macro crate | 手続き型マクロを提供する crate (`[lib]` に `proc-macro = true` を書く)。`derive` を自作するときに使う |
| `cdylib` / `staticlib` | 他の言語 (C など) から呼び出すための動的・静的ライブラリ (`[lib]` の `crate-type` で指定) |

### package を作る

```bash
cargo new my_app          # binary 用 (src/main.rs ができる)
cargo new my_lib --lib    # library 用 (src/lib.rs ができる)
cargo init                # いまのディレクトリを package にする (--lib も指定できる)
```

`cargo new` は、Cargo.toml、`src/main.rs` (または `src/lib.rs`)、`.gitignore` を作り、Git のリポジトリも初期化する。<br>
`src/main.rs` だけの package に、あとから `src/lib.rs` を足すだけで、lib と bin の両方を持つ package になる (Cargo.toml の変更は不要)。

### Cargo.toml (マニフェスト)

package の設定は、ルートにある Cargo.toml (マニフェスト) に書く。主なセクションは次の通り。

| セクション | 役割 |
| --- | --- |
| `[package]` | 名前、バージョン、エディションなど、package 自身の情報 |
| `[dependencies]` | 通常の依存クレート |
| `[dev-dependencies]` | テスト・ベンチマーク・examples だけで使う依存 |
| `[build-dependencies]` | `build.rs` (ビルドスクリプト) だけで使う依存 |
| `[features]` | 任意の機能 (フィーチャ) の定義 |
| `[lib]` / `[[bin]]` | crate root の場所や crate 名を変えたいときの設定 |
| `[workspace]` | ワークスペースのルートであることの宣言 |
| `[profile.*]` | 最適化レベルなど、ビルド設定 |
| `[lints]` | リント (警告・エラー) の設定 |

```toml
[package]
name = "my_app"
version = "0.1.0"
edition = "2024"

[dependencies]
serde = { version = "1", features = ["derive"] }

[dev-dependencies]
assert_cmd = "2"
```

#### [package] の主な項目

| 項目 | 説明 |
| --- | --- |
| `name` | package 名。crates.io に公開するときの名前でもある |
| `version` | バージョン (`主.副.パッチ` の形式。SemVer に従う) |
| `edition` | 言語の版 (2015 / 2018 / 2021 / 2024) |
| `rust-version` | このコードをビルドできる、最小の Rust のバージョン |
| `description` / `license` / `repository` / `readme` | 公開用の情報。crates.io に公開するには、`description` と `license` (または `license-file`) が必要 |
| `keywords` / `categories` | crates.io での検索用 |
| `publish` | `false` にすると、`cargo publish` ができなくなる (誤公開の防止) |
| `default-run` | binary が複数あるときの、`cargo run` の既定の対象 |

`edition` は、言語の仕様を、後方互換を壊す変更を含めて更新するための仕組みで、crate ごとに決まる。edition が違う crate 同士も、問題なく組み合わせられる (自分の crate が 2024 で、依存先が 2018 でもよい)。

#### TOML の書き方

Cargo.toml は TOML という形式で書く。次の3つの書き方を押さえておくと、他の人の Cargo.toml も読める。

| 書き方 | 例 | 意味 |
| --- | --- | --- |
| テーブル | `[package]` | `[名前]` から、次の `[ ]` までが1つのまとまり |
| 配列テーブル | `[[bin]]` | 同じ名前のテーブルを、繰り返し書ける (全体で1つの配列になる) |
| インラインテーブル | `{ version = "1", features = ["derive"] }` | テーブルを1行で書く |

同じ内容は、いくつかの形で書ける。次の3つは、どれも同じ意味になる。

```toml
# ① インラインテーブル (1行で収まるときに読みやすい)
[dependencies]
serde = { version = "1", features = ["derive"] }
```

```toml
# ② 独立したテーブル (項目が多いときに読みやすい)
[dependencies.serde]
version = "1"
features = ["derive"]
```

```toml
# ③ ドットでつなぐ (version.workspace = true も、この書き方)
[dependencies]
serde.version = "1"
serde.features = ["derive"]
```

- キーに `.` や `(` を含むときは、`[target.'cfg(windows)'.dependencies]` のように、引用符で囲む
- 同じテーブルを2か所に分けて書く (`[dependencies]` を2回書くなど) と、エラーになる
- 値の型が違うと、読み込みでエラーになる (`publish = false` を `publish = "false"` と書くなど)
- cargo が知らないキーは、エラーにならず、`unused manifest key` という警告になって無視される。`[dev-dependency]` のような綴りの間違いは、設定が効かないまま気づきにくいので、警告を見逃さない

#### [package] のその他の項目

先の表にない項目のうち、よく使うもの。

| 項目 | 説明 |
| --- | --- |
| `authors` | 作者の一覧 (`["名前 <mail@example.com>"]`)。いまは省略されることが多い |
| `documentation` / `homepage` | ドキュメント・ホームページの URL。`documentation` を省略すると、crates.io は docs.rs へリンクする |
| `include` / `exclude` | 公開するパッケージに、含めるファイル・除くファイル |
| `publish` | `false` のほか、`["my-registry"]` のように、公開先のレジストリを限定する書き方もある |
| `build` | ビルドスクリプトのパス。`build = false` で、`build.rs` を自動で使わないようにできる |
| `links` | C などのネイティブライブラリにリンクする package が、そのライブラリの名前を宣言する。同じ名前を宣言する package は、1つのビルドに1つだけ |
| `autobins` / `autoexamples` / `autotests` / `autobenches` | 「ファイル配置とターゲット」の約束による、自動の検出を止める (`false`)。止めたターゲットは、`[[bin]]` などで明示する |
| `resolver` | フィーチャの統合方法。ワークスペースでは、ルートの `[workspace]` に書く (「フィーチャの統合」を参照) |
| `metadata` | 外部のツール向けの自由な設定。後述 |

<div class="subtitle2">公開するファイルを絞る</div>

```toml
[package]
exclude = ["/tests/fixtures/*", "*.png"]   # 公開するパッケージから除く
# include = ["/src/**", "/Cargo.toml", "/README.md"]   # 逆に、含めるものだけを列挙する
```

```bash
cargo package --list   # 公開するパッケージに含まれるファイルの一覧
```

除いたファイルを `include_str!` などで読んでいると、公開のときに cargo が行うビルドの確認で失敗する。公開の前に、`cargo package --list` と `cargo publish --dry-run` で確認する。

<div class="subtitle2">プレリリース版のバージョン</div>

`version = "1.0.0-beta.1"` のように、`-` の後ろに識別子を付けると、正式版の前のバージョンになる (`1.0.0-beta.1` < `1.0.0-beta.2` < `1.0.0`)。依存する側が `"1.0.0-beta.1"` のように、プレリリースを明示した指定をしない限り、プレリリース版は選ばれない。

#### ターゲットの設定 ([lib] / [[bin]] / [[example]] / [[test]] / [[bench]])

「ファイル配置とターゲット」の節で見た、自動で検出されるターゲットは、Cargo.toml に同じ名前のセクションを書くと、個別に設定できる。

| セクション | 対象 | 書ける数 |
| --- | --- | --- |
| `[lib]` | library crate | 1つ |
| `[[bin]]` | binary crate | 複数 |
| `[[example]]` | `examples/` | 複数 |
| `[[test]]` | `tests/` (結合テスト) | 複数 |
| `[[bench]]` | `benches/` | 複数 |

| キー | 説明 |
| --- | --- |
| `name` | ターゲット名 (`[lib]` 以外は必須) |
| `path` | crate root のファイル |
| `test` | `cargo test` の対象にするか |
| `doctest` | ドキュメント内のコードをテストするか (`[lib]` で意味がある) |
| `bench` | `cargo bench` の対象にするか |
| `doc` | `cargo doc` の対象にするか |
| `harness` | 標準のテストハーネスを使うか。`false` にすると、`fn main` を自分で書く (独自のテストランナーや、ベンチマーク用のライブラリを使うとき) |
| `crate-type` | `[lib]` の種類 (`"lib"`、`"cdylib"`、`"staticlib"` など) |
| `proc-macro` | `[lib]` を、手続き型マクロの crate にする |
| `required-features` | 指定したフィーチャが有効なときだけ、そのターゲットをビルドする (`[lib]` 以外) |

```toml
[features]
server = ["dep:tokio"]

[dependencies]
tokio = { version = "1", optional = true }

[[bin]]
name = "my_server"
path = "src/server_main.rs"
required-features = ["server"]   # server が有効なときだけビルドされる

[[test]]
name = "integration"
harness = false                  # tests/integration.rs に、fn main を書く
```

- `required-features` のターゲットは、フィーチャが無効だと、`cargo build` では飛ばされる。`cargo run --bin my_server` のように名指しすると、「フィーチャが必要」というエラーになるので、`--features server` を付ける
- `[[bin]]` などを書いても、ほかのターゲットの自動検出は止まらない。すべてを手書きにしたいときは、`autobins = false` などを `[package]` に書く

#### [profile] を掘り下げる

ビルドの設定 (最適化の度合い、デバッグ情報など) は、`[profile.*]` で決める。どの profile を使うかは、cargo のコマンドで決まる。

| profile | 使われる場面 | 傾向 |
| --- | --- | --- |
| `dev` | `cargo build` / `cargo run` / `cargo check` | 最適化なし。ビルドが速く、デバッグしやすい |
| `release` | `--release` を付けたとき | 最適化あり。実行が速い |
| `test` | `cargo test` | `dev` を引き継ぐ |
| `bench` | `cargo bench` | `release` を引き継ぐ |

<div class="subtitle2">主な設定と既定値</div>

| 設定 | 説明 | dev | release |
| --- | --- | --- | --- |
| `opt-level` | 最適化のレベル。`0` (なし) 〜 `3` (最大)。サイズ重視の `"s"` / `"z"` もある | `0` | `3` |
| `debug` | デバッグ情報を出すか。`true` / `false` のほか、行番号だけを出す `"line-tables-only"` などがある | `true` | `false` |
| `debug-assertions` | `debug_assert!` と `cfg(debug_assertions)` を有効にするか | `true` | `false` |
| `overflow-checks` | 整数のオーバーフローを検査して、パニックにするか | `true` | `false` |
| `lto` | リンク時最適化。`false` は crate の中だけの軽い最適化、`"thin"` は軽め、`true` (= `"fat"`) は全体、`"off"` は無効 | `false` | `false` |
| `codegen-units` | コンパイルを分割する数。少ないほど最適化が効くが、ビルドは遅くなる | `256` | `16` |
| `panic` | パニックの動作 (`"unwind"` / `"abort"`) | `"unwind"` | `"unwind"` |
| `incremental` | 増分コンパイル (前回からの差分だけをコンパイルする) | `true` | `false` |

「型」の章の「オーバーフロー」で見た、デバッグビルドとリリースビルドの挙動の違いは、`overflow-checks` の既定値の違いによるもの。リリースビルドでも検査したいときは、`overflow-checks = true` にする。

<div class="subtitle2">目的別の設定</div>

| やりたいこと | 設定 |
| --- | --- |
| 実行速度を優先する | `opt-level = 3`、`lto = "fat"`、`codegen-units = 1` (ビルドは遅くなる) |
| 実行ファイルを小さくする | `opt-level = "z"`、`lto = true`、`codegen-units = 1`、`panic = "abort"`、`strip = true` |
| リリースビルドでも、行番号付きのバックトレースを出す | `debug = "line-tables-only"` |
| リリースビルドでも、オーバーフローを検査する | `overflow-checks = true` |

```toml
[profile.release]
opt-level = 3
lto = "fat"
codegen-units = 1
panic = "abort"
strip = true
```

<div class="subtitle2">panic = "abort" の注意</div>

`panic = "abort"` にすると、パニックした時点で、プロセスがすぐ終了する。実行ファイルは小さくなるが、次の動作が変わる。

- スタックの巻き戻し (unwind) が起こらないので、`Drop` が呼ばれない
- `std::panic::catch_unwind` で、パニックを捕まえられない
- スレッドの中のパニックも、プロセス全体を止める (「スレッド」の章の「スレッドのパニック」で見た、`join()` で `Err` として受け取る動作は使えない)

`cargo test` と `cargo bench` は、この設定を無視して、巻き戻しを行う。

<div class="subtitle2">独自の profile を作る</div>

`inherits` で元にする profile を指定すると、新しい名前の profile を作れる。

```toml
[profile.release-small]
inherits = "release"   # 必須。元にする profile
opt-level = "z"
lto = true
```

```bash
cargo build --profile release-small   # 成果物は target/release-small/ に出る
```

`--release` は `--profile release` の短い書き方。`dev` の成果物だけは、`target/debug/` に出る。

<div class="subtitle2">依存だけ設定を変える</div>

開発中に、自分のコードは最適化せずに (ビルドを速く)、依存のコードだけ最適化したい (実行を速く) ときは、`package` で対象を絞る。

```toml
[profile.dev]
opt-level = 1

[profile.dev.package."*"]       # "*" は、ワークスペースのメンバー以外のすべて (= 依存)
opt-level = 3

[profile.dev.package.image]     # 特定の依存だけ
opt-level = 3

[profile.dev.build-override]    # build.rs と、proc-macro (とその依存)
opt-level = 3
```

profile は、単独の package ならその Cargo.toml、ワークスペースならルートの Cargo.toml だけで読まれる。メンバーの Cargo.toml に書いても、警告が出て無視される。

#### [lints]

リント (警告・エラー) のレベルを、コードの先頭の `#![deny(...)]` の代わりに、Cargo.toml で決められる (Rust 1.74〜)。package のすべてのターゲット (lib、bin、tests など) に、まとめて効く。

```toml
[lints.rust]
unsafe_code = "forbid"
unexpected_cfgs = { level = "warn", check-cfg = ['cfg(my_flag)'] }

[lints.clippy]
pedantic = { level = "warn", priority = -1 }   # グループ全体を warn にする
missing_errors_doc = "allow"                   # グループの中の1つだけ、許可にする
unwrap_used = "warn"
```

| レベル | 意味 |
| --- | --- |
| `"forbid"` | エラー。コードの `#[allow(...)]` でも、緩められない |
| `"deny"` | エラー |
| `"warn"` | 警告 |
| `"allow"` | 何も出さない |

- `priority` は、同じ内容の設定が競合したときの順序で、小さい値から先に適用される (既定は `0`)。グループ (`pedantic` など) は `-1` にして、個別のリントの設定 (`0`) で、あとから上書きする
- コード側の `#[allow(...)]` は、`forbid` を除いて、Cargo.toml の設定より優先される
- `#[cfg(my_flag)]` のように、自分で決めた `cfg` を使うと、未知の `cfg` として警告が出る (Rust 1.80〜)。`check-cfg` で宣言すると、警告が消える
- ワークスペースで共有するときは、「リントを共有する」の節を参照

#### [patch] で依存を差し替える

依存先の crate (間接的な依存も含む) を、ローカルのコードや、Git の特定のブランチに差し替えられる。依存先のバグ修正を、リリースの前に試したいときなどに使う。

```toml
[patch.crates-io]                       # crates.io の crate を差し替える
serde = { path = "../serde" }           # ローカルのコード
regex = { git = "https://github.com/me/regex", branch = "fix-bug" }   # Git のブランチ

[patch."https://github.com/user/repo"]  # Git の依存を差し替えるときは、URL を書く
my_lib = { path = "../my_lib" }
```

- 差し替えるコードのバージョンが、依存の要求の範囲に合っていないと、差し替えは使われず、`was not used in the crate graph` という警告が出る
- ルート (単独の package ならその Cargo.toml、ワークスペースならルート) の `[patch]` だけが有効。ライブラリの `[patch]` は、そのライブラリを使う側では無視される
- あくまで一時的な措置。本家が修正をリリースしたら、`[patch]` を消して、`cargo update -p クレート名` で戻す
- 差し替えが効いているかは、`cargo tree -i クレート名` で、差し替え先のパスや URL が表示されるかで確認する
- 古い `[replace]` というセクションもあるが、非推奨なので、`[patch]` を使う

#### [package.metadata]

cargo 自身は読まず、外部のツールが読むための、自由な設定の置き場所。ツールごとに、`[package.metadata.ツール名]` の名前の下に書く。

```toml
[package.metadata.docs.rs]
all-features = true   # docs.rs が、全フィーチャを有効にして、ドキュメントを生成する
```

ワークスペース全体に関わる設定は、`[workspace.metadata]` に書く。`cargo metadata --format-version 1` を実行すると、package、依存、ターゲット、`metadata` をまとめた JSON が出力されるので、ツールはこれを読んで動く。

#### Cargo.toml を操作・確認するコマンド

| コマンド | 説明 |
| --- | --- |
| `cargo add serde` | 最新のバージョンを調べて、`[dependencies]` に追記する |
| `cargo add serde@1.0.200` | バージョンを指定して追加する |
| `cargo add serde -F derive`<br>`cargo add serde --features derive` | フィーチャを有効にして追加する |
| `cargo add tokio --no-default-features -F rt` | default のフィーチャを無効にして追加する |
| `cargo add assert_cmd -D`<br>`cargo add assert_cmd --dev` | `[dev-dependencies]` に追加する |
| `cargo add cc --build` | `[build-dependencies]` に追加する |
| `cargo add serde_json --optional` | `optional = true` で追加する |
| `cargo add serde --rename ser` | 別名で追加する (「依存の別名」を参照) |
| `cargo add my_core --path ../my_core` | path 依存として追加する |
| `cargo add クレート名 --git URL` | Git の依存として追加する |
| `cargo remove serde` | 依存を削除する (`-D` / `--build` で、種類を指定する) |
| `cargo locate-project` | 今の package の Cargo.toml の場所を表示する (`--workspace` でルート) |
| `cargo metadata --format-version 1` | package、依存、ターゲットの情報を JSON で出力する (ツールとの連携向け) |
| `cargo package --list` | 公開するパッケージに含まれるファイルの一覧を表示する |
| `cargo publish --dry-run` | 公開の手前までを試す |

#### .cargo/config.toml との違い

Cargo.toml とは別に、cargo の動作そのものを設定する `.cargo/config.toml` がある。

| | Cargo.toml | .cargo/config.toml |
| --- | --- | --- |
| 何の設定か | package の中身 (名前、依存、フィーチャ、ビルド設定) | cargo を使う環境・動作 (ビルドのターゲット、リンカ、コマンドの別名、環境変数など) |
| 置き場所 | package のルート | プロジェクト内の `.cargo/config.toml`、またはユーザー全体の `$CARGO_HOME/config.toml` (既定は `~/.cargo/config.toml`) |
| 利用者への影響 | 依存先として使われるとき、読まれる | 依存先の config は読まれない。利用者のビルドには影響しない |
| 主なセクション | `[dependencies]`、`[features]`、`[profile.*]`、`[lints]` | `[build]`、`[target.*]`、`[alias]`、`[env]` |

cargo は、カレントディレクトリから親のディレクトリへ順にたどって、見つかったすべての config.toml を統合する。同じキーがあれば、近い (深い) ものが優先され、最後に `$CARGO_HOME/config.toml` が読まれる。

```toml
# .cargo/config.toml
[build]
target = "x86_64-pc-windows-gnu"   # cargo build の既定のターゲット

[alias]
lint = "clippy --workspace --all-targets -- -D warnings"   # cargo lint で実行できる

[env]
RUST_LOG = "debug"                 # cargo run などで設定される環境変数
```

「WSL2 で Windows 開発」の章でも、`.cargo/config.toml` で、ターゲットとリンカを設定している。

### 依存関係

#### 依存の種類

| セクション | 使われる場面 |
| --- | --- |
| `[dependencies]` | 通常のビルド。実行ファイルやライブラリに含まれる |
| `[dev-dependencies]` | テスト、examples、ベンチマーク。利用者には引き継がれない |
| `[build-dependencies]` | `build.rs` の実行だけ |
| `[target.'cfg(windows)'.dependencies]` | 特定の OS・環境でだけ必要な依存 |

```toml
[dependencies]
serde = "1"

[target.'cfg(windows)'.dependencies]
windows = "0.58"    # Windows のときだけ依存に含まれる
```

#### 取得元

| 取得元 | 書き方 | 備考 |
| --- | --- | --- |
| crates.io | `serde = "1"` | 既定の取得元 |
| Git | `my_lib = { git = "https://github.com/user/my_lib" }` | `branch` / `tag` / `rev` で指定できる |
| ローカルのパス | `my_lib = { path = "../my_lib" }` | 自作の package 同士をつなぐ。「path 依存」の節を参照 |
| path + version | `my_core = { path = "../my_core", version = "0.1.0" }` | 開発中は path、公開時は version が使われる |

追加の方法や Git・path の詳しい書き方は、<a href="#external-crates">外部クレート</a> の章を参照。

#### バージョンの書き方

バージョンは、`主.副.パッチ` の形式で、互換性のない変更があると「主」が上がる (SemVer)。Cargo.toml に書いた `"1.2.3"` は、実際には「1.2.3 以上で、互換性のある範囲」(`^1.2.3`) として扱われる。

| 書き方 | 許可される範囲 |
| --- | --- |
| `"1.2.3"` (= `"^1.2.3"`) | 1.2.3 以上、2.0.0 未満 |
| `"1"` | 1.0.0 以上、2.0.0 未満 |
| `"0.2.3"` | 0.2.3 以上、0.3.0 未満 (`0.x` は、副が上がると互換性がないものとして扱う) |
| `"0.0.3"` | 0.0.3 のみ (`0.0.x` は、パッチが上がっても互換性がないものとして扱う) |
| `"~1.2.3"` | 1.2.3 以上、1.3.0 未満 |
| `"=1.2.3"` | 1.2.3 に固定 |
| `">=1.2, <1.5"` | 範囲を直接指定 |

#### Cargo.lock

Cargo.toml が「このバージョンの範囲でよい」という希望なら、Cargo.lock は「実際に選ばれたバージョン」の記録である。ビルドのとき、Cargo.lock があればその通りに、なければ範囲の中で最新のものを選んで、Cargo.lock を作る。

| 項目 | 内容 |
| --- | --- |
| 作られるタイミング | 初回のビルド (`cargo build` / `cargo check` など) |
| 記録されるもの | 間接的な依存を含む、すべての依存のバージョンと取得元 |
| 手で編集するか | しない。`cargo update` などの cargo のコマンドで更新する |
| コミットするか | アプリケーション (binary) はコミットして、ビルドの再現性を保つ。ライブラリでも、CI の再現性のためにコミットしてよい (ライブラリを利用する側では、依存先の Cargo.lock は無視される) |

| コマンド | 説明 |
| --- | --- |
| `cargo update` | すべての依存を、Cargo.toml が許す範囲で最新にする |
| `cargo update -p serde` | `serde` だけを更新する |
| `cargo update -p serde --precise 1.0.200` | `serde` を指定したバージョンにする |

#### 依存の別名

package 名と違う名前で、コードの中から使いたいときは、`package` で元の名前を指定する。

```toml
[dependencies]
json = { package = "serde_json", version = "1" }
```

```rust
// serde_json を json という名前で使える
let v: json::Value = json::from_str("{}").unwrap();
```

#### 依存関係を調べる

| コマンド | 説明 |
| --- | --- |
| `cargo tree` | 依存関係をツリーで表示する |
| `cargo tree -i serde` | `serde` に依存しているものを逆向きにたどる (なぜこの crate が入っているかを調べる) |
| `cargo tree -d` | 複数のバージョンが混在している依存を表示する |
| `cargo tree -e features` | フィーチャも含めて表示する |

### フィーチャ

`[features]` で、コンパイル時に切り替えられる機能を定義する。使う人が必要な機能だけを選べるようにして、依存やビルド時間を減らすための仕組みである。

#### 定義する

オプションの依存 (`optional = true`) は、フィーチャを有効にしたときだけビルドされる。

```toml
[features]
default = ["json"]          # 何も指定しなければ有効になる
json = ["dep:serde_json"]   # json を有効にすると serde_json も有効になる
full = ["json", "yaml"]     # 他のフィーチャをまとめる
yaml = []                   # 依存を持たない、コードの切り替えだけのフィーチャ

[dependencies]
serde_json = { version = "1", optional = true }
```

```rust
#[cfg(feature = "json")]
pub fn to_json() { /* json が有効なときだけコンパイルされる */ }

#[cfg(not(feature = "json"))]
pub fn to_json() { /* 無効なときの代わりの実装 */ }

if cfg!(feature = "json") { /* 式として、実行時に分岐したいとき (どちらのコードもコンパイルはされる) */ }
```

`cfg(...)` は、条件を満たさない部分を、コンパイルの対象から外す。`cfg!(...)` は、条件を `true` / `false` の値にするだけである。

#### 有効にする

<div class="subtitle2">自分のビルドで指定する</div>

```bash
cargo build --features json        # フィーチャを有効にしてビルド
cargo build --no-default-features  # default を無効にしてビルド
cargo build --all-features         # すべてのフィーチャを有効にしてビルド
```

<div class="subtitle2">依存先のフィーチャを指定する</div>

```toml
[dependencies]
my_core = { path = "../my_core", features = ["json"] }
tokio = { version = "1", default-features = false, features = ["rt"] }
```

#### 依存のフィーチャを引き継ぐ

自分のフィーチャを有効にしたときに、依存先のフィーチャも有効にしたいときは、`パッケージ名/フィーチャ名` と書く。

```toml
[features]
derive = ["serde/derive"]      # derive を有効にすると、serde の derive も有効になる
std = ["serde?/std"]           # ? は、serde が有効なときだけ、serde の std を有効にする

[dependencies]
serde = { version = "1", optional = true }
```

`dep:` を一度も使っていないオプションの依存は、同じ名前のフィーチャが自動で作られる (暗黙のフィーチャ)。`dep:serde` のように1か所でも `dep:` を使うと、この暗黙のフィーチャは作られなくなり、`[features]` に書いた名前だけが公開される。依存の名前をそのままフィーチャ名にしたくないときは `dep:` を使う。

#### 設計の考え方

フィーチャは足し算で、有効にすることはあっても、他のクレートが有効にしたものを無効にすることはできない (複数の crate が、同じ依存の別々のフィーチャを要求すると、合算されて1回だけビルドされる。「ワークスペース」の「フィーチャの統合」の節を参照)。そのため、フィーチャは「あると機能が増える」形で設計する。

- 同時に有効にできない (排他的な) フィーチャは作らない。合算されたときに壊れるため
- フィーチャを有効にしても、公開 API が削られるような設計にしない
- 組み合わせでビルドが壊れていないか、`--no-default-features` と `--all-features` の両方で確認しておく

### module

module は、crate の中を整理するための名前空間で、3つの役割を持つ。

| 役割 | 説明 |
| --- | --- |
| 整理 | 関連するコードを、名前のついた単位にまとめる |
| 名前の衝突を避ける | 別の module なら、同じ名前の関数や型を作れる (`crate::a::run` と `crate::b::run`) |
| 公開範囲を決める | 要素は、既定では module の外から見えない。見せたいものにだけ `pub` を付ける |

ファイルシステムにたとえると分かりやすい。module はディレクトリ、`pub` なしの要素は「その中の人しか触れないファイル」、パスの `crate::` は `/`、`self::` は `./`、`super::` は `../` にあたる。

#### crate root

crate には必ず根 (root) があり、library crate であれば lib.rs が、binary crate であれば main.rs が root となる。<br>
`src/bin/` 配下の各 `.rs` ファイルも、それぞれ独立した binary crate の root になる。

root の module には名前がなく、パスの上では `crate` と書く。すべての module は、この root から枝分かれした木の一部になる。

#### mod で子 module を宣言する

例えば lib.rs における `mod search;` は、この module の中に search という module がある、という宣言になる。

```rust
// lib.rs
mod search;
```

```text
crate
└─ search
```

重要なのは、`mod` が「宣言」だということである。ファイルを置いただけでは、module は存在しない。`mod search;` と書かれてはじめて、コンパイラが `search` の本体を探して読み込み、木に登録する。

#### 子 module の本体の置き場所

`mod search;` の本体は、次のいずれかの形で書ける。

| 書き方 | 本体の場所 |
| --- | --- |
| ファイルに分ける (現在の主流) | `search.rs` |
| ファイルに分ける (旧来) | `search/mod.rs` |
| 同じファイルの中に書く (インライン) | `mod search { ... }` |

さらに子 module を持たせるときは、同名の .rs とディレクトリを並べて、

```text
src/
├─ lib.rs
├─ search.rs
└─ search/
    └─ file.rs
```

```rust
// lib.rs
mod search;
```

```rust
// search.rs
mod file;
```

```text
crate
└─ search
     └─ file
```

となる。

<div class="subtitle2">mod.rs を使う旧来の書き方</div>

```text
src/
├─ lib.rs
└─ search/
    ├─ mod.rs   ← search module の本体 (search.rs の代わり)
    └─ file.rs
```

どちらの書き方でも同じ module 構造になる。現在は `search.rs` と `search/` を並べる形が主流で、ファイル名だけでどの module か分かりやすい (エディタのタブが `mod.rs` だらけにならない)。

#### mod 宣言とファイルの対応

`mod x;` と書くと、コンパイラは、宣言を書いたファイルの場所から決まる位置で `x` の本体を探す。

| `mod x;` を書いた場所 | 探されるファイル |
| --- | --- |
| `lib.rs` / `main.rs` (crate root) | `src/x.rs` または `src/x/mod.rs` |
| `src/a.rs` | `src/a/x.rs` または `src/a/x/mod.rs` |
| `src/a/mod.rs` | `src/a/x.rs` または `src/a/x/mod.rs` |

「子 module のファイルは、親 module と同じ名前のディレクトリの下に置く」と覚えるとよい。crate root だけは、`lib.rs` が `src/` 直下にあるので、子も `src/` 直下に置く。

- `x.rs` と `x/mod.rs` が両方あるとエラー (E0761) になる
- どちらもないとエラー (E0583: file not found for module) になる
- 例外的に、`#[path = "other/place.rs"] mod x;` でファイルの場所を直接指定できる。ただし、読みにくくなるので、通常は使わない

#### インライン module

ファイルを分けずに、`{ }` で本体を直接書くこともできる。

```rust
// lib.rs
mod config {
    pub struct Config {
        pub verbose: bool,
    }
}
```

木の上では、ファイルに分けた module と同じ扱いになる (この例なら `crate::config`)。テストを書く `#[cfg(test)] mod tests { ... }` が代表的な使い方である。<br>
インライン module の中で `mod x;` と宣言した場合は、そのインライン module の名前の分だけディレクトリが一段深くなったものとして探される (`lib.rs` の `mod a { mod b; }` なら `src/a/b.rs`)。

#### module ツリーの全体像

module は、crate root を根とした木構造になる。木は `mod` 宣言をたどって作られるもので、ディレクトリの構造がそのまま木になるわけではない。

```text
src/
├─ lib.rs
├─ config.rs
├─ search.rs
├─ search/
│   ├─ file.rs
│   └─ text.rs
└─ util.rs
```

```rust
// lib.rs
mod config;
mod search;
pub mod util;
```

```rust
// search.rs
mod file;
mod text;
```

これで module ツリーは次のようになる。

```text
crate                  ← lib.rs (crate root)
├─ config
├─ search
│   ├─ file
│   └─ text
└─ util
```

木の上の位置が、そのまま module のパスになる。

| module | パス |
| --- | --- |
| crate root | `crate` |
| config | `crate::config` |
| search | `crate::search` |
| file | `crate::search::file` |
| text | `crate::search::text` |
| util | `crate::util` |

親は必ず1つで、子はいくつでも持てる。同じ親を持つ module (`file` と `text`) を兄弟と呼ぶ。

#### module のパス (crate / self / super)

木の上の別の module や要素を指すときは、起点を決めてパスを書く。

| 書き出し | 起点 | `search/text.rs` からの例 |
| --- | --- | --- |
| `crate::` | 自分の crate の root (絶対パス) | `crate::config::Config` |
| `self::` | 今いる module | `self::helper` |
| `super::` | 1つ上の親 module | `super::file` |
| `crate 名::` | 別の crate (依存先や、自作の lib など) | `my_app::util` |
| `::crate 名::` | 同上。同名の module があるときに、外部の crate であることを明示する | `::serde::Serialize` |
| 名前だけ | 今いる module (または `use` で持ってきた名前) | `helper()` |

`super::super::` のように重ねると、さらに上の祖先をたどれる。

```rust
// search/text.rs (パス: crate::search::text)
use crate::config::Config; // root から数える。この module を移動しても書き換えなくてよい
use super::file;           // 親 (crate::search) の子、つまり兄弟の file
```

近い module (親・兄弟) には `super::`、離れた module には `crate::` を使うと読みやすい。<br>
`crate::` は、module を別の場所に移動しても、パスを書き換えなくて済む。`super::` は、親子の関係が変わらない限り、親ごと移動しても書き換えなくて済む。

#### 可視性 pub

module の中の要素は、既定では非公開で、定義された module とその子孫の module の中でしか使えない。外から使わせたいものには `pub` を付ける。

```rust
// lib.rs
mod search;           // 非公開の module (クレートの外からは見えない)
pub mod util;         // 公開する module
```

`pub` のない要素は、定義された module と、その子孫の module から見える。つまり、子から親の非公開な要素は使えるが、親から子の非公開な要素は使えない。

```rust
// search.rs
mod file;

fn internal() {}

pub fn run() {
    file::read(); // read に pub がなければエラー (親から子の非公開は見えない)
}
```

```rust
// search/file.rs
pub fn read() {
    super::internal(); // OK (子から親の非公開は見える)
}
```

`pub` には範囲を指定する書き方もある。

| 書き方 | 見える範囲 |
| --- | --- |
| (なし) | その module と、その子孫 |
| `pub(super)` | 親 module (とその子孫) |
| `pub(in crate::search)` | 指定した祖先 module (とその子孫) |
| `pub(crate)` | 同じ crate の中 |
| `pub` | crate の外 (ただし、そこまでの経路の module もすべて公開されている場合) |

crate の外から使えるのは、root から `pub mod` でつながった `pub` な要素だけである。非公開の module の中に `pub fn` があっても、そのままでは外から辿れない。その場合は、後述の `pub use` で再公開する。<br>
同じ crate の中では、root 直下の非公開 module (`mod config;`) も、すべての module から見える。root の子は、root の子孫、つまり crate 全体から見えるため。

<div class="subtitle2">要素ごとの可視性のルール</div>

| 要素 | 既定 | 備考 |
| --- | --- | --- |
| 関数・構造体・enum・定数・module | 非公開 | `pub` を付ける |
| 構造体のフィールド | 非公開 | 構造体が `pub` でも、フィールドは個別に `pub` が必要 (タプル構造体の要素も同じ) |
| `impl` のメソッド・関連関数 | 非公開 | `pub fn` にする |
| enum のバリアント | enum と同じ | enum が `pub` なら、すべてのバリアントとその中身も公開される |
| trait のメソッド | trait と同じ | trait が `pub` なら、メソッドも公開される。`impl Trait for ...` の中に `pub` は書かない |

フィールドが非公開の構造体は、外の module からは、`Config { ... }` と直接書いて作れない。作り方を関連関数にまとめておくと、中身の不変条件を守れる (カプセル化)。

```rust
pub struct Port(u16);          // フィールドは非公開

impl Port {
    pub fn new(n: u16) -> Option<Port> {
        if n >= 1024 { Some(Port(n)) } else { None } // 範囲のチェックを必ず通る
    }
    pub fn get(&self) -> u16 { self.0 }
}
```

#### use でパスを短くする

`use` は、長いパスに短い名前を付けて、今のスコープに持ってくる。

```rust
use my_app::util::helper; // main.rs などから、自作の lib.rs の要素を使う
use crate::search::find;  // 自分のクレートの root から数えたパス
use super::config;        // 1つ上の module から数えたパス
```

| 書き方 | 意味 |
| --- | --- |
| `use a::b;` | `a::b` を、`b` という名前で使えるようにする |
| `use a::b as c;` | 別名 `c` を付ける (名前の衝突を避けるときにも使う) |
| `use a::{b, c};` | 同じ親のものをまとめて書く |
| `use a::{self, b};` | `a` 自身と `a::b` を同時に持ってくる |
| `use a::*;` | `a` の公開要素を、すべて持ってくる (glob)。通常は避けて、テストの `use super::*;` や prelude で使う |
| `pub use a::b;` | 持ってくるだけでなく、自分の公開 API として再公開する |

<div class="subtitle2">mod と use の違い</div>

初心者が混乱しやすい点なので、役割をはっきり分けておく。

| | `mod` | `use` |
| --- | --- | --- |
| 役割 | module を木に登録する (存在を宣言する) | 名前のショートカットを作る |
| ファイルとの関係 | 本体のファイルを探して読み込む | ファイルとは関係ない |
| 書く回数 | 1つの module につき、親で1回だけ | 必要な場所ごとに、何回でも |
| 書かないと | module が存在しない (コンパイルの対象にならない) | 動く (フルパスで書けばよい) |

つまり、`use` は省略できるが、`mod` は省略できない。Python の `import` は「ファイルを探して読み込む」と「名前を持ってくる」を同時に行うが、Rust ではその2つが `mod` と `use` に分かれている。

<div class="subtitle2">use の書き方の慣習</div>

- 関数は、親の module まで `use` して、`fs::read_to_string(...)` のように呼ぶ (どこから来た関数か分かる)
- 構造体・enum・trait は、そのものを `use` する (`use std::collections::HashMap;`)
- 同じ名前が衝突するときは、親の module までを使うか、`as` で別名を付ける (`use std::io::Result as IoResult;`)
- `use` は、関数の中にも書ける (その中だけで有効)。rustfmt が並び順を整える

#### pub use で公開 API を設計する

内部の module の構造と、利用者に見せたい構造は、別にできる。`pub use` で再公開すると、内部の構造を変えても、利用者のコードを壊さずに済む。

```rust
// lib.rs
mod error;      // どちらも非公開 (内部の構造)
mod parser;

pub use error::Error;     // my_lib::Error として公開
pub use parser::parse;    // my_lib::parse として公開
```

```rust
// 利用する側
use my_lib::{parse, Error};   // my_lib::parser::parse のように深く書かなくてよい
```

利用者は `parser` という module の存在を知らなくてよく、後から `parser` を `parser/` に分割しても影響を受けない。標準ライブラリの prelude も、この仕組みで、よく使う型を `use` なしで使えるようにしている。自作のライブラリでも、よく使うものをまとめて再公開する `pub mod prelude { pub use ...; }` を用意することがある。

#### つまずきやすい点

<div class="subtitle2">エラーから原因をたどる</div>

| エラー | 意味 | 主な原因 |
| --- | --- | --- |
| E0432 (unresolved import) | `use` の先が見つからない | `mod` 宣言を書き忘れた、パスの綴り間違い、依存を Cargo.toml に追加していない |
| E0433 (failed to resolve) | パスの途中が見つからない | 上と同じ。`use` していない module や crate の名前を使った |
| E0603 (private) | 非公開の module・関数・型を使おうとした | `pub` を付け忘れた。または、途中の module が非公開 |
| E0616 (private field) | 非公開のフィールドに触れた | フィールドに `pub` がない。関連関数経由で作る・読む設計にする |
| E0624 (private method) | 非公開のメソッドを呼んだ | メソッドに `pub` がない |
| E0583 | `mod x;` の本体のファイルが見つからない | ファイル名・場所が、`mod` 宣言の位置と合っていない |
| E0761 | `x.rs` と `x/mod.rs` の両方がある | どちらかを削除する |

<div class="subtitle2">エラーにならない間違い</div>

- `mod` 宣言を書き忘れる<br>
  ファイルを置いただけでは module にならず、コンパイルの対象にならない (エラーも出ない)。`use` で参照したときに、はじめて「見つからない」というエラーになる
- ファイル名・ディレクトリ名が module 名と違う<br>
  `mod search;` に対して `src/searching.rs` を置いても見つからない (E0583)
- `main.rs` にも `mod search;` と書いてしまう<br>
  次の節の通り、lib 側とは別の module として二重に作られる (エラーにならず、警告 (未使用) だけが増えることがある)
- 同じ型なのに、型が一致しないと言われる<br>
  lib 側と bin 側で、同じファイルを別々に `mod` したときに起こる。型が別物として扱われている

### lib と bin を分ける

#### crate ごとにツリーは別になる

`lib.rs` と `main.rs` は、それぞれが別の crate の root で、別々の木を持つ。

```text
package: my_app
├─ library crate (lib.rs)
│   └─ crate
│       └─ search
└─ binary crate (main.rs)
    └─ crate            ← lib 側の木は含まれない
```

main.rs から lib.rs の module を使うには、`lib.rs` で `pub mod` として公開し、`main.rs` では外部 crate のように `use` する。

```rust
// lib.rs
pub mod search;
```

```rust
// main.rs
use my_app::search::find; // package 名 (my_app) が lib 側の crate 名になる
```

`main.rs` に `mod search;` と書くと、同じ `search.rs` が binary crate 側にも別の module として作られる。lib 側と二重にコンパイルされ、型も別物として扱われる。共有したい module は lib.rs 側だけで宣言する。binary crate だけで使う module なら、`main.rs` に `mod` で宣言してよい。

`src/bin/` に置く binary crate も、それぞれが独立した木を持つ。複数のファイルに分けたい場合は、ディレクトリを作って `main.rs` を root にする。

```text
src/
├─ lib.rs
└─ bin/
    ├─ simple.rs     ← 1ファイルで完結する binary crate (root は simple.rs)
    └─ tool/
        ├─ main.rs   ← binary crate の root
        └─ args.rs   ← main.rs で `mod args;` と宣言した module
```

サードパーティ製の `cargo-modules` を使うと、実際の module ツリーをコマンドで表示できる。

```bash
cargo install cargo-modules
cargo modules structure --lib   # library crate の module ツリーを表示する
```

#### 薄い main.rs にする

バイナリクレートとライブラリクレートを分割する設計にすることで、エントリーポイントの変更が容易になり、結合テストが書きやすくなる。<br>
また、ビルド・コンパイルの高速化が期待でき、汎用的で拡張性の高い設計となる。

ロジックはすべて lib.rs 側に置き、`main.rs` には、引数の受け取りと、エラーの表示だけを書く。

```rust
// src/lib.rs
pub fn run(args: &[String]) -> Result<(), Box<dyn std::error::Error>> {
    // 本体のロジック (ここをテストする)
    Ok(())
}
```

```rust
// src/main.rs
fn main() {
    let args: Vec<String> = std::env::args().collect();
    if let Err(e) = my_app::run(&args) {
        eprintln!("error: {e}");
        std::process::exit(1);
    }
}
```

```rust
// tests/basic.rs (結合テスト。lib を、外部の crate として使う)
#[test]
fn run_succeeds() {
    assert!(my_app::run(&[]).is_ok());
}
```

`tests/` の各ファイルは、利用者と同じ立場で lib を使う crate なので、`pub` な API だけを通してテストできる (公開 API の使い勝手の確認にもなる)。一方で、`main.rs` の `fn main` は、他の crate から呼び出せないので、直接テストできない。ロジックを lib 側に出しておく理由はここにある。

### package 同士を組み合わせる (path 依存)

別の package を `path` で指定すると、その package の library crate を使える。

```text
my_workspace/
├─ my_core/
│   ├─ Cargo.toml
│   └─ src/lib.rs
└─ my_app/
    ├─ Cargo.toml
    └─ src/main.rs
```

```toml
# my_app/Cargo.toml
[dependencies]
my_core = { path = "../my_core" }
```

```rust
// my_app/src/main.rs
use my_core::greet;  // package 名 (my_core) がそのまま crate 名になる
```

package 名に `-` を使った場合、コード上の crate 名では `_` に置き換わる (`my-core` → `my_core`)。<br>
`core`、`std`、`alloc`、`test` は標準ライブラリの crate 名と衝突するため、package 名に使わない。

この形でも組み合わせられるが、package が増えると、依存のバージョンや設定がばらばらになりやすい。それをまとめて管理する仕組みがワークスペース。

### ワークスペース

複数の package を1つのプロジェクトとして管理する仕組み。個々の package は独立したままで、ビルドの成果物や依存のバージョンなどを共有できる。

```text
my_workspace/
├─ Cargo.toml        ← ワークスペースのルート ([workspace] を書く)
├─ Cargo.lock        ← 全メンバーで共有する
├─ target/           ← 全メンバーで共有する
└─ crates/
    ├─ my_core/      ← ライブラリ (ロジック)
    │   ├─ Cargo.toml
    │   └─ src/lib.rs
    ├─ my_cli/       ← バイナリ (コマンドライン)
    │   ├─ Cargo.toml
    │   └─ src/main.rs
    └─ my_server/    ← バイナリ (サーバー)
        ├─ Cargo.toml
        └─ src/main.rs
```

```toml
# ルートの Cargo.toml
[workspace]
resolver = "3"            # 後述
members = ["crates/*"]    # glob で、crates/ 直下の package をすべてメンバーにする
```

ワークスペースに属する package を **メンバー** と呼ぶ。メンバーのディレクトリの中で cargo コマンドを実行すると、cargo が上の階層をたどってルートを見つけ、ワークスペースの一員として動く。

#### 仮想ワークスペースとルート package

ルートの Cargo.toml には2通りの書き方がある。

| 種類 | 書き方 | 特徴 |
| --- | --- | --- |
| 仮想ワークスペース (virtual workspace) | `[workspace]` だけを書く (`[package]` を持たない) | ルート自身は package ではなく、メンバーを束ねるだけ。メンバーが増える規模ではこちらが整理しやすい |
| ルート package 付き | `[package]` と `[workspace]` の両方を書く | ルート自身も package (メインのアプリなど) で、`src/` を持つ |

仮想ワークスペースでは `edition` を決める場所がないため、`resolver` を明示する (後述)。

#### members / exclude / default-members

```toml
[workspace]
resolver = "3"
members = ["crates/*", "tools/xtask"]  # メンバーにする package (glob 可)
exclude = ["crates/experimental"]      # glob に当たっても、メンバーにしない
default-members = ["crates/my_cli"]    # 引数なしのコマンドの対象を絞る
```

- `members` に載せなくても、メンバーから `path` で参照している package は、同じディレクトリ配下にあれば自動的にメンバーになる。
- `default-members` を指定しないと、仮想ワークスペースのルートで実行した `cargo build` は全メンバーが対象になる。ルート package 付きの場合は、ルート package だけが対象になる。
- `cargo new crates/my_util --lib` のように、ワークスペースの内側で新しい package を作ると、`members` に自動で追加される (glob に当たる場合は追加不要)。

#### 共有されるもの・されないもの

| 共有される | 共有されない |
| --- | --- |
| Cargo.lock (依存のバージョンが全メンバーで揃う) | 各メンバーの `[dependencies]` (どの依存を使うかは各自が決める) |
| target ディレクトリ (同じ依存を何度もビルドしない) | 各メンバーの `[package]` (名前やバージョン) |
| `[workspace.*]` で定義したもの | `[features]` |

`[profile.*]`、`[patch]` などは、ルートの Cargo.toml に書いたものだけが有効になる。メンバー側に書いても無視される (警告が出る)。

### 依存関係を一括で管理する

ルートの `[workspace.dependencies]` に依存を定義しておき、メンバーでは `workspace = true` で参照する。これで、依存のバージョンを1か所で管理できる。

```toml
# ルートの Cargo.toml
[workspace.dependencies]
serde = { version = "1", features = ["derive"] }
anyhow = "1"
tokio = { version = "1", features = ["rt-multi-thread", "macros"] }
pretty_assertions = "1"
```

```toml
# crates/my_cli/Cargo.toml (メンバー側)
[dependencies]
serde.workspace = true                          # ルートの定義をそのまま使う
anyhow = { workspace = true }                   # 上と同じ意味の別の書き方
tokio = { workspace = true, features = ["fs"] } # ルートのフィーチャに追加する

[dev-dependencies]
pretty_assertions.workspace = true              # dev-dependencies でも使える
```

メンバー側でできること・できないことは次の通り。

| 書き方 | 可否 | 意味 |
| --- | --- | --- |
| `serde.workspace = true` | ○ | ルートの定義をそのまま使う |
| `features = [...]` を足す | ○ | ルートのフィーチャに追加する (足し算のみ。減らせない) |
| `optional = true` を付ける | ○ | そのメンバーだけ、オプションの依存にする |
| `version = "..."` を書く | × | バージョンはルートで決める (エラー) |
| `default-features = false` | ルートの設定が優先される | `default-features` はルートで決める |

`cargo update` でバージョンを上げるときも、ルートの Cargo.lock がひとつなので、全メンバーがいっしょに更新される。

#### 自作のメンバーも登録する

メンバー同士の `path` の指定も、ルートに集約できる。

```toml
# ルートの Cargo.toml
[workspace.dependencies]
my_core = { path = "crates/my_core", version = "0.1.0" }
```

```toml
# crates/my_cli/Cargo.toml
[dependencies]
my_core.workspace = true
```

`path` はルートからの相対パスで書く。メンバーからの相対パス (`../my_core`) を何度も書かずに済む。`version` を併記しておくと、crates.io に公開するときにも使える (後述)。

### メタデータを共有する

バージョン、エディション、ライセンスなど、全メンバーで同じにしたい `[package]` の項目は、`[workspace.package]` にまとめられる。

```toml
# ルートの Cargo.toml
[workspace.package]
version = "0.1.0"
edition = "2024"
license = "MIT"
repository = "https://github.com/example/my_workspace"
rust-version = "1.85"
```

```toml
# crates/my_core/Cargo.toml
[package]
name = "my_core"        # name は共有できない。メンバーごとに決める
version.workspace = true
edition.workspace = true
license.workspace = true
repository.workspace = true
rust-version.workspace = true
```

共有できるのは、`version`、`edition`、`authors`、`description`、`license`、`repository`、`rust-version`、`documentation`、`homepage`、`readme`、`keywords`、`categories`、`publish`、`exclude`、`include` など。`name` は共有できない。

### リントを共有する

clippy や rustc のリントの設定も、`[workspace.lints]` にまとめて、メンバーで取り込める。

```toml
# ルートの Cargo.toml
[workspace.lints.rust]
unsafe_code = "forbid"

[workspace.lints.clippy]
unwrap_used = "warn"
```

```toml
# 各メンバーの Cargo.toml
[lints]
workspace = true
```

メンバーごとに `[lints]` を書かない限り、`[workspace.lints]` は自動では適用されない。各メンバーに `workspace = true` が必要になる。

### プロファイル (ビルド設定)

`[profile.release]` などは、ルートの Cargo.toml にだけ書く。全メンバーに同じ設定が適用される。

```toml
# ルートの Cargo.toml
[profile.release]
lto = true           # リンク時最適化。ビルドは遅くなるが、実行ファイルは速く小さくなる
codegen-units = 1
strip = true         # シンボル情報を取り除く
```

特定の依存だけ設定を変える `[profile.dev.package.クレート名]` も、ルートに書く。

### ワークスペースでの cargo コマンド

| コマンド | 説明 |
| --- | --- |
| `cargo build --workspace` | 全メンバーをビルドする (旧 `--all`) |
| `cargo build -p my_cli`<br>`cargo build --package my_cli` | 指定した package (とその依存) だけをビルドする |
| `cargo run -p my_cli` | 指定した package のバイナリを実行する |
| `cargo test --workspace` | 全メンバーのテストを実行する |
| `cargo test --workspace --exclude my_server` | 指定した package を除いて実行する |
| `cargo test -p my_core` | 指定した package のテストだけを実行する |
| `cargo clippy --workspace --all-targets` | 全メンバーを、テストなども含めて静的解析する |
| `cargo fmt --all` | 全メンバーのコードを整形する |
| `cargo add serde -p my_cli` | 指定した package に依存を追加する |
| `cargo tree -p my_cli` | 指定した package の依存関係を表示する |
| `cargo tree -d` | 複数のバージョンが混在している依存を表示する |
| `cargo new crates/my_util --lib` | 新しいメンバーを追加する |

仮想ワークスペースのルートで、`-p` なしで `cargo run` を実行すると、バイナリが複数あるため、どれを実行するか決まらずエラーになる。`-p` や `--bin` で指定するか、メンバーのディレクトリの中で実行する。

### フィーチャの統合

ワークスペースの中で、同じ依存を複数のメンバーが使っていて、それぞれが別のフィーチャを要求しているときは、同時にビルドされると、フィーチャが合算 (統合) された状態で1回だけビルドされる。

```text
my_cli    → tokio (features = ["fs"])
my_server → tokio (features = ["net"])

cargo build --workspace → tokio は fs と net の両方が有効
cargo build -p my_cli   → tokio は fs だけが有効
```

このため、ビルド対象 (`--workspace` や `-p`) によって、依存のフィーチャが変わることがある。「ワークスペース全体のビルドでは通るのに、単体では必要なフィーチャが足りずにエラーになる」といった問題は、フィーチャが他のメンバーの分に頼っていることが原因。<br>
各メンバーで、自分が使うフィーチャは自分の Cargo.toml に書く。

`resolver` は、この統合の方法を決める設定。`"2"` 以降では、ターゲット別の依存、ビルドスクリプトや proc-macro の依存、dev-dependencies の分が、通常の依存のフィーチャに混ざらない。

| `resolver` | 備考 |
| --- | --- |
| `"1"` | 旧来の方式。edition 2018 以前の既定 |
| `"2"` | 上記の分離を行う。edition 2021 の既定 |
| `"3"` | `"2"` に加えて、`rust-version` を考慮して依存のバージョンを選ぶ (Rust 1.84〜)。edition 2024 の既定 |

仮想ワークスペースには edition がないので、`resolver` を明示する。

### 公開 (publish)

package は、crates.io に公開して、誰でも `cargo add` で使えるようにできる (公開できるのは library crate を持つ package が基本だが、binary も `cargo install` 用に公開できる)。

#### 手順

1. crates.io のアカウントでトークンを作り、`cargo login` で設定する
2. Cargo.toml に、`description` と `license` (または `license-file`) を書く。`repository` や `readme` も書いておくと、crates.io のページに表示される
3. `cargo package --list` で、パッケージに含まれるファイルを確認する (不要なファイルは `exclude`、必要なものだけにしたいときは `include` で指定する)
4. `cargo publish --dry-run` で、事前に確認する (実際に公開はされない)
5. `cargo publish` で公開する

#### 公開のルール

- パッケージ名は、早い者勝ちで、あとから他人に使われることはない
- 公開したバージョンは、削除できない。間違えて公開したときは、`cargo yank --version 0.1.0` で、新しく依存に加えられなくなる (すでに Cargo.lock に入っている利用者のビルドは壊れない)。`--undo` で取り消せる
- 公開すると、docs.rs が自動でドキュメントを生成する。`///` のドキュメントコメントが、そのままドキュメントになる
- `pub` な要素は、利用者との約束になる。`pub` な関数のシグネチャを変えると、SemVer 上は破壊的変更となり、「主」のバージョンを上げる (`0.x` では「副」を上げる)

#### ワークスペースのメンバーを公開する

ワークスペースのメンバーは、それぞれが独立した package として、crates.io に公開できる。

- 公開しないメンバー (アプリ本体、内部ツールなど) には、`publish = false` を付けておくと、間違って公開することを防げる。
- `path` だけで指定した依存は、公開できない。公開するメンバーが依存する自作のクレートは、`version` も併記する (公開時は `path` が取り除かれ、`version` で参照される)。
- 依存される側を先に公開する必要がある。`cargo publish -p my_core` のように、1つずつ公開する。1.90 以降は `cargo publish --workspace` で、依存の順にまとめて公開できる。
- `cargo publish --dry-run -p my_core` で、事前に確認できる。

### 分割の指針

| 目的 | 向いている構成 |
| --- | --- |
| 同じ package の中で、実行ファイルを複数作りたい | `src/bin/` に複数の `.rs` を置く (依存・バージョンは共通) |
| ロジックを使い回したい、依存やビルドを分けたい、公開する単位を分けたい | ワークスペースにして package を分ける |

- メンバー同士の依存は一方向にする。循環する依存 (`a` が `b` に依存し、`b` が `a` に依存する) は、cargo がエラーにする。
- 共通のロジックは library crate にして、`main.rs` だけを持つ薄い binary crate から使う構成にすると、見通しが良く、テストもしやすい (前述の「lib と bin を分ける」)。
- 細かく分けすぎると、設定や公開の手間が増える。まずは「ロジックの library」と「入口の binary」の2つから始めて、必要になったら分ける。

### まとめ

#### 名前は、どこで決まるか

| コード上の名前 | 決まる場所 |
| --- | --- |
| package 名 | Cargo.toml の `[package]` の `name` |
| library crate 名 | package 名 (`-` は `_`)。`[lib]` の `name` で変更できる |
| binary crate 名 | `main.rs` なら package 名、`src/bin/foo.rs` なら `foo`。`[[bin]]` の `name` で変更できる |
| 依存 crate 名 | `[dependencies]` に書いた名前 (`package = "..."` で別名にできる) |
| module 名 | `mod` に書いた名前 |
| 要素の公開範囲 | `pub` (と `pub(crate)` など) |

#### どこに何を書くか

| やりたいこと | 書く場所 |
| --- | --- |
| 依存を追加する | Cargo.toml の `[dependencies]` (`cargo add`) |
| 他のファイルのコードを、この crate に取り込む | 親の module で `mod x;` (1回だけ) |
| 長いパスを短くする | `use` (使う場所ごとに) |
| 外の crate から使えるようにする | root から `pub mod` でつなぎ、`pub` を付ける |
| 内部の構造を隠して、使いやすい名前で見せる | `pub use` で再公開する |
| 機能を ON / OFF できるようにする | `[features]` と `#[cfg(feature = "...")]` |
| 複数の package のバージョンや設定を揃える | ワークスペース (`[workspace.*]`) |

#### 迷ったときの確認

- `mod` を宣言したか。宣言した module のファイルは、規則通りの場所にあるか
- 外から使うものに、途中の module を含めて、`pub` が付いているか
- 同じ crate の中なのか、別の crate なのか (別なら、`crate::` ではなく crate 名から始まる)
- `main.rs` に、lib と同じ `mod` を書いていないか
- 依存を、Cargo.toml に追加したか。必要なフィーチャは有効か

---

## 制御フロー <a id="control-flow" data-name="制御フロー"></a>

### 式と文

Rust は **式指向** の言語で、`if` や `match`、`loop`、ブロック `{ }` は、文ではなく **式** であり、値を返す。<br>
他言語の三項演算子 (`条件 ? A : B`) に相当する構文はなく、代わりに `if` 式を使う。

| 種類 | 説明 | 例 |
| --- | --- | --- |
| 式 (expression) | 評価されて値になる | `1 + 2`、`foo()`、`if ... { } else { }`、`match ...`、`{ ... }` |
| 文 (statement) | 値を返さない。末尾に `;` が付く | `let x = 5;`、式の末尾に `;` を付けたもの |

```rust
let n = 7;

// 三項演算子の代わりに if 式を使う
let kind = if n % 2 == 0 { "偶数" } else { "奇数" };

// match も式なので、値を束縛できる
let label = match n {
    0 => "ゼロ",
    1..=9 => "1桁",
    _ => "2桁以上",
};

// ブロックも式で、最後の式 (; なし) がブロックの値になる
let y = {
    let a = 3;
    a * a // ; を付けない
};

// loop も式で、break で値を返せる
let found = loop {
    break 42;
};
```

- **セミコロンの有無で値が変わる**: ブロックの最後の式に `;` を付けると文になり、ブロックの値は `()` (ユニット型) になる。関数の戻り値が意図せず `()` になるエラーの原因として多い。
- **値を使うなら、すべての分岐の型を揃える**: `if` や `match` の結果を変数に束縛する場合は、各ブランチの型が同じで、`if` には `else` が必要になる。
- **値を使わないなら文として書いてよい**: `println!` だけを呼ぶ `if` や `match` は、値が `()` になるだけで問題ない。
- `return`、`break`、`continue`、`panic!` は、型が `!` (never 型) で、どの型にも合わせられる。そのため、分岐の一部で処理を抜けても型の不一致にならない。
- `for` と `while` も式だが、値は常に `()`。値を持って抜けられるのは `loop` の `break 値;` だけ。

```rust
let n: i32 = match s.parse() {
    Ok(v) => v,
    Err(_) => return, // never 型なので、i32 の分岐と並べられる
};
```

<pre><code class="tips">Rust に三項演算子がないのは、if が式であれば同じことを書けるため。
複雑な条件は、一行にまとめずに match や let else に分けた方が読みやすい。</code></pre>

### match

match は、値のパターンで識別して、中身を取り出しながら分岐し、しかも漏れがないか確認できる仕組み。<br>
上から順に評価されて、最初にマッチしたアームが選ばれるため、より具体的なものを先、より包括的なものを後に書く。

if let は match の糖衣構文であり、構造は等価である。

```rust
let age = 15;

match age {
    0 => println!("新生児です"),
    1 | 2 => println!("乳幼児です"),   // 1 または 2
    3..=12 => println!("子供です"),    // 3から12(12を含む)
    13..=19 => println!("ティーンエイジャーです"),
    _ => println!("大人です"),         // その他すべて
}
```

アームのコードが短い場合、波括弧 {} は使用しない。<br>
複数行のコードがある場合は波括弧で囲い、カンマ(,)は省略する。

```rust
fn value_in_cents(coin: Coin) -> u8 {
    match coin {
        Coin::Penny => {
            println!("Lucky penny!");
            1
        }
        Coin::Nickel => 5,
        Coin::Dime => 10,
        Coin::Quarter => 25,
    }
}
```

#### match は式

match 全体が値になるため、`let` の右辺に書いたり、関数の最後に書いて戻り値にしたりできる (上の `value_in_cents` も、最後の式として値を返している)。<br>
すべてのアームの型は同じにそろえる。

```rust
let n = 5;

let size = match n {
    0 => "なし",
    1..=3 => "少ない",
    _ => "多い",
}; // ここは let 文なので ; が必要

println!("{size}");
```

アームが値を返さない場合 (`println!` など) は、全体の値が `()` になる。上の `age` の例は、値を使わず文として書いた match になる。

#### 変数束縛

値を束縛して取り出す。ワイルドカード(_) と同様、すべての値にマッチする。

```rust
match x {
    n => println!("{n}"),
}
```

#### ワイルドカード

すべての値にマッチするが、値を使わない。

```rust
if let _ = value {
    println!("必ず実行");
}
```

`if let _ = value` は常にマッチするため、コンパイラに警告される (説明用の例)。通常は `match` の最後の `_ =>` として使う。

#### リテラル

値そのものを比較する。

```rust
// 整数
match n {
    0 => {}
    1 => {}
    100 => {}
    _ => {}
}

// bool
match flag {
    true => {}
    false => {}
}

// 文字
match c {
    'a' => {}
    _ => {}
}
```

#### OR 条件

```rust
match x {
    1 | 2 | 3 => println!("small"),
    _ => {}
}

// 文字もOK
match c {
    'a' | 'e' | 'i' | 'o' | 'u' => {}
    _ => {}
}
```

#### AND 条件

```rust
match (a, b) {
    (Some(x), Ok(y))  => println!("両方成功: {x}, {y}"),
    (Some(x), Err(e)) => println!("bだけ失敗: {e}"),
    (None, _)         => println!("aが失敗"),
}
```

#### 範囲

```rust
match x {
    1..=5 => {}
    _ => {}
}

// 文字もOK
match c {
    'a'..='z' => {}
    _ => {}
}
```

#### タプル

```rust
match point {
    (0, 0) => {}
    (x, y) => {}
}

// 一部無視
match point {
    (0, _) => {}
    (_, 0) => {}
    _ => {}
}
```

#### 構造体

```rust
struct Point {
    x: i32,
    y: i32,
}

match p {
    Point { x, y } => {}
}
```

```rust
// 名前を変更
match p {
    Point { x: a, y: b } => {}
}

// 一部を取得
match p {
    Point { x, .. } => {}
}
```

#### タプル構造体

```rust
struct Color(u8, u8, u8);

match c {
    Color(r, g, b) => {}
}
```

#### enum

```rust
enum Message {
    Quit,
    Move(i32, i32),
    Write(String),
}

match msg {
    Message::Quit => {}
    Message::Move(x, y) => {}
    Message::Write(s) => {}
}
```

#### ネスト

```rust
match value {
    Some((0, _)) => {}
    Some((x, y)) => {}
    None => {}
}
// Some(Ok(x)) なども可能
```

#### Some

```rust
match value {
    Some(x) => {
        println!("{x}");
    }
    None => {
        println!("None.");
    }
}
```

#### Ok / Err

```rust
match result {
    Ok(v) => {}
    Err(e) => {}
}
```

#### @バインディング

値を束縛しつつ、中身を判定。

```rust
match x {
    n @ 1..=5 => println!("{n}"),
    _ => {}
}

// enum
match msg {
    Message::Move(x @ 0..=100, y) => {}
    _ => {}
}
```

```rust
match slice {
    [head, tail @ ..] => {
        // head : 先頭の1要素
        // tail : 残りの要素全体 (スライス)
    }
    _ => {} // 空のスライス (要素数 0) の場合
}
```

#### ref

所有権を奪わない。

こちらが一般的な書き方。

```rust
match &option {
    Some(s) => {}
    None => {}
}
```

この書き方もある。

```rust
match option {
    Some(ref s) => {
        println!("{s}");
    }
    None => {}
}
```

#### ref mut

可変借用。

こちらが一般的な書き方。

```rust
match &mut option {
    Some(s) => {}
    None => {}
}
```

この書き方もある。

```rust
match option {
    Some(ref mut s) => {
        s.push_str("!");
    }
    None => {}
}
```

<pre><code class="tips">ref / ref mut は、参照に対してマッチする書き方 (match &option) で代用できるため、現在はほとんど使われない。</code></pre>

#### &

参照はがし。

```rust
let x = &5;

match x {
    &n => println!("{n}")
}
```

#### &mut

```rust
match x {
    &mut n => {}
}
```

#### スライス

```rust
match slice {
    [] => {} // 要素数が0
    [x] => {} // 要素数が1
    [x, y] => {} // 要素数が2
    _ => {} // それ以外 (要素数が3以上)
}
```

#### 可変長スライス

```rust
// 先頭の要素を取り出す
match slice {
    [first, ..] => {}
    [] => {}
}

// 先頭と末尾の要素を取り出す (要素が2つ以上の場合)
match slice {
    [first, .., last] => {}
    _ => {}
}
```

#### 配列

```rust
match arr {
    [1, 2, 3] => {}
    [a, b, c] => {}
}

if let [1, .., 5] = numbers {
    println!("1で始まって5で終わる配列です");
}
```

#### ガード if

追加条件を書ける。

```rust
match x {
    n if n > 10 => {}
    _ => {}
}

// enum
match msg {
    Message::Move(x, y) if x == y => {}
    _ => {}
}
```

---

### if

```rust
for i in 1..16 {
    if (i % 3 == 0) && (i % 5 == 0) {
        println!("FizzBuzz");
    } else if i % 3 == 0 { // 条件式を () で囲む必要はない
        println!("Fizz");
    } else if i % 5 == 0 {
        println!("Buzz");
    } else {
        println!("{}", i);
    }
}
```

#### 戻り値を持つ if

if は式なので、let の右辺に持ってきて、値を返して束縛することができる。<br>
Rust には三項演算子 (`条件 ? A : B`) がないので、これが同じ役割になる。

```rust
let number = if condition { 5 } else { 6 };
// 他言語の  number = condition ? 5 : 6;  に相当
```

各ブランチの最後の式 (`;` なし) が値になり、型は同じにそろえる必要がある。値を使う場合は `else` も必須。

```rust
// let a = if flag { 1 } else { "one" }; // error: ブランチの型が違う
// let b = if flag { 1 };                // error: else がなく、値が () になる

let c = if flag {
    let base = 10;   // ブランチの中で文を書いてもよい
    base * 2         // 最後の式が値になる
} else {
    0
};
```

引数や戻り値の位置にも、そのまま書ける。

```rust
println!("{}", if n > 0 { "正" } else { "0以下" });

fn abs(n: i32) -> i32 {
    if n < 0 { -n } else { n } // 関数の最後の式として値を返す
}
```

`if let` も式なので、同様に値を返せる (次節)。

### if let

<span class="code-like">if let</span> は <span class="code-like">match</span> の糖衣構文で、<span class="code-like">match</span> と同じパターンが使える。

特定のパターンだった場合にのみ処理する時に有効。

```rust
// Noneの場合は何もしない
if let Some(i) = some_value {
    println!("値は {} です", i);
}
```

else で包括的な処理も書けるが、アームが増えたら match が自然。

```rust
if let Some(i) = some_value {
    println!("値は {} です", i);
} else {
    println!("Noneでした");
}
```

if let も式なので、値を返して束縛できる (`else` が必要)。

```rust
let n = if let Some(i) = some_value { i } else { 0 };
```

### let チェーン

複数のパターンや条件がすべて成立した場合にだけ処理する (Rust 2024 エディション、Rust 1.88 以降で使用可能)。

```rust
if let Some(x) = a
    && let Ok(y) = b
{
    println!("{x}, {y}");
}
```

### while let

パターンにマッチし続ける限りループする。

```rust
let mut stack = vec![1, 2, 3];

// pop()はOptionを返す。Someである限りループを回す
while let Some(top) = stack.pop() {
    println!("取り出した値: {}", top);
}
```

### let else(ガード構文)

Rust 1.65 で追加された機能で、パターンに一致すれば変数を取り出し、一致しなければ else ブロックを実行する。<br>
else ブロックでは、return、break、continue、panic! などで必ずスコープを抜ける必要がある (後続の処理に進んではいけない)。

```rust
fn get_user_id(id_str: &str) -> i32 {
    // Okなら id を取り出す。Errなら関数の外に抜ける(panicさせる例)
    let Ok(id) = id_str.parse::<i32>() else {
        panic!("IDは数字である必要があります: {}", id_str);
    };
    // ここで id (i32型) が直接使える
    id * 10
}
```

条件を満たさないものを次々と弾いていくガード節を使うことで、過度なネストを防げる。

```rust
fn process_input(input: Option<&str>) {
    // 1. 文字列が入っていなければ終了
    let Some(s) = input else { return; };

    // 2. 数値として解析できなければ終了
    let Ok(n) = s.parse::<i32>() else { return; };

    // 3. 0以下なら終了
    if n <= 0 { return; }

    // ネストがなく、変数 s や n がこのスコープで直接使える
    println!("有効な数値です: {}", n);
}
```

### for

```rust
for _i in 0..10 { // 0から9まで
    println!("hello");
}
```

```rust
for _i in 0..=10 { // 0から10まで
    println!("hello");
}
```

#### 逆順

```rust
for num in (1..4).rev() {
    println!("{num}"); // 3 2 1
}
```

#### イテレータの要素を順番に取り出す

```rust
let a = [10, 20, 30, 40, 50];

for elm in a {
    println!("the value is: {elm}");
}
```

| メソッド | 動作 |
| --- | --- |
| `iter()` | 要素を借用する |
| `into_iter()` | 要素をムーブする |
| `iter_mut()` | 要素を可変借用する |

<pre><code class="tips">for 文は IntoIterator の into_iter() を呼ぶため、コレクションをそのまま渡すと所有権がムーブされる。
参照 (&amp;v や &amp;mut v) を渡せば借用になる。</code></pre>

#### 使用例

```rust
fn main() {
    let mut names = vec!["Bob", "Frank", "Ferris"];

    for name in names.iter_mut() {
        *name = match name {
            &mut "Ferris" => "There is a rustacean among us!",
            _ => "Hello",
        }
    }

    println!("names: {:?}", names);
}
```

### while

条件が true の間ブロック内を繰り返す。

```rust
let mut number = 3;

while number != 0 {
    println!("{number}!");

    number -= 1;
}

// 発射！
println!("LIFTOFF!!!");
```

### loop

無限ループをする場合は while true ではなく loop を使用する。

```rust
fn main() {
    loop {
        println!("again!");
    }
}
```

#### break

ループを抜けるには break を使う。<br>
break は値を返すこともできる (loop は式で、`break` に渡した値がループ全体の値になる。<a href="#control-flow">式と文</a> も参照)。

```rust
let mut counter = 0;

let result = loop {
    counter += 1;

    if counter == 10 {
        break counter * 2;
    }
};

println!("The result is {result}");
```

#### continue

continue は、以降の処理を飛ばして、ループの次の反復に進む。

#### ネストとラベル

ネストしたループを回している時に外側のループを `break`、または `continue` したい場合は `'label` を用いてラベルを付け、break/continue にそのラベルを渡す。

```rust
fn main() {
    'outer: loop {
        println!("Entered the outer loop");
        loop {
            println!("Entered the inner loop");
            // これは内側のループのみを中断
            // break;
            // こちらは外側を中断
            break 'outer;
        }
        println!("This point will never be reached");
    }
    println!("Exited the outer loop");
}
```

#### ラベル付きブロック

Rust 1.65 以降は、ループ以外のブロックにもラベルを付けて、`break` で値を返しながら途中で抜けられる。

```rust
let found = 'search: {
    for x in [1, 2, 3] {
        if x == 2 {
            break 'search Some(x); // ブロックを抜けて、その値がブロックの値になる
        }
    }
    None
};
```

---

## range <a id="range" data-name="range"></a>

range は範囲を表す式で、イテレータとして使える (Python の range() に近い)。

| 書き方 | 意味 |
| --- | --- |
| `1..5` | 1以上、5未満 |
| `1..=5` | 1以上、5以下 |
| `..5` | 5未満 |
| `..=5` | 5以下 |
| `1..` | 1以上 |
| `..` | 全範囲 |
| `'a'..='z'` | 小文字のアルファベット |
| `'A'..='Z'` | 大文字のアルファベット |
| `'0'..='9'` | 数字 (char) |

### if 文で範囲チェック

```rust
let score = 85;

// score が 80 から 100 の間 (100を含む) にあるか判定
if (80..=100).contains(&score) {
    println!("優秀な成績です！");
}

// または matches! マクロを使うパターン
if matches!(score, 80..=100) {
    println!("優秀な成績です！");
}
```

### match 文での条件分岐

```rust
let age: u32 = 18;

match age {
    0..=12 => println!("子供料金です"),
    13..=19 => println!("中人・学生料金です"),
    20..=64 => println!("大人料金です"),
    65.. => println!("シニア料金です"), // 65以上すべて
}
```

### range はイテレータ

イテレータであるためこういった操作もできる。

```rust
// 0から始まる無限のループから、最初の5つだけ取り出す (0, 1, 2, 3, 4)
for i in (0..).take(5) {
    println!("{}", i);
}

// 3, 2, 1, 0 とカウントダウンする
for i in (0..=3).rev() {
    println!("{}!", i);
}

// 0から始まる偶数だけを列挙 (0, 2, 4, 6, 8)
for i in (0..10).step_by(2) {
    println!("{}", i);
}
```

---

## 関数 / メソッド <a id="function" data-name="関数 / メソッド"></a>

### 構文

```rust
fn func([argument...]) -> return_value {
    // 処理内容
    return_value // セミコロンを付けなければ戻り値となる
}
```

### メソッド

メソッドは impl ブロックの中に定義する。

```rust
#[derive(Debug)]
struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    fn area(&self) -> u32 { // インスタンスに関連づくため、第1引数に &self を取る
        self.width * self.height
    }
}
```

メソッドを呼び出す場合は、`インスタンス.関数名()`と記述する。

```rust
let rect = Rectangle {
    width: 25,
    height: 10,
};
println!("{}", rect.area()); // 250
```

<pre><code class="tips">// 明示的に所有権を表す書き方
impl MyStruct {
    fn by_ref(&self) { }
    fn by_mut(&mut self) { }
}

let mut obj = MyStruct;

// ドット演算子の場合
obj.by_ref();
obj.by_mut();

// 型名::メソッド名 の形式では、インスタンスを第1引数として渡す
MyStruct::by_ref(&obj);       // & を明示的に付ける必要がある
MyStruct::by_mut(&mut obj);   // &mut を明示的に付ける必要がある</code></pre>

### 関連関数

self を第1引数に持たない関数は、メソッドではなく関連関数と呼ぶ (他言語の静的メソッドに相当)。<br>
関連関数は、構造体の新規インスタンスを返すコンストラクタとしてよく使われる (`new` や `with_*` などの命名は <a href="#naming">関数の命名</a> を参照)。

```rust
impl Rectangle {
    fn square(size: u32) -> Self { // selfを取らない
        Self {
            width: size,
            height: size,
        }
    }
}
```

この関数を呼び出すには、`構造体名::関数名()`と記述する。

```rust
Rectangle::square(3);
```

### 高階関数

関数やクロージャを引数として受け取る関数。<br>
以下はイテレータ (後述) の主なメソッド。<br>
`map` や `filter` のようにクロージャを受け取るものが高階関数にあたる (`enumerate` や `collect` など、クロージャを取らないものも併せて載せている)。

| メソッド | 役割 |
| --- | --- |
| `map` | 各要素を変換 |
| `filter` | 条件に合う要素だけ残す |
| `filter_map` | 変換 + 不要なものを除外 |
| `fold` | 全要素を1つにまとめる |
| `flat_map` | 変換して平坦化 |
| `reduce` | 要素同士をまとめる |
| `for_each` | 各要素に処理を行う |
| `find` | 条件に合う最初の要素を探す |
| `any` | 1つでも条件を満たすか |
| `all` | すべての要素が条件を満たすか |
| `position` | 条件に合う要素の位置を探す |
| `enumerate` | `(index, value)` にする |
| `zip` | 2つの Iterator を組み合わせる |
| `take` | 先頭から N 個だけ |
| `skip` | 先頭 N 個を飛ばす |
| `collect` | Iterator をコレクションにする |

#### map

すべての要素を変換する。

```rust
let nums = vec![1, 2, 3, 4];

let result: Vec<_> = nums
    .iter()
    .map(|x| x * 2)
    .collect();
    // [2, 4, 6, 8]
```

#### filter

条件で絞り込む。クロージャが bool を返すのがポイント。

```rust
let nums = vec![1, 2, 3, 4, 5, 6];

let result: Vec<_> = nums
    .iter()
    .filter(|x| **x % 2 == 0)
    .collect();
    // [2, 4, 6]
```

#### filter_map

要素の変換 (map) と不要な要素の除外 (filter) を同時に行う。<br>
クロージャが Some(value) を返した要素を残して None を返した要素を無視する。<br>
クロージャのほか、`FnMut(Self::Item) -> Option<B>` として呼び出せるものであれば、通常の関数も渡せる。

```rust
fn main() {
    let data = vec!["1", "apple", "3", "orange", "5"];

    let numbers: Vec<i32> = data
        .into_iter()
        .filter_map(|s| s.parse::<i32>().ok()) // ok() で Result から Option に変換
        .collect();
        // [1, 3, 5]
}
```

#### fold

集約する (JavaScript の reduce と同じ)。

```rust
let nums = vec![1, 2, 3, 4];

let sum = nums
    .iter()
    .fold(0, |acc, x| acc + x);

println!("{}", sum);
// 10
```

```text
acc = 0

0 + 1 → 1
1 + 2 → 3
3 + 3 → 6
6 + 4 → 10
```

#### for_each

各要素に処理を行う。<br>
値を変換するのではなく、副作用を起こすのが目的であるため map とは役割が違う。

```rust
let nums = vec![1, 2, 3];

nums.iter().for_each(|x| {
    println!("{}", x);
});
```

#### find

条件を満たす最初の要素を `Option` で返す。

```rust
let nums = vec![1, 3, 5, 8, 10];

let result = nums.iter().find(|x| **x % 2 == 0);

println!("{:?}", result);
// Some(8)
```

#### any / all

##### any

ひとつでも条件を満たすか。

```rust
let nums = vec![1, 3, 5, 8];

let result = nums.iter().any(|x| *x % 2 == 0);
// true
```

##### all

すべて条件を満たすか。

```rust
let nums = vec![2, 4, 6, 8];

let result = nums.iter().all(|x| *x % 2 == 0);
// true
```

#### enumerate

要素にインデックスを付ける。

```rust
let names = vec!["Alice", "Bob", "Carol"];

for (i, name) in names.iter().enumerate() {
    println!("{}: {}", i, name);
}
// 0: Alice
// 1: Bob
// 2: Carol
```

#### zip

2つの Iterator を組み合わせる。

```rust
let names = vec!["Alice", "Bob", "Carol"];
let ages = vec![20, 30, 40];

let result: Vec<_> = names
    .iter()
    .zip(ages.iter())
    .collect();
```

この場合、各要素は参照のタプル `(&&str, &i32)` になる。

#### flat_map

map した結果 (イテレータ) を平坦化する。

```rust
let nums = vec![1, 2, 3];

let result: Vec<_> = nums
    .iter()
    .flat_map(|x| 0..*x)
    .collect();
    // [0, 0, 1, 0, 1, 2]
```

```text
// 普通の map だとこうなる (イテレータのイテレータになる)
[[0], [0, 1], [0, 1, 2]]
```

### アダプタと消費メソッド

イテレータアダプタは、新しいイテレータを返すメソッド。<br>
遅延評価 (lazy) のため、`collect()` などで消費するまで処理は行われず、要素が1つずつチェーンを通って評価される。

```rust
v.iter()
    .filter(|x| *x % 2 == 0)
    .map(|x| x * 2)
    .collect::<Vec<_>>(); // ここで消費されて初めて処理が走る
```

| 種類 | 主なメソッド |
| --- | --- |
| アダプタ (新しいイテレータを返す。遅延評価) | `map`, `filter`, `filter_map`, `flat_map`, `flatten`, `enumerate`, `zip`, `chain`, `take`, `skip`, `take_while`, `skip_while`, `step_by`, `rev`, `cloned`, `copied`, `peekable`, `inspect` |
| 消費メソッド (イテレータを使い切って値を返す) | `collect`, `sum`, `product`, `count`, `fold`, `for_each`, `min`, `max`, `last`, `find`, `position`, `any`, `all`, `partition`, `unzip` |

```rust
// 条件を満たす間だけ / 満たさない間は読み飛ばす
let v: Vec<_> = (1..=10).skip_while(|n| *n < 3).take_while(|n| *n <= 6).collect(); // [3, 4, 5, 6]

// 条件で2つのコレクションに振り分ける
let (even, odd): (Vec<i32>, Vec<i32>) = (1..=6).partition(|n| n % 2 == 0);
// even = [2, 4, 6], odd = [1, 3, 5]
```

<pre><code class="tips">min() / max() は空のイテレータだと None を返すため Option になる。
f64 は Ord を実装しないので min() / max() が使えない。
max_by(|a, b| a.total_cmp(b)) などを使う。</code></pre>

#### filter

値を選別する。

```rust
.filter(|x| 条件)
// FnMut(&T) -> bool
```

#### map

値を変換する。

```rust
.map(|x| 新しい値)
// FnMut(T) -> U
```

#### for_each

イテレータを消費して、各要素に処理を行う (アダプタではない)。

```rust
iter.for_each(|x| println!("{}", x));
```

#### sum

要素の合計を返す (イテレータを消費する)。型注釈が必要。

```rust
let sum: i32 = v.iter().sum();
```

#### collect

collect で Iterator をコレクションに変換する (collect はアダプタではなく、イテレータを消費する)。

```rust
let v: Vec<_> = iter.collect();
```

---

## 関数の命名 <a id="naming" data-name="関数の命名"></a>

Rust の標準ライブラリは、名前の接頭辞・接尾辞に意味を持たせている。<br>
自作の関数も同じ規則に揃えると、名前を見ただけで「所有権を奪うか」「失敗するか」「コストは重いか」が伝わる。<br>
基になっているのは公式の [Rust API Guidelines](https://rust-lang.github.io/api-guidelines/naming.html) で、`clippy` が一部を自動で検査してくれる。

`to_*` / `into_*` / `as_*` と所有権の関係は、<a href="#ownership">所有権</a> の「所有権を軸にしたメソッドの命名規則」を参照。

### 大文字・小文字

| 対象 | 規則 | 例 |
| --- | --- | --- |
| 関数・メソッド・変数・モジュール・クレート | `snake_case` | `read_to_string` |
| 型・トレイト・enum のバリアント | `UpperCamelCase` | `HashMap`, `Iterator` |
| 定数・static | `SCREAMING_SNAKE_CASE` | `MAX_SIZE` |
| 型パラメータ | 大文字1文字、または短い CamelCase | `T`, `E`, `K`, `V` |

略語は1語として扱う (`Uuid`, `Stdin`。`UUID` や `StdIn` にはしない)。

### コンストラクタ

| 名前 | 意味 | 例 |
| --- | --- | --- |
| `new` | 主たるコンストラクタ。`Self` を返す | `Vec::new`, `String::new` |
| `with_*` | 特定の設定や値を指定して構築する | `Vec::with_capacity`, `HashMap::with_hasher` |
| `from_*` | 別の表現から変換して構築する (`self` を取らない関連関数) | `String::from_utf8`, `u32::from_str_radix` |
| `default` | `Default` トレイトによる既定値 | `Config::default()` |
| `open` / `create` / `connect` | I/O を伴い、失敗しうる取得は `new` ではなく動詞にする | `File::open`, `TcpStream::connect` |
| `parse` | 文字列から解析する (`FromStr` と対) | `Url::parse`, `"5".parse::<i32>()` |

- `new` は「初期化するだけで、重い処理や副作用を持たない」ことが期待される。
- 引数なしの `new()` を作ったら `Default` も実装する (clippy の `new_without_default` が指摘する)。
- 検証に失敗しうるときは `Option` や `Result` を返す (`NonZeroU32::new(0)` は `None`)。
- 検査を省く `unsafe` 版は `*_unchecked` (`String::from_utf8_unchecked`)。

### ビルダー (builder / build)

設定項目が多いときのパターン。`Foo::builder()` が `FooBuilder` を返し、`build()` で `Foo` を組み立てる。

```rust
struct Server { host: String, port: u16 }
struct ServerBuilder { host: String, port: u16 }

impl Server {
    fn builder() -> ServerBuilder {
        ServerBuilder { host: "localhost".into(), port: 8080 }
    }
}

impl ServerBuilder {
    // 設定メソッドは接頭辞を付けず、項目名だけにするのが標準ライブラリの流儀
    fn host(mut self, host: &str) -> Self { self.host = host.into(); self }
    fn port(mut self, port: u16) -> Self { self.port = port; self }
    fn build(self) -> Server { Server { host: self.host, port: self.port } }
}

let server = Server::builder().host("0.0.0.0").port(3000).build();
```

| 名前 | 役割 |
| --- | --- |
| `builder()` | ビルダーを返す関連関数 |
| 項目名 (`host`, `port`) | 設定して `Self` (または `&mut Self`) を返す。`with_host` と書くクレートもある |
| `build()` | 目的の型を組み立てる。検証が必要なら `Result<Foo, E>` を返す |
| `spawn` / `open` / `output` | 組み立てと実行を兼ねる終端メソッドは、操作の名前にする (`OpenOptions::open`, `Command::spawn`) |
| `finish()` | 状態を持つ処理を締めくくる (`Hasher::finish`, `DebugStruct::finish`) |

<pre><code class="tips">設定メソッドの形は2通りある。
- self を消費して Self を返す (consuming): チェーンの途中で所有権が移る。build(self) で中身をムーブしたいときに向く。
- &amp;mut self を取って &amp;mut Self を返す (non-consuming): 変数に持ち回って条件付きで設定を足せる (Command::arg など)。
API Guidelines では、終端メソッドが &amp;self で済むなら non-consuming が推奨される。</code></pre>

### 取り出し・置換 (take / replace / swap)

| 名前 | 動作 | 例 |
| --- | --- | --- |
| `take` | 値を取り出し、元の場所に「空」を残す | `Option::take` (`None` を残す), `Cell::take` |
| `mem::take` | `Default` の値を残して取り出す | `mem::take(&mut vec)` |
| `replace` | 新しい値を入れて、古い値を返す | `mem::replace`, `Option::replace` |
| `swap` | 2つの値を入れ替える | `mem::swap`, `slice::swap` |
| `insert` | 値を入れて、その可変参照を返す (コレクションでは要素の挿入) | `Option::insert`, `Vec::insert` |
| `get_or_insert_with` | なければクロージャで作って、その参照を返す | `Option::get_or_insert_with` |
| `take_if` | 条件を満たすときだけ `take` する (Rust 1.80 以降) | `Option::take_if` |

`Iterator::take(n)` と `Read::take(limit)` は同名だが別物で、「先頭 n 個 (n バイト) までに制限する」アダプタ。`take_while` も同系統。<br>
`std::mem` の詳細は <a href="#std">std</a> を参照。

### getter / setter

getter には `get_` を付けない (API Guidelines の C-GETTER)。フィールド名をそのままメソッド名にする。

```rust
impl User {
    fn name(&self) -> &str { &self.name }                    // getter (get_name にしない)
    fn name_mut(&mut self) -> &mut String { &mut self.name } // 可変版は _mut
    fn set_name(&mut self, name: String) { self.name = name } // setter は set_*
}
```

`get` が使われるのは、添字などで **失敗しうる取得** (`Vec::get(i)` → `Option`) や、`Cell::get` のように取得するものが1つに決まるとき。

### 接尾辞・接頭辞のパターン

| 名前 | 意味 | 例 |
| --- | --- | --- |
| `_mut` | 可変参照版 | `iter_mut`, `get_mut`, `last_mut` |
| `_by` / `_by_key` | 比較関数・キー関数を渡す版 | `sort_by`, `max_by_key`, `dedup_by_key` |
| `_with` | 値をクロージャで遅延生成する | `get_or_insert_with`, `or_insert_with` |
| `_or` / `_or_else` / `_or_default` | 代替値 / 遅延評価 / `Default` | `unwrap_or`, `unwrap_or_else`, `unwrap_or_default` |
| `_all` | 全部やりきる | `write_all` |
| `_exact` | 指定サイズちょうど | `read_exact`, `chunks_exact` |
| `_to_end` / `_to_string` | 終端や文字列まで読む | `read_to_end`, `read_to_string` |
| `_lossy` | 不正なデータを置換して続行する | `String::from_utf8_lossy` |
| `_ascii` | ASCII 限定 | `to_ascii_uppercase` |
| `r` で始まる | 逆方向 | `rfind`, `rsplit` |
| `_start` / `_end` | 文字列の先頭側・末尾側 | `trim_start`, `trim_end` (`trim_left` は非推奨) |
| `_at` / `_first` / `_last` | 位置・端での分割 | `split_at`, `split_first` |

### 失敗の表現 (try_ / checked_ / unwrap / expect)

| 名前 | 失敗したとき | 例 |
| --- | --- | --- |
| `checked_*` | `None` を返す (主に算術のオーバーフロー) | `checked_add` |
| `wrapping_*` / `saturating_*` / `overflowing_*` | 折り返す / 上限・下限で止まる / 折り返しと発生の有無を返す | `wrapping_add`, `saturating_sub` |
| `try_*` | `Result` を返す | `try_from`, `try_into`, `try_reserve` |
| `try_*` (ブロックしない版) | 待たずに、取れなければ `Err` を返す | `Mutex::try_lock`, `mpsc::try_recv` |
| `unwrap` / `expect` | パニックする | `opt.expect("...")` |
| `*_unchecked` | 検査を省く。違反すると未定義動作になる `unsafe` 関数 | `get_unchecked`, `unwrap_unchecked` |

- `try_` には「失敗しうる」と「ブロックしない」の2つの意味がある。型 (`Result` が返るか) と文脈で見分ける。
- `expect` のメッセージには、失敗の内容ではなく **期待していたこと** を書く (`"環境変数 HOME が設定されているはず"` のように)。
- 値を取り出す系の `unwrap_or*` や `ok_or*` は <a href="#option-result">Option と Result</a> を参照。

### 変更するか、新しい値を返すか

名前が「その場で変更する」のか「新しい値を返す」のかを表す。

| 変更する (`&mut self`) | 新しい値を返す | 違い |
| --- | --- | --- |
| `sort` | itertools の `sorted` など | std の `sort` は破壊的 |
| `reverse` | `rev` | `reverse` はその場で並べ替え、`rev` は逆順のイテレータを返す |
| `make_ascii_uppercase` | `to_ascii_uppercase` | `make_*` は「その場で」、`to_*` は新しい値 |
| `Rc::make_mut` | - | 共有されていればクローンして、可変参照を返す |

- 状態を変える操作は **動詞** (`push`, `sort`, `clear`)。
- 状態を観察するだけの操作は **名詞・形容詞** (`len`, `capacity`, `is_empty`)。
- `bool` を返すものは `is_*` / `has_*` (`is_empty`, `has_root`)。

### clippy による検査

`clippy::wrong_self_convention` は、接頭辞と `self` の型の対応を検査する。

| 接頭辞 | 期待される `self` |
| --- | --- |
| `as_` | `&self` / `&mut self` |
| `to_` | `&self` (`Copy` 型なら `self`) |
| `into_` | `self` |
| `is_` | `&self` (`self` も可) |
| `from_` | なし (関連関数) |

<pre><code class="tips">cargo clippy を通しておくと、to_ で self を消費していたり、new() に Default がなかったりといった命名の不整合に気付ける。</code></pre>

---

## クロージャ <a id="closure" data-name="クロージャ"></a>

### 基本構文

```rust
|引数| 式
```

以下はすべて同じ意味で、下に行くほど表記が省略されている。

```rust
fn add_one_v1(x: u32) -> u32 { x + 1 }
let add_one_v2 = |x: u32| -> u32 { x + 1 };
let add_one_v3 = |x| { x + 1 };
let add_one_v4 = |x| x + 1;
```

`v3` / `v4` のように型注釈を省略した場合は、最初に使われた箇所から引数と戻り値の型が推論される (一度も使わないと推論できずエラーになる)。

### キャプチャ

クロージャの大きな特徴として、スコープの変数をキャプチャして使える。

```rust
let x = 10;

let f = |y| x + y; // xをキャプチャ

println!("{}", f(5)); // 15
```

### クロージャのトレイト

クロージャには3つのトレイト (`Fn` / `FnMut` / `FnOnce`) があり、クロージャの本体がキャプチャした値をどう扱うかによって、どのトレイトを実装するかが決まる。

1. キャプチャなし、または不変借用
    ```rust
    let x = 10;
    let f = |y| x + y; // &x を借用
    f(5);              // 呼び出すことで y の型も決まる
    println!("{}", x); // OK
    ```
    - `Fn + FnMut + FnOnce` を実装。
2. 可変借用
    ```rust
    let mut x = 10;
    let mut f = |y| {
        x += y;
    };
    f(5);
    println!("{}", x); // 15
    ```
    - `FnMut + FnOnce` を実装。
3. 所有権を消費
    ```rust
    let x = String::from("hello");
    let f = move || {
        let y = x; // x の所有権をクロージャの外へ渡す (消費する)
        println!("{}", y);
    };
    f();
    // f(); // ❌ 2回目は呼べない
    // println!("{}", x); // ❌ x はムーブ済みで使えない
    ```
    - `FnOnce` のみを実装。

<pre><code class="tips">move はキャプチャの方法 (所有権をクロージャに移す) を指定するもので、実装するトレイトは本体の処理で決まる。
例えば move || println!("{}", x) は、x を読むだけなので Fn も実装する。</code></pre>

### クロージャを引数・戻り値にする

```rust
// 引数: ジェネリクスとトレイト境界で受け取る
fn apply<F: Fn(i32) -> i32>(f: F, x: i32) -> i32 {
    f(x)
}

// 戻り値: 1種類のクロージャなら impl Fn
fn make_adder(n: i32) -> impl Fn(i32) -> i32 {
    move |x| x + n // n を所有してクロージャに持たせる
}

// 戻り値: 条件によって異なるクロージャを返すなら Box<dyn Fn>
fn make_op(add: bool) -> Box<dyn Fn(i32) -> i32> {
    if add { Box::new(|x| x + 1) } else { Box::new(|x| x - 1) }
}
```

| 受け取りたいもの | 使うトレイト |
| --- | --- |
| 何度でも呼べて、状態を変更しない | `Fn` |
| 何度でも呼べて、状態を変更する | `FnMut` |
| 1回だけ呼べればよい (所有権を消費してもよい) | `FnOnce` |

引数で受け取る側は、できるだけ要求の緩い `FnOnce` → `FnMut` → `Fn` の順に、必要最小限のものを選ぶと、呼び出し側が渡せるクロージャの範囲が広がる。

---

## イテレータ <a id="Iterator" data-name="イテレータ"></a>

イテレータは要素をひとつずつ取り出す仕組みで、`Iterator` トレイトを実装する。<br>
イテレータは遅延評価 (lazy) で、消費されて初めて処理が走る。

```rust
trait Iterator {
    type Item;

    fn next(&mut self) -> Option<Self::Item>;
}
```

### 3種類のイテレータ

所有権に応じて3種類のイテレータがある。

1. `iter()`
    - 借用
    - 型: `&T`
    - 不変参照
2. `iter_mut()`
    - 可変借用
    - 型: `&mut T`
    - 値が変更可能
3. `into_iter()`
    - ムーブ
    - 型: `T`
    - 元のコレクションは使えなくなる

### 自作のイテレータ

`next()` だけを実装すれば、`map` や `filter` などのアダプタはデフォルト実装がそのまま使える。

```rust
struct Counter {
    count: u32,
}

impl Iterator for Counter {
    type Item = u32;

    fn next(&mut self) -> Option<Self::Item> {
        if self.count < 5 {
            self.count += 1;
            Some(self.count)
        } else {
            None // None を返すとイテレーションが終わる
        }
    }
}

let v: Vec<u32> = Counter { count: 0 }.map(|x| x * 10).collect(); // [10, 20, 30, 40, 50]
```

---

## スマートポインタ <a id="smart-pointer" data-name="スマートポインタ"></a>

| 型 | 説明 |
| --- | --- |
| <a href="#box">Box&lt;T&gt;</a> | ヒープにデータを置くためのポインタ |
| <a href="#rc">Rc&lt;T&gt;</a> | ひとつのデータに複数の所有権を許可する (シングルスレッド用) |
| <a href="#weak">Weak&lt;T&gt;</a> | 所有権を持たない参照で、循環参照を防ぐ |
| <a href="#arc">Arc&lt;T&gt;</a> | `Rc<T>` のマルチスレッド版 |
| <a href="#refcell">RefCell&lt;T&gt;</a> | 不変な値の中身を変更できる内部可変性を与える |
| <a href="#cell">Cell&lt;T&gt;</a> | `Copy` な値を、参照を貸さずに入れ替える内部可変性を与える |
| <a href="#mutex">Mutex&lt;T&gt;</a> | `RefCell<T>` のスレッド安全版 |
| <a href="#rwlock">RwLock&lt;T&gt;</a> | `Mutex<T>` の亜種で、読み取りが多く書き込みが少ない場合に向く (複数の読み取りを同時に許可する) |
| <a href="#pin">Pin&lt;P&gt;</a> | データのアドレスを固定する |
| <a href="#cow">Cow&lt;'a, T&gt;</a> | 借用とクローンを使い分ける |

### 選び方

| やりたいこと | 使うもの |
| --- | --- |
| ヒープに置く、再帰的な型、トレイトオブジェクト | `Box<T>` |
| 複数の所有者を持つ (シングルスレッド) | `Rc<T>` |
| 複数の所有者を持つ (マルチスレッド) | `Arc<T>` |
| 共有したデータを変更する (シングルスレッド) | `Rc<RefCell<T>>` |
| 共有したデータを変更する (マルチスレッド) | `Arc<Mutex<T>>` |
| 読み取りが多い共有データを変更する (マルチスレッド) | `Arc<RwLock<T>>` |
| `Copy` な小さな値を、不変参照のまま変更する | `Cell<T>` |
| 循環参照を避ける (子から親への参照など) | `Weak<T>` |
| 変更が必要な時だけクローンする | `Cow<'a, T>` |

---

### `Box<T>` <a id="box"></a>

`Box<T>` は、データを明示的にヒープに確保する。<br>
また、明示的に所有権を奪う目的でも使う。<br>
以下は Box の主な利用法。

- コンパイル時にサイズが決まらない型 (再帰的なデータ構造など) を扱うとき
- 大きなデータの所有権を移すときに、コピーされないようにするとき
- 値を所有する必要があり、特定の型ではなく特定のトレイトの実装の有無のみを気にかける場合 (トレイトオブジェクト)

#### 使い方

##### 生成と参照

```rust
let b = Box::new(5); // 整数5をヒープに配置

println!("b = {}", *b); // 参照外し(*)で値を取り出せる
// println! は * が無くても中身を表示できる (Box は Display を実装している)
```

##### 再帰的なデータ構造

```rust
enum List {
    Cons(i32, Box<List>), // Boxを使わないとコンパイルエラー
    Nil,
}

use List::{Cons, Nil};

fn main() {
    let list = Cons(1, Box::new(Cons(2, Box::new(Nil))));
}
```

##### トレイトオブジェクトの利用

```rust
trait Speak {
    fn say(&self);
}

struct Dog;
impl Speak for Dog {
    fn say(&self) { println!("わんわん"); }
}

struct Cat;
impl Speak for Cat {
    fn say(&self) { println!("にゃー"); }
}

fn main() {
    // 異なる型を同じベクタに格納できる
    let animals: Vec<Box<dyn Speak>> = vec![
        Box::new(Dog),
        Box::new(Cat),
    ];

    for animal in animals {
        animal.say();
    }
}
```

### `Rc<T>` <a id="rc"></a>

`Rc<T>` は参照カウント方式のスマートポインタで、複数の所有者を持つことができ、すべての所有者がなくなってから解放される。<br>
`Rc<T>` は不変であり、シングルスレッドで使用するためだけのものであることに注意。<br>
可変で使用する場合は <a href="#rc-refcell">RefCell&lt;T&gt;</a> と組み合わせる。また、マルチスレッド環境で使用する場合は `Arc<T>` を使用する。

#### 使い方

```rust
use std::rc::Rc;

fn main() {
    let data = Rc::new(String::from("共有データ"));

    {
        // cloneしても中身のコピーは発生せず、ポインタとカウントが増えるだけ
        let consumer_a = Rc::clone(&data);
        println!("Aが使用中: {}, 参照数: {}", consumer_a, Rc::strong_count(&data));
    } // consumer_aがスコープを抜け、カウントが1に戻る

    println!("メインで使用中: {}, 参照数: {}", data, Rc::strong_count(&data));
}
```

#### `Rc<T>` を単独で使用するケース

- 通常の借用 (`&T`) は、所有者が借り手よりも長く生きていることをコンパイラに証明できる必要がある。そうできない場合に使う。
    - グラフ構造や木構造で、親ノードが消えても子ノードが別の場所から参照されて生き残る必要がある場合
    - イベント駆動のコールバックなど、いつ実行されるか分からない関数にデータを渡す場合
- 参照 (`&T`) ではなく所有権 (`T`) を要求するライブラリや関数に渡したい場合。`clone()` で増えるのは参照カウントだけなので、コストが小さい。
- `Rc<T>` の中身は共有参照としてしか触れず変更できないため、読み取り専用のデータを多くの場所に配る用途に向く。

### `Weak<T>` <a id="weak"></a>

`Rc<T>` 同士が互いに参照し合う (循環参照) と、参照カウントが 0 にならず、メモリが解放されない (リークする)。<br>
`Weak<T>` は所有権を持たない参照で、強い参照のカウント (`strong_count`) に含まれないため、循環を断ち切れる。

| メソッド | 説明 |
| --- | --- |
| `Rc::downgrade(&rc)` | `Rc<T>` から `Weak<T>` を作る |
| `weak.upgrade()` | `Option<Rc<T>>` を返す。中身が既に解放されていれば `None` |
| `Rc::strong_count(&rc)` / `Rc::weak_count(&rc)` | 強い参照 / 弱い参照の数 |

木構造で、親は子を所有し (`Rc`)、子は親を所有しない (`Weak`) ようにする例。

```rust
use std::cell::RefCell;
use std::rc::{Rc, Weak};

struct Node {
    value: i32,
    parent: RefCell<Weak<Node>>,      // 親は Weak (所有しない) で持つ
    children: RefCell<Vec<Rc<Node>>>, // 子は Rc (所有する) で持つ
}

fn main() {
    let leaf = Rc::new(Node {
        value: 3,
        parent: RefCell::new(Weak::new()),
        children: RefCell::new(vec![]),
    });
    println!("親: {:?}", leaf.parent.borrow().upgrade().map(|p| p.value)); // None

    let branch = Rc::new(Node {
        value: 5,
        parent: RefCell::new(Weak::new()),
        children: RefCell::new(vec![Rc::clone(&leaf)]),
    });
    *leaf.parent.borrow_mut() = Rc::downgrade(&branch);

    println!("親: {:?}", leaf.parent.borrow().upgrade().map(|p| p.value)); // Some(5)
    println!(
        "branch: strong = {}, weak = {}",
        Rc::strong_count(&branch), // 1
        Rc::weak_count(&branch)    // 1
    );
}
```

<pre><code class="tips">マルチスレッド版には std::sync::Weak がある (Arc&lt;T&gt; と組み合わせる)。</code></pre>

### `Arc<T>` <a id="arc"></a>

`Arc<T>` はマルチスレッド用の `Rc<T>` で、参照カウントの増減がアトミックに行われるため、スレッド間で安全に共有できる。<br>
参照カウントの増減にアトミック操作 (CPU 間のキャッシュ同期など) を使うため、`Rc<T>` と比べて実行コストがある。<br>
可変で扱う場合は、`Mutex<T>` と併せて使う。

#### 使い方

```rust
use std::sync::Arc;
use std::thread;

fn main() {
    let data = Arc::new(vec![1, 2, 3]);

    let handles: Vec<_> = (0..3)
        .map(|i| {
            let data = Arc::clone(&data); // 参照カウントが増えるだけで、中身はコピーされない
            thread::spawn(move || {
                println!("thread {i}: {:?}", data);
            })
        })
        .collect();

    for handle in handles {
        handle.join().unwrap();
    }
    println!("参照数: {}", Arc::strong_count(&data)); // 1 (スレッドが終了したので元の1つだけ)
}
```

<pre><code class="tips">Arc&lt;T&gt; の中身は不変。共有したデータを変更する場合は Arc&lt;Mutex&lt;T&gt;&gt; にする。</code></pre>

### `RefCell<T>` <a id="refcell"></a>

`RefCell<T>` は、借用規則のチェックをコンパイル時から実行時に移す仕組み (内部可変性)。<br>
コードが借用規則に則っているとプログラマが確証を得ているが、コンパイラがそれを理解し保証できない場合に有用。<br>
`RefCell<T>` はシングルスレッド用で、スレッド間で共有する場合は `Mutex` を使う。<br>
実行時に借用規則に違反すると、パニックが発生する。<br>
パニックさせたくない場合は、`try_borrow()` / `try_borrow_mut()` で `Result` として受け取れる。

#### `RefCell` を使うべきケース

- グラフ構造、オブザーバーパターン、モックオブジェクトの作成など

#### 使い方

```rust
use std::cell::RefCell;

fn main() {
    let data = RefCell::new(10);

    {
        // 不変参照として借りる
        let r1 = data.borrow();
        println!("値は: {}", r1);
        // let r2 = data.borrow_mut(); // ここでこれを呼ぶと実行時にパニック
    } // r1 がここでスコープを抜けるので、次は可変で借りられる

    // 可変参照として借りて値を書き換える
    *data.borrow_mut() += 10;

    println!("更新後の値: {:?}", data.borrow()); // 20
}
```

#### `Rc<T>` と `RefCell<T>` の組み合わせ <a id="rc-refcell"></a>

```rust
use std::rc::Rc;
use std::cell::RefCell;

struct GameConfig {
    difficulty: String,
}

fn main() {
    // 1. 共有したいデータを RefCell で包み、さらに Rc で包む
    let shared_config = Rc::new(RefCell::new(GameConfig {
        difficulty: "Normal".to_string(),
    }));

    // 2. 参照をコピーして別々の場所に持っていく(中身は同じ実体)
    let player1_config = Rc::clone(&shared_config);
    let player2_config = Rc::clone(&shared_config);

    // 3. 片方が値を書き換える
    {
        let mut config = player1_config.borrow_mut();
        config.difficulty = "Hard".to_string();
    } // ここでロック(借用)が解除される

    // 4. もう片方でも変更が反映されている
    println!("Player 2 sees difficulty: {}", player2_config.borrow().difficulty);
}
```

<pre><code class="caution">この組み合わせはシングルスレッド限定。</code></pre>

### `Cell<T>` <a id="cell"></a>

`Cell<T>` は、不変参照 (`&Cell<T>`) 経由でも値を入れ替えられる内部可変性を与える。<br>
`RefCell<T>` と違って中身への参照を貸し出さず、値のコピーや入れ替えだけを行うため、実行時の借用チェックがなく、パニックしない。

```rust
use std::cell::Cell;

let c = Cell::new(5);

c.set(10);               // 不変の c でも値を置き換えられる
let v = c.get();         // 10 (Copy な値をコピーして取り出す)
let old = c.replace(20); // 10 (置き換えて、古い値を返す)
```

| | `Cell<T>` | `RefCell<T>` |
| --- | --- | --- |
| 値の扱い | コピー・入れ替え (`get` は `T: Copy` が必要) | 参照 (`Ref` / `RefMut`) を借りる |
| 向く型 | 数値やフラグなどの小さな `Copy` 型 | 任意の型 |
| 実行時の借用チェック | なし (参照を貸さないため) | あり (違反するとパニック) |

### `Mutex<T>` <a id="mutex"></a>

`Mutex<T>` は `Mutual Exclusion` (相互排他)の略で、複数のスレッドが同時に同じデータにアクセスしてデータが壊れるのを防ぐ。

#### 使い方

1. `lock()` を呼ぶ<br>
    データにアクセスしたいスレッドは `.lock()` を呼ぶ。他のスレッドが使用中であれば、そのスレッドが使い終わるまで待機 (ブロック) する。
2. `MutexGuard` を受け取る<br>
    ロックに成功すると `MutexGuard` という特別な型が返され、これがある間だけ中のデータ `T` を `&mut T` として自由に読み書きできる。
3. `MutexGuard` がスコープを抜けると自動的にロックが解除される。

```rust
use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    let counter = Arc::new(Mutex::new(0)); // Arc で共有、Mutex で可変に
    let mut handles = vec![];

    for _ in 0..10 {
        let counter = Arc::clone(&counter);
        let handle = thread::spawn(move || {
            // ロックを取得。他のスレッドがロック保持中にパニックした場合 (ポイズニング) は Err が返るため unwrap() で取り出す
            let mut num = counter.lock().unwrap();
            *num += 1;
        }); // ここで num (MutexGuard) がスコープを抜け、自動でロック解除
        handles.push(handle);
    }

    for handle in handles {
        handle.join().unwrap(); // すべてのスレッドの終了を待つ
    }
    println!("結果: {}", *counter.lock().unwrap()); // 10
}
```

<pre><code class="caution">同じスレッドで lock() を二重に呼ぶと、デッドロック (またはパニック) になる。
MutexGuard は必要な範囲だけで保持し、不要になったら早めにスコープを抜けさせる。</code></pre>

### `RwLock<T>` <a id="rwlock"></a>

`RwLock<T>` は、読み取り (`read()`) のロックを複数のスレッドが同時に取得でき、書き込み (`write()`) のロックは1つのスレッドだけが取得できる。<br>
読み取りが多く、書き込みが少ない場合に `Mutex<T>` より有利になる。

```rust
use std::sync::{Arc, RwLock};
use std::thread;

fn main() {
    let config = Arc::new(RwLock::new(String::from("v1")));

    // 読み取り: 複数同時に取得できる
    {
        let r1 = config.read().unwrap();
        let r2 = config.read().unwrap();
        println!("{r1} {r2}");
    } // 読み取りロックはここで解除される

    // 書き込み: 1つだけ取得でき、その間は読み取りも待たされる
    {
        let mut w = config.write().unwrap();
        *w = String::from("v2");
    }

    let c = Arc::clone(&config);
    thread::spawn(move || println!("{}", c.read().unwrap())).join().unwrap(); // v2
}
```

<pre><code class="caution">読み取りのガードを保持したまま、同じスレッドで write() を呼ぶとデッドロックする。</code></pre>

### `Pin<P>` <a id="pin"></a>

`Pin<P>` はデータをメモリ上で移動 (move) されないように固定する。これにより、自己参照構造が移動して内部のポインタが無効になることを防ぐ。<br>
主に非同期処理 (`Future`) の内部で使われる。<br>
`async` ブロックは、自分自身の内部を指す参照 (自己参照) を持つことがあるため、`Future` の `poll` は `Pin<&mut Self>` を要求する。

ほとんどの型は、移動しても安全な `Unpin` を実装しているため、`Pin` を意識する必要はない。実際には、次のように `Box::pin` で固定して使うことが多い。

```rust
use std::future::Future;
use std::pin::Pin;

// 異なる Future を同じ型として扱う
fn make_future() -> Pin<Box<dyn Future<Output = i32>>> {
    Box::pin(async { 42 }) // Box に入れて固定する
}
```

<pre><code class="tips">スタック上で固定したい場合は、std::pin::pin! マクロが使える。</code></pre>

### `Cow<'a, T>` <a id="cow"></a>

`Cow` は Clone-on-Write (書き込み時にクローン) の略で、基本的には参照 (借用) で済ませ、書き換える必要がある時だけクローンして自分のものとする。<br>
用途としては、文字列の加工で変更がない場合は `&str` として扱い、変更が必要な時だけ `String` に変換して返すような効率的な処理ができる。

```rust
use std::borrow::Cow;

// スペースを含む場合だけ新しい String を作り、含まなければ借用のまま返す
fn remove_spaces(input: &str) -> Cow<'_, str> {
    if input.contains(' ') {
        Cow::Owned(input.replace(' ', ""))
    } else {
        Cow::Borrowed(input)
    }
}

fn main() {
    let a = remove_spaces("hello");       // Borrowed (新しい割り当てなし)
    let b = remove_spaces("hello world"); // Owned (新しい String)
    println!("{a} {b}");                  // hello helloworld

    let s: String = b.into_owned();       // 所有権が必要な場合は String に変換する
}
```

<pre><code class="tips">Cow&lt;str&gt; は &amp;str と同じように使える (Deref を実装している)。
文字列としての使い方は、「文字列」の Cow (Clone-on-Write) も参照。</code></pre>

---

## 型 <a id="type" data-name="型"></a>

Rust は静的型付き言語であり、コンパイル時に型が決まっている必要がある。

### use

`use` 宣言を使用すると、名前にアクセスするために完全なモジュールパスを入力する必要がなくなる。

#### ライブラリ

Rust には、利用可能な機能が3つの層に分かれている。

| 層 | 説明 |
| --- | --- |
| prelude | `use` せずに使える (`Vec`, `String`, `Option`, `Result`, `panic!` など) |
| 標準ライブラリ (std) | フルパスで書くか、`use` する必要がある (`std::io`, `std::collections::HashMap` など) |
| 外部ライブラリ (Crates) | `Cargo.toml` の `[dependencies]` に追加したうえで、フルパスで書くか `use` する必要がある (`rand`, `regex` など) |

標準ライブラリでよく使うものは <a href="#std">std</a> を参照。

### type

型エイリアス (type) を用いると型の名前があまりに長かったり、あまりに一般的だったりで改名したい場合に役立つ。<br>
命名は UpperCamelCase にするのが慣例 (従わないとコンパイラに警告される)。例外は基本型の名前 (usize, f32 など)。<br>
あくまでエイリアスであり新たな型を定義しているわけではないことに注意。

```rust
type Meters = u32;                                // 意味が分かる別名を付ける
type Callback = Box<dyn Fn(i32) -> i32>;          // 長い型に短い名前を付ける
type Result<T> = std::result::Result<T, MyError>; // エラー型を固定した Result (ライブラリでよく使う)
```

### 型キャスト

Rust は暗黙的に型変換を行うことはほとんどない (Deref による強制変換はある)。

#### as による明示的キャスト

プリミティブ型同士の変換に使う。

```rust
let decimal = 65.4321_f32;

// 明示的な型変換
let integer = decimal as u8;
let character = integer as char;

println!("Casting: {} -> {} -> {}", decimal, integer, character);
// Casting: 65.4321 -> 65 -> A
```

<pre><code class="caution">大きい型から小さい型へのキャストでは、上位ビットが切り捨てられる。
浮動小数点数から整数へのキャストでは、小数部が切り捨てられ、範囲外の値は最小値・最大値に丸められる (NaN は 0 になる)。</code></pre>

#### トレイトを使った安全な型変換

##### `From` と `Into`

確実に変換できる場合に実装する。<br>
`From` を実装すると `Into` も使えるようになる。

```rust
let my_str = "hello";
let my_string = String::from(my_str); // From を使用

let another_string: String = "world".into(); // Into を使用
```

##### `TryFrom` と `TryInto`

失敗する可能性がある場合に実装して、 `Result` を返す。

```rust
use std::convert::TryInto; // Rust 2021 エディション以降は prelude に含まれるため不要

let big_number: i32 = 300;
let small_number: Result<u8, _> = big_number.try_into();

if let Ok(value) = small_number {
    println!("変換成功: {}", value);
} else {
    println!("エラー: u8の範囲(0-255)を超えています");
}
```

##### `From` の実装

`From` を実装すると対になる `Into` はコンパイラが自動で実装してくれる。

```rust
struct Number {
    value: i32,
}

// i32 から Number への変換を定義
impl From<i32> for Number {
    fn from(item: i32) -> Self {
        Number { value: item }
    }
}

fn main() {
    // From を使った呼び出し
    let num = Number::from(30);

    // Into が自動的に実装されるためこう書ける
    let num2: Number = 50.into();

    println!("Value: {}", num.value);
}
```

##### `TryFrom` の実装

`TryFrom` を実装すると、対になる `TryInto` も自動で使えるようになる。

```rust
use std::convert::TryFrom; // Rust 2021 エディション以降は prelude に含まれるため不要

#[derive(Debug, PartialEq)]
struct EvenNumber(i32);

#[derive(Debug)]
enum Error {
    NotEven,
}

// i32 から EvenNumber への「失敗するかもしれない」変換
impl TryFrom<i32> for EvenNumber {
    type Error = Error; // 失敗した時の型を指定

    fn try_from(value: i32) -> Result<Self, Self::Error> {
        if value % 2 == 0 {
            Ok(EvenNumber(value))
        } else {
            Err(Error::NotEven)
        }
    }
}

fn main() {
    // 成功するケース
    let ok_num = EvenNumber::try_from(8);
    assert_eq!(ok_num.unwrap(), EvenNumber(8));

    // 失敗するケース
    let err_num = EvenNumber::try_from(5);
    println!("{:?}", err_num); // Err(NotEven)
}
```

#### `unsafe` を使った危険な変換

##### `std::mem::transmute`

ビット列をそのまま別型として解釈する。<br>
型のサイズが一致している必要がある。

```rust
use std::mem;

fn main() {
    let raw_bits: u32 = 0x3f800000; // 浮動小数点数 1.0 のビット表現

    // u32 と f32 はどちらも 4 バイトなので、ビット列をそのまま f32 として解釈できる
    let f: f32 = unsafe { mem::transmute(raw_bits) };
    println!("The value is: {:?}", f); // 1.0
}
```

<pre><code class="tips">この例は、安全な f32::from_bits(raw_bits) で書き換えられる。transmute は最後の手段として考える。</code></pre>

##### 生ポインタのキャスト

C 言語のようなメモリアドレスの型変換。<br>
中身を参照(デリファレンス)する際に `unsafe` が必要。

```rust
fn main() {
    let my_num: i32 = 42;

    // 参照を「生ポインタ」に変換 (これは安全)
    let ptr: *const i32 = &my_num as *const i32;

    // ポインタを別の型のポインタにキャスト (これも安全)
    let char_ptr: *const u8 = ptr as *const u8;

    unsafe {
        // ポインタを辿って値を読み出す (ここが unsafe)
        println!("最初のバイト: {}", *char_ptr);
    }
}
```

### 数値型

| 型 | 説明 |
| --- | --- |
| `i8` | 8ビット整数 |
| `i16` | 16ビット整数 |
| `i32` | 32ビット整数 |
| `i64` | 64ビット整数 |
| `i128` | 128ビット整数 |
| `isize` | ポインタと同じサイズの符号付整数<br>32ビット環境なら32ビット、64ビット環境なら64ビット |
| `u8` | 8ビット符号なし整数 |
| `u16` | 16ビット符号なし整数 |
| `u32` | 32ビット符号なし整数 |
| `u64` | 64ビット符号なし整数 |
| `u128` | 128ビット符号なし整数 |
| `usize` | ポインタと同じサイズの符号なし整数 (インデックスやサイズに使う)<br>32ビット環境なら32ビット、64ビット環境なら64ビット |
| `f32` | 32ビット浮動小数点数 |
| `f64` | 64ビット浮動小数点数 |

#### 整数リテラル

| 数値リテラル | 例 |
| --- | --- |
| 10進数 | `98_222` |
| 16進数 | `0xff` |
| 8進数 | `0o77` |
| 2進数 | `0b1111_0000` |
| バイト (u8 のみ) | `b'A'` |
| 型サフィックス | `42u8`, `1_000_i64`, `2.5_f32` |

型を指定しない場合、整数は `i32`、浮動小数点数は `f64` になる。

#### オーバーフロー

整数が型の範囲を超えると、デバッグビルドではパニックし、リリースビルドでは (既定では) 折り返される。意図を明示するには専用のメソッドを使う。

| メソッド | 動作 | `250u8` に 10 を足した結果 |
| --- | --- | --- |
| `wrapping_add` | 折り返す | `4` |
| `checked_add` | オーバーフローしたら `None` を返す | `None` |
| `saturating_add` | 最大値・最小値で止める | `255` |
| `overflowing_add` | 折り返した値とオーバーフローしたかを返す | `(4, true)` |

`sub` / `mul` など他の演算にも同じ接頭辞のメソッドがある。

### 文字型

| 型 | 説明 |
| --- | --- |
| `char` | `'a'`, `'α'`, `'∞'` などの Unicode のスカラー値 (それぞれ4バイト) |

### 真偽値

| 型 | 説明 |
| --- | --- |
| `bool` | `true` または `false` |

### 配列

配列は、同じ型の要素を固定長で格納するデータ構造。

#### 配列の定義

```rust
let a = [1, 2, 3, 4, 5];
```

#### 注釈をつけて定義

配列の型は角括弧の中に要素の型とセミコロン(;)と配列の要素数を書く。

```rust
let a: [i32; 5] = [1, 2, 3, 4, 5];
```

#### 初期化

角括弧の中に初期値とセミコロン(;)と配列の要素数を書いて同じ値で初期化することもできる。

```rust
let a = [3; 5]; // 5つの要素をすべて3で初期化
```

#### 長さとアクセス

配列は固定長で、長さも型の一部 (`[i32; 3]` と `[i32; 5]` は別の型)。要素数を変えたい場合は `Vec` を使う。

```rust
let a = [10, 20, 30];

println!("{}", a.len()); // 3
println!("{}", a[1]);    // 20
// a[3];                 // 範囲外: インデックスが定数ならコンパイルエラー、変数なら実行時にパニック
```

### タプル

タプルは様々な型の複数の値を1つの複合型にまとめる手段であり、サイズの変更はできない。

#### 型注釈付きで生成する

```rust
let tup: (i32, f64, u8) = (500, 6.4, 1);
```

#### 分配

```rust
let tup = (500, 6.4, 1);

let (x, y, z) = tup;

println!("The value of y is: {y}"); // 6.4
```

タプル `tup` の中身を3つの変数 (x, y, z) に束縛している。これを分配 (デストラクチャリング) と呼ぶ。

#### インデックスアクセス

アクセスしたい値の番号をピリオド(.)に続けて書くことでもアクセスできる。

```rust
let x: (i32, f64, u8) = (500, 6.4, 1);

let five_hundred = x.0;
let six_point_four = x.1;
let one = x.2;
```

### ユニット型

値をひとつも持たないタプルはユニットという特別な名前を持ち、`()` と書き表され、空の値や空の戻り値を表現する。<br>
式が値を返さなければ暗黙的にユニット値を返す。

```rust
// 値を返さない場合、実際はこうなっている
fn main() -> () {}
```

---

## 定数 <a id="constant" data-name="定数"></a>

Rust には2種類の定数があり、いずれもグローバルスコープを含む任意のスコープで宣言が可能。<br>
またいずれも型を明示する必要がある。

### const

通常の定数はこちらを使う。<br>
`const` はコンパイル時に評価され、使用箇所に値がインライン展開される (メモリ上の固定アドレスを持たない)。実質的にリテラルと同等。<br>
常に不変で `mut` は付けられない。名前は `SCREAMING_SNAKE_CASE` にするのが慣例。

```rust
const MAX_POINTS: u32 = 100_000;
const SECONDS_PER_DAY: u32 = 60 * 60 * 24; // コンパイル時に計算できる式が書ける
```

### static

`static` はプログラムの実行中は必ず存在する一意の値で、参照 (`&`) を取ることができ、`'static` なライフタイムを持つ。<br>
`Mutex` や `Atomic*` などの内部可変性を使うか、`static mut` を `unsafe` で扱うことで変更できる (`static mut` は避けるのが望ましい)。

```rust
use std::sync::atomic::{AtomicU32, Ordering};

static GREETING: &str = "hello";
static COUNTER: AtomicU32 = AtomicU32::new(0);

COUNTER.fetch_add(1, Ordering::Relaxed); // static のまま値を変更できる
```

<pre><code class="caution">Rust 2024 エディションでは、static mut への参照を作ること自体が既定でエラーになる。
実行時に初期化したい値は、OnceLock や LazyLock を使う (std::sync を参照)。</code></pre>

---

## 文字列 <a id="string" data-name="文字列"></a>

Rust における文字列 (および文字) の表現は3種類ある。

| 型 | 説明 |
| --- | --- |
| `String` | サイズ変更可能な文字列バッファであり、ヒープ領域にデータの実体を持ち、UTF-8 でエンコードされている |
| `&str` | 文字列データへの参照で、データの開始ポインタと長さを持つ |
| `char` | 1つの文字そのもの。Unicode で常に4バイト |

### 基本操作

#### 生成

```rust
let mut s = String::new(); // 空の文字列

// 以下の例は等価
let data = "initial contents"; // リテラルは &str (不変参照)
let s = data.to_string(); // &strからStringを生成(ヒープに確保)

let s = String::from("initial contents"); // fromで生成
```

#### 文字列スライス

文字列スライスとは、String の一部への参照で、開始地点へのポインタと長さ(len)の情報を持つ。

```rust
let s = String::from("hello world");

let hello = &s[0..5];  // "hello"
let world = &s[6..11]; // "world"
```

#### 文字列の追加

```rust
s.push_str("bar");
```

#### +演算子で文字列の連結

```rust
let s1 = String::from("Hello, ");
let s2 = String::from("world!");
let s3 = s1 + &s2; // s1はムーブされもう使用できない
```

`+` の左辺は `String` (所有権がムーブされる)、右辺は `&str`。`&String` は自動で `&str` に変換されるため、`&s2` と書ける。

#### format!マクロでの文字列の連結

```rust
let s1 = String::from("tic");
let s2 = String::from("tac");
let s3 = String::from("toe");
// format!は参照を使用するため所有権を奪わない
let s = format!("{s1}-{s2}-{s3}");
```

### 文字へのアクセス

`String` は内部的に `Vec<u8>` で UTF-8 のバイト列を保持している (`&str` はその一部への参照)。そのため、`s[0]` のような整数インデックスでのアクセスはできない。また、スライス `&s[a..b]` で文字の境界以外を指定するとパニックする。

文字列の部分に対して操作を行う場合は、文字に対して操作したいのかバイトに対して操作したいのかを明示する。

#### char に変換

```rust
for c in "Зд".chars() {
    println!("{c}");
}
```

#### インデックスでアクセス

```rust
let chars: Vec<char> = s.chars().collect();
println!("{}", chars[3]);
```

collect()すると、ひとつの要素が char 型(4バイト)となる。

#### byte に変換

```rust
// "Зд" は2文字だが、UTF-8 では4バイト (208, 151, 208, 180)
for b in "Зд".bytes() {
    println!("{b}");
}
```

### よく使うメソッド

| メソッド | 説明 |
| --- | --- |
| `len()` | バイト数 (文字数ではない。文字数は `chars().count()`) |
| `is_empty()` | 空かどうか |
| `contains("x")` / `starts_with("x")` / `ends_with("x")` | 部分文字列を含むか / 前方一致 / 後方一致 |
| `find("x")` | 最初に見つかったバイト位置を `Option<usize>` で返す |
| `replace("a", "b")` | 置換した新しい `String` を返す |
| `trim()` / `trim_start()` / `trim_end()` | 前後の空白を取り除いた `&str` を返す |
| `split(',')` / `split_whitespace()` / `lines()` | 区切って、要素を順に返すイテレータにする |
| `to_uppercase()` / `to_lowercase()` | 大文字 / 小文字にした新しい `String` を返す |
| `char_indices()` | `(バイト位置, char)` を順に返すイテレータ |
| `parse::<T>()` | 数値などに変換する (`Result` を返す) |
| `repeat(n)` | n 回繰り返した新しい `String` を返す |

```rust
let s = "  Hello, 世界  ";
let t = s.trim(); // "Hello, 世界"

println!("{}", t.len());           // 13 (バイト数: 世界 は1文字3バイト)
println!("{}", t.chars().count()); // 9 (文字数)
```

### 文字列の表現

#### バイト列として扱う

- バイトスライス<br>
    パーサーやネットワーク・ファイル処理で重要。UTF-8 の保証はない。
    ```rust
    let bytes: &[u8] = b"hello";
    ```
    UTF-8 エンコードされた文字列を、バイト列として扱う場合は、
    ```rust
    let bytes = "あいう".as_bytes();
    ```

- 可変バイト列<br>
    `String` の中身と同じ構造だが、UTF-8 の保証はない。
    ```rust
    let mut v: Vec<u8> = vec![104, 101, 108, 108, 111]; // "hello"
    ```

- バイト文字列リテラル<br>
    ASCII のみを表せるバイト列のリテラルで、型は `&[u8; N]` になる。
    ```rust
    let b = b"hello";
    ```

#### 生文字列

- エスケープなし文字列<br>
    `\n` や `\"` を解釈しない。
    ```rust
    let s = r"C:\Users\name";
    ```

- ダブルクォートを含めたい場合<br>
    `r#"..."#` で囲む。`"#` を含む場合は `#` の数を増やす (`r##"..."##`)。
    ```rust
    let s = r#"{"key": "value"}"#;
    ```

#### OS 依存文字列

OS のネイティブな文字列表現 (`OsStr` / `OsString`) で、UTF-8 とは限らない。ファイルパス (`Path`) や環境変数などで使われる。

```rust
use std::ffi::OsStr;
```

#### C 互換文字列

C 言語とやり取りするための NUL 終端文字列 (`CString` / `CStr`)。

```rust
use std::ffi::CString;
```

#### Cow (Clone-on-Write)

無駄なコピーを避けるための enum で、ライブラリ設計で重要になる。詳しくは <a href="#cow">スマートポインタの Cow</a> を参照。

```rust
enum Cow<'a, B: ?Sized> {
    Borrowed(&'a B),
    Owned(<B as ToOwned>::Owned),
}
```

必要になったら所有権を持つ。

```rust
use std::borrow::Cow;

let mut cow: Cow<str> = Cow::Borrowed("hello");
cow.to_mut().push_str(" world");
```

#### `Box<str>`

String は再アロケートを少なくするために、余分なキャパシティーを持っているので、`Box<str>`に変換することで、所有権を持ちながら余分なキャパシティーを削減する。大量データ向け。<br>
ただし不変なデータとなるので、文字列を変更する場合は String に戻す必要がある。

```rust
let mut s = String::from("hello");
s.push_str(" world");
// もうsを変更しない
let b = s.into_boxed_str();
```

複数の場所で共有する不変の文字列は、`Rc<str>` / `Arc<str>` にすると、`clone()` が参照カウントの増加だけで済む。

```rust
use std::rc::Rc;

let shared: Rc<str> = Rc::from("hello");
let another = Rc::clone(&shared); // 文字列自体はコピーされない
```

---

## 文字列のフォーマット <a id="string-formatting" data-name="文字列のフォーマット"></a>

### 出力・フォーマット

出力、フォーマット用に以下のようなマクロが提供されている。

| マクロ | 説明 |
| --- | --- |
| `format!` | フォーマットしたテキストを String にして返す |
| `write!` | すでにある場所にフォーマットしたテキストを書き込む |
| `writeln!` | `write!` と同様だが、改行が付け加えられる |
| `print!` | `format!` と同様だが、標準出力 (`io::stdout`) にそのテキストを出力する |
| `println!` | `print!` と同様だが、改行が付け加えられる |
| `eprint!` | `format!` と同様だが、標準エラー出力 (`io::stderr`) にそのテキストを出力する |
| `eprintln!` | `eprint!` と同様だが、改行が付け加えられる |
| `dbg!` | 所有権を奪ってデバッグ情報を出力し、所有権を返す |

#### format!

文字列をフォーマットしてヒープに確保して String として返す。

```rust
fn main() {
    let name = "Rust";
    let version = 1.75;
    let s = format!("Hello, {} {}!", name, version);

    println!("{}", s); // "Hello, Rust 1.75!"
}
```

#### write!

既にある場所 (`String` や I/O) に、文字列をフォーマットして書き込む。フォーマット指定子は、後述の「: によるフォーマット」を参照。<br>
書き込みに失敗する可能性があるため、戻り値は `Result` (文字列なら `fmt::Result`、I/O なら `io::Result<()>`)。<br>
書き込み先に応じて `use` する。

| 書き込み先 | use |
| --- | --- |
| 文字列 | `use std::fmt::Write` |
| 入出力 | `use std::io::Write` |

```rust
use std::io::{self, Write};

fn main() -> io::Result<()> {
    let mut stdout = io::stdout();

    // 標準出力に直接書き込む(println!に近いが、より低レイヤー)
    write!(&mut stdout, "Direct output to stdout\n")?;

    Ok(())
}
```

ループなどで毎回 String を生成するとアロケートに時間がかかる場合があるが、ひとつの String を使い回せば、処理速度が向上する可能性がある。<br>
また書き込み先がファイルでも String でもネットワークでも、同じマクロで扱える。

#### dbg!

標準エラー出力 (stderr) に、ファイル名、行番号、式そのものを出力する。<br>
Debug トレイトを実装している必要がある。<br>
所有権を奪ってそのまま返すので処理の流れを壊さない。ヒープの値は参照 (&) を渡すのが一般的。

```rust
// 1+2 の結果と 3+4 の結果がそれぞれ表示されつつ、合計は正しく計算される
let total = dbg!(1 + 2) + dbg!(3 + 4);
```

<pre><code class="tips">引数なしで dbg!() とだけ書くと、「ここを通過した」というマーカーになる。</code></pre>

#### 変数を引数に取る

Rust 1.58 以降では、周囲の変数をフォーマット文字列の中に直接書ける。

```rust
let number: f64 = 1.0;
println!("number is {number}");
```

書けるのは変数名だけ。`{p.x}` のようなフィールドアクセスや式は書けないので、`println!("{}", p.x)` のように引数で渡す。

#### {} による置き換え

`{}` には、`Display` を実装した値が展開される。

```rust
println!("{} days", 31);
```

#### 位置引数

`{}` の中に整数を指定することで、どの位置引数で置換されるかが決まる。

```rust
println!("{0}, this is {1}. {1}, this is {0}", "Alice", "Bob");
```

#### 名前で指定

名前での指定も可能。

```rust
println!("{subject} {verb} {object}",
    object="the lazy dog",
    subject="the quick brown fox",
    verb="jumps over");
```

#### : によるフォーマット

`:` (コロン) の後にフォーマット指定を書くと、異なるフォーマットにできる。

```rust
println!("Base 10:               {}",   69420); // 69420
println!("Base 2 (binary):       {:b}", 69420); // 10000111100101100
println!("Base 8 (octal):        {:o}", 69420); // 207454
println!("Base 16 (hexadecimal): {:x}", 69420); // 10f2c
```

<div class="subtitle2">右寄せ</div>

```rust
println!("{number:>5}", number=1); // 右寄せ5文字幅
```

<div class="subtitle2">0 埋め</div>

```rust
// 右寄せで0埋め
println!("{number:0>5}", number=1); // 00001
// 左寄せで0埋め
println!("{number:0<5}", number=1); // 10000
```

<div class="subtitle2">幅を引数で指定する</div>

```rust
// width$ のように $ を付けると、幅を引数で指定できる
println!("{number:0>width$}", number=1, width=5);
```

<div class="subtitle2">中央寄せ・埋める文字の指定</div>

```rust
println!("[{:^7}]", "ab");  // [  ab   ] 中央寄せ
println!("[{:*^9}]", "ab"); // [***ab****] * で埋めて中央寄せ
println!("[{:<5}]", "ab");  // [ab   ] 左寄せ
```

<div class="subtitle2">0 埋めの簡易形</div>

```rust
println!("{:05}", 42);  // 00042 (数値は 0 埋めを簡単に書ける)
println!("{:05}", -42); // -0042 (符号を含めて5桁)
```

<div class="subtitle2">小数点以下の桁数</div>

```rust
println!("{:.2}", 3.14159);  // 3.14
println!("{:8.3}", 3.14159); // "   3.142" (全体で8桁、小数点以下3桁)
```

<div class="subtitle2">進数のプレフィックス・符号・指数表記</div>

```rust
println!("{:#x}", 255);    // 0xff
println!("{:#010b}", 5);   // 0b00000101 (プレフィックスを含めて10桁)
println!("{:+}", 5);       // +5
println!("{:e}", 1234.5);  // 1.2345e3
```

<div class="subtitle2">デバッグ出力</div>

`Debug` を実装した型は `{:?}` で、`{:#?}` なら整形して出力できる (<a href="#macro">マクロ</a> の `fmt::Debug` を参照)。

```rust
println!("{:?}", "a\nb");     // "a\nb" (文字列は引用符付きで、エスケープされる)
println!("{:?}", vec![1, 2]); // [1, 2]
println!("{:?}", Some(3));    // Some(3)
```

<div class="subtitle2">波括弧そのものを出力する</div>

{% raw %}
```rust
println!("{{}}"); // {}
```
{% endraw %}

---

## 構造体 <a id="struct" data-name="構造体"></a>

構造体は複数の値に名前を付けて(フィールド)保持するための型で、定義とインスタンスの生成を別々に行う。

インスタンスが可変になるかどうかは `mut` キーワードで決まり、インスタンス全体が可変となる。一部のフィールドのみを可変にすることはできない。

### 定義

```rust
struct User {
    active: bool,
    username: String,
    email: String,
    sign_in_count: u64,
}
```

`#[derive(Debug)]` を付けると `{:?}` で内容を出力できる (<a href="#macro">マクロ</a> を参照)。

### 生成

```rust
fn main() {
    let mut user1 = User {
        active: true,
        username: String::from("some_username123"),
        email: String::from("someone@example.com"),
        sign_in_count: 1,
    };
}
```

### アクセス

```rust
user1.email = String::from("anotheremail@example.com");
```

### フィールド初期化省略記法

仮引数とフィールド名が同じ場合はフィールド初期化省略ができる。

```rust
fn build_user(email: String, username: String) -> User {
    User {
        active: true,
        username,
        email,
        sign_in_count: 1,
    }
}
```

### 構造体更新記法

このように <span class="code-like">..user1</span> で、残りのフィールドを別のインスタンスから引き継げる。

```rust
let user2 = User {
    email: String::from("another@example.com"),
    ..user1
};
```

<pre><code class="tips">..user1 で String などヒープ上のフィールドを引き継ぐとムーブされるため、user1 は部分的にムーブされた状態になり、全体としては使えなくなる。
Copy 型のフィールドだけを引き継ぐ場合は、user1 を引き続き使える。</code></pre>

### タプル構造体

タプル構造体は、タプル全体に名前を付け、そのタプルを他のタプルとは異なる型にしたいが、各フィールドに名前を与えるのは冗長な場合などに有効。

```rust
struct Color(i32, i32, i32);
struct Point(i32, i32, i32);

fn main() {
    let black = Color(0, 0, 0);
    let origin = Point(0, 0, 0);
}
// このblackとoriginは型が異なる
```

### ユニット様構造体

一切フィールドを持たない構造体も定義でき、ある型にトレイトを実装するが、型自体に保持させるデータがない場合に有用。

```rust
struct AlwaysEqual;

fn main() {
    let subject = AlwaysEqual;
}
```

### メソッド

メソッドの呼び出し方や関連関数については、<a href="#function">関数 / メソッド</a> も参照。

```rust
#[derive(Debug)]
struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    fn area(&self) -> u32 { // インスタンスに関連づいているため &self と書く
        self.width * self.height
    }
}
```

---

## enum <a id="enum-tag" data-name="enum"></a>

IP アドレスのように、複数の種類 (IPv4 と IPv6) のうちのいずれか1つの値を持つものを表現するには、enum が適している。

### 宣言

```rust
enum IpAddrKind {
    V4,
    V6,
}
```

### 生成

```rust
let four = IpAddrKind::V4;
let six = IpAddrKind::V6;
```

### enum にデータを持たせる

enum はバリアント (列挙子) に加えて直接データを持てる。

```rust
enum IpAddr {
    V4(u8, u8, u8, u8),
    V6(String),
}

let home = IpAddr::V4(127, 0, 0, 1);

let loopback = IpAddr::V6(String::from("::1"));
```

enum のバリアントには、構造体のような名前付きフィールドや、タプル形式のデータも持たせられる。

```rust
enum Message {
    Quit,
    Move { x: i32, y: i32 },
    Write(String),
    ChangeColor(i32, i32, i32),
}
```

### 値を持たない enum と整数

データを持たないバリアントだけの enum は、`as` で整数に変換できる。`==` で比較したい場合は `PartialEq` が必要。

```rust
#[derive(Debug, Clone, Copy, PartialEq)]
enum Color {
    Red = 1, // 値を明示できる (省略すると、直前の値 + 1。最初は 0)
    Green = 2,
    Blue = 4,
}

let n = Color::Green as i32;         // 2
let same = Color::Red == Color::Red; // true
```

### メソッド

enum は構造体と同様にメソッドを定義できる。

```rust
impl Message {
    fn call(&self) {
        // メソッド本体はここで定義
    }
}

let m = Message::Write(String::from("hello"));
m.call();
```

---

## Option と Result <a id="option-result" data-name="Option と Result"></a>

Rust には `null` も例外もない。代わりに「値がないかもしれない」「失敗するかもしれない」を**型**で表現し、中身を使う前に確認することをコンパイラが強制する。

| 型 | 表すもの | 値がある / 成功 | 値がない / 失敗 | 使用例 |
| --- | --- | --- | --- | --- |
| `Option<T>` | 値の有無 | `Some(T)` | `None` | 検索、配列の `get`、省略可能な項目 |
| `Result<T, E>` | 処理の成否 | `Ok(T)` | `Err(E)` | ファイル操作、パース、通信 |

「ないのが普通にあり得る」なら `Option`、「なぜ失敗したかを呼び出し元に伝えたい」なら `Result` を選ぶ。

### Option

Option は、何らかの値を持つ、または何もない状態を表現する enum。<br>
prelude に含まれているため、明示的に Option:: と書かなくても Some と None を使える。

```rust
enum Option<T> {
    Some(T),
    None,
}
```

```rust
let some_number = Some(5);             // Option<i32>
let no_number: Option<i32> = None;     // None だけでは T を推論できないので注釈する

let v = vec![10, 20, 30];
assert_eq!(v.get(1), Some(&20));       // 範囲内
assert_eq!(v.get(9), None);            // 範囲外でもパニックしない
assert_eq!("hello".find('l'), Some(2));
assert_eq!(10_u32.checked_sub(20), None); // 桁あふれを None で表す
```

`Option<i32>` と `i32` は別の型なので、そのまま足し算などはできない。必ず中身を取り出す (または包んだまま操作する) 必要がある。

<pre><code class="tips">参照や Box を包んだ Option は、サイズが増えない。
Option&lt;&amp;T&gt; や Option&lt;Box&lt;T&gt;&gt; は、None を「ヌルのビット列」で表すため、ポインタ1個分で済む (ニッチ最適化)。</code></pre>

### Result

Result は、結果の値を持つ、または失敗して error を持つ状態を表現する enum。<br>
prelude に含まれているため、明示的に Result:: と書かなくても Ok と Err を使える。

```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

```rust
fn divide(a: i32, b: i32) -> Result<i32, String> {
    if b == 0 {
        return Err("0 では割れません".to_string());
    }
    Ok(a / b)
}

assert_eq!(divide(10, 2), Ok(5));
assert!(divide(1, 0).is_err());

let n: Result<i32, std::num::ParseIntError> = "123".parse();
assert_eq!(n, Ok(123));
```

`Result` には `#[must_use]` が付いているため、戻り値を無視するとコンパイラが警告する。意図して捨てる場合は `let _ = ...;` と書く。

標準ライブラリには、`E` を固定した型エイリアスがある。例えば `std::io::Result<T>` は `Result<T, std::io::Error>` のこと。

### 状態を調べる

中身を取り出さずに、`bool` で状態だけを調べる。

| Option | Result | true になる条件 |
| --- | --- | --- |
| `is_some()` | `is_ok()` | 値がある / 成功 |
| `is_none()` | `is_err()` | 値がない / 失敗 |
| `is_some_and(f)` | `is_ok_and(f)` | 値があり、中身が条件を満たす (Rust 1.70 以降) |
| `is_none_or(f)` | (なし) | 値がないか、中身が条件を満たす (Rust 1.82 以降) |
| (なし) | `is_err_and(f)` | 失敗で、エラーが条件を満たす (Rust 1.70 以降) |

```rust
let age: Option<u32> = Some(20);
assert!(age.is_some_and(|a| a >= 18));
assert!(age.is_none_or(|a| a < 100));

// パターンで判定したい場合は matches! マクロ
assert!(matches!(age, Some(18..=29)));
```

### パターンマッチで取り出す

`match` はすべてのケースの記述が必須なので、書き忘れがない。

```rust
let res: Result<u16, std::num::ParseIntError> = "8080".parse::<u16>();

match res {
    Ok(port) if port < 1024 => println!("特権ポート: {port}"),
    Ok(port) => println!("ポート: {port}"),
    Err(e) => println!("数値ではありません: {e}"),
}
```

片方のケースだけ必要なら `if let`、「取り出せなければ抜ける」なら `let else` が使える。

```rust
fn greet(name: Option<&str>) -> String {
    // else 側は return / break / continue / panic! などで必ず抜ける
    let Some(name) = name else {
        return "名無しさん、こんにちは".to_string();
    };
    // 以降、name は &str (ネストが深くならない)
    format!("{name}さん、こんにちは")
}

assert_eq!(greet(Some("しん")), "しんさん、こんにちは");
assert_eq!(greet(None), "名無しさん、こんにちは");
```

### メソッドで取り出す

| 手法 | Option | Result | 備考 |
| --- | --- | --- | --- |
| 強制取り出し | `opt.unwrap()` | `res.unwrap()` | `None` / `Err` の場合はパニックする。テストやプロトタイプ以外は非推奨 |
| メッセージ付き | `opt.expect("msg")` | `res.expect("msg")` | パニック時のメッセージを指定できる |
| エラー側を取り出す | (なし) | `res.unwrap_err()` / `res.expect_err("msg")` | `Ok` の場合はパニックする。主にテストで使う |
| デフォルト値 | `opt.unwrap_or(x)` | `res.unwrap_or(x)` | 失敗時に代わりの値を使う |
| デフォルト値 (遅延評価) | `opt.unwrap_or_else(\|\| f())` | `res.unwrap_or_else(\|e\| f(e))` | 必要な場合だけクロージャで作る (`Result` は `e` を受け取れる) |
| 型の `Default` 値 | `opt.unwrap_or_default()` | `res.unwrap_or_default()` | `0` や空文字列など、その型の既定値を使う |

```rust
let port: u16 = "abc".parse().unwrap_or(8080);
assert_eq!(port, 8080);

let count: i32 = "".parse().unwrap_or_default();
assert_eq!(count, 0);

let len = "abc".parse::<usize>().unwrap_or_else(|_| "abc".len());
assert_eq!(len, 3);
```

`unwrap_or(x)` の `x` は、`Some` のときでも**先に評価される**。関数呼び出しやメモリ確保を伴う値は `unwrap_or_else` にする (`ok_or` と `ok_or_else`、`map_or` と `map_or_else`、`or` と `or_else` も同じ関係)。

`expect` のメッセージは、「失敗した内容」より「成功するはずだと考えた理由」を書くと、原因を追いやすい。

```rust
let home: std::net::IpAddr = "127.0.0.1"
    .parse()
    .expect("固定の文字列なので、必ず IP アドレスとして解釈できる");
```

### 値を包んだまま操作する

取り出さずに中身を加工する。`None` / `Err` のときは何もせず、そのまま後ろへ流れる。

| メソッド | 対象 | 説明 |
| --- | --- | --- |
| `map(f)` | 両方 | `Some` / `Ok` の中身を変換する |
| `map_err(f)` | Result | `Err` の中身だけを変換する |
| `map_or(x, f)` | 両方 | 変換して取り出す。失敗側なら `x` |
| `map_or_else(d, f)` | 両方 | 変換して取り出す。失敗側なら `d` の結果 |
| `and_then(f)` | 両方 | `f` も `Option` / `Result` を返す場合に使う (ネストを防ぐ) |
| `filter(f)` | Option | 条件を満たさなければ `None` にする |
| `inspect(f)` | 両方 | 値を変えずに中身を覗く。ログ出力向き (Rust 1.76 以降) |
| `inspect_err(f)` | Result | `Err` の中身を覗く (Rust 1.76 以降) |
| `flatten()` | Option | `Option<Option<T>>` を `Option<T>` にする |

```rust
let n = Some(4);
assert_eq!(n.map(|x| x * 2), Some(8));
assert_eq!(n.map_or(0, |x| x * 2), 8);
assert_eq!(n.filter(|x| x % 2 == 1), None);
assert_eq!(Some(Some(1)).flatten(), Some(1));

let r: Result<i32, String> = "21"
    .parse::<i32>()
    .inspect_err(|e| eprintln!("パース失敗: {e}"))
    .map(|x| x * 2)
    .map_err(|e| e.to_string());
assert_eq!(r, Ok(42));
```

#### map と and_then の違い

クロージャが「普通の値」を返すなら `map`、「`Option` / `Result`」を返すなら `and_then` を使う。

```rust
fn half(x: i32) -> Option<i32> {
    if x % 2 == 0 { Some(x / 2) } else { None }
}

assert_eq!(Some(8).map(half), Some(Some(4)));  // 二重になる
assert_eq!(Some(8).and_then(half), Some(4));   // 平らになる
assert_eq!(Some(6).and_then(half).and_then(half), None); // 途中で失敗したら以降は実行されない
```

### 組み合わせる

2つの `Option` / `Result` から、1つを作る。

| メソッド | 対象 | 結果 |
| --- | --- | --- |
| `a.and(b)` | 両方 | `a` が成功なら `b`、失敗なら `a` の失敗 |
| `a.or(b)` | 両方 | `a` が成功なら `a`、失敗なら `b` |
| `a.or_else(f)` | 両方 | `a` が失敗のときだけ `f` で代わりを作る |
| `a.xor(b)` | Option | どちらか片方だけが `Some` なら、それを返す |
| `a.zip(b)` | Option | 両方 `Some` なら `Some((x, y))` |

```rust
let cli: Option<u16> = None;
let file: Option<u16> = Some(3000);

// 優先順位: コマンドライン → 設定ファイル → 既定値
let port = cli.or(file).unwrap_or(8080);
assert_eq!(port, 3000);

assert_eq!(Some(1).and(Some("a")), Some("a"));
assert_eq!(Some(1).xor(None::<i32>), Some(1));
assert_eq!(Some(1).xor(Some(2)), None);
assert_eq!(Some(3).zip(Some('x')), Some((3, 'x')));
```

### 所有権を奪わずに使う

`unwrap` や `map` は `self` を受け取るため、`String` などを包んでいると中身がムーブされる。参照に変換してから操作すると、元の値が残る。

| メソッド | 変換 |
| --- | --- |
| `as_ref()` | `&Option<T>` → `Option<&T>` |
| `as_mut()` | `&mut Option<T>` → `Option<&mut T>` |
| `as_deref()` | `&Option<String>` → `Option<&str>` (`Deref` の先の参照にする) |
| `as_deref_mut()` | `&mut Option<String>` → `Option<&mut str>` |
| `copied()` | `Option<&T>` → `Option<T>` (`T: Copy`) |
| `cloned()` | `Option<&T>` → `Option<T>` (`T: Clone`) |

`as_ref()` などは `Result` にもあり、`Ok` と `Err` の両方が参照になる。

```rust
let name: Option<String> = Some("rust".to_string());

let len = name.as_ref().map(|s| s.len()); // name はムーブされない
assert_eq!(len, Some(4));
assert_eq!(name.as_deref(), Some("rust")); // &str と比較できる
assert!(name.is_some());                   // まだ使える

let first: Option<i32> = [1, 2, 3].first().copied(); // Option<&i32> → Option<i32>
assert_eq!(first, Some(1));
```

`match` でも、`&name` を対象にすれば中身は参照として束縛される。

### Option の中身を書き換える

`&mut self` を受け取るメソッド。構造体のフィールドに持った `Option` を操作するときによく使う。

| メソッド | 動作 |
| --- | --- |
| `take()` | 中身を取り出して、元は `None` にする |
| `take_if(f)` | 条件を満たすときだけ取り出す (Rust 1.80 以降) |
| `replace(x)` | `Some(x)` に置き換えて、古い値を返す |
| `insert(x)` | `x` を入れて、中身の `&mut T` を返す (古い値は捨てる) |
| `get_or_insert(x)` | `None` なら `x` を入れて、中身の `&mut T` を返す |
| `get_or_insert_with(f)` | 同上。値は必要なときだけ `f` で作る |

```rust
let mut slot = Some(1);
assert_eq!(slot.take(), Some(1));
assert_eq!(slot, None);

assert_eq!(slot.replace(2), None);
assert_eq!(slot.take_if(|v| *v > 10), None); // 条件を満たさないので残る
assert_eq!(slot, Some(2));

// 初回だけ作る (キャッシュ)
let mut cache: Option<String> = None;
let value = cache.get_or_insert_with(|| "重い計算の結果".to_string());
value.push('!');
assert_eq!(cache.as_deref(), Some("重い計算の結果!"));
```

`&mut self` の中では、フィールドの値を直接ムーブして取り出せない。そこで `take()` が役立つ (連結リストの付け替え、`JoinHandle` の `join` など)。

```rust
struct Worker {
    handle: Option<std::thread::JoinHandle<()>>,
}

impl Worker {
    fn stop(&mut self) {
        // self.handle の所有権を取り出し、None を残す
        if let Some(h) = self.handle.take() {
            h.join().unwrap();
        }
    }
}

let mut w = Worker { handle: Some(std::thread::spawn(|| {})) };
w.stop();
w.stop(); // 2回目は何もしない
```

### ?演算子による伝播

`?` は「成功なら中身を取り出し、失敗ならその場で関数から返る」演算子。

| 場所 | 動作 |
| --- | --- |
| `Option` を返す関数内 | `None` だったら `return None;` |
| `Result` を返す関数内 | `Err` だったら `return Err(From::from(e));` |

```rust
fn last_char_of_first_line(text: &str) -> Option<char> {
    text.lines().next()?.chars().last()
}

assert_eq!(last_char_of_first_line("abc\ndef"), Some('c'));
assert_eq!(last_char_of_first_line(""), None);
```

#### エラー型の自動変換

`?` は返す前に `From::from` を呼ぶ。そのため、`From` を実装しておけば、異なる種類のエラーを1つの型にまとめられる。

```rust
#[derive(Debug)]
enum ConfigError {
    Io(std::io::Error),
    Parse(std::num::ParseIntError),
}

impl From<std::io::Error> for ConfigError {
    fn from(e: std::io::Error) -> Self {
        ConfigError::Io(e)
    }
}

impl From<std::num::ParseIntError> for ConfigError {
    fn from(e: std::num::ParseIntError) -> Self {
        ConfigError::Parse(e)
    }
}

fn read_port(path: &str) -> Result<u16, ConfigError> {
    let text = std::fs::read_to_string(path)?; // io::Error → ConfigError
    let port = text.trim().parse()?;           // ParseIntError → ConfigError
    Ok(port)
}

assert!(matches!(read_port("存在しないファイル"), Err(ConfigError::Io(_))));
```

エラー型の設計 (`Box<dyn Error>`、`thiserror`、`anyhow`) は、「CLI でよく使うエコシステム」の章の「エラーハンドリング」を参照。

#### main で ? を使う

`main` も `Result` を返せる。`Err` を返すと、内容が `Debug` 形式で標準エラーに出力され、終了コードが失敗になる。

```rust
fn main() -> Result<(), Box<dyn std::error::Error>> {
    let n: i32 = "42".parse()?;
    println!("{n}");
    Ok(())
}
```

#### 型が違うときはそろえる

`Option` を返す関数の中で `Result` に `?` は使えない (逆も同様)。`ok_or()` や `ok()` で型をそろえる。

```rust
fn first_number(text: &str) -> Result<i32, String> {
    let word = text
        .split_whitespace()
        .next()
        .ok_or("入力が空です")?; // Option → Result (&str は String に変換される)
    word.parse::<i32>().map_err(|e| format!("{word}: {e}"))
}

assert_eq!(first_number("10 20"), Ok(10));
assert_eq!(first_number(""), Err("入力が空です".to_string()));
```

ディレクトリの走査のように、要素ごとに `Result` が返る場合にも `?` を使う。

<pre><code class="tips">for entry in fs::read_dir(".")? {
    let entry = entry?; // ここで Result をはがす (Err なら return Err(e))
    println!("{:?}", entry.path());
}</code></pre>

### 相互に変換

| メソッド | 変換 |
| --- | --- |
| `res.ok()` | `Result<T, E>` → `Option<T>` (エラーは破棄) |
| `res.err()` | `Result<T, E>` → `Option<E>` (成功値は破棄) |
| `opt.ok_or(err)` | `Option<T>` → `Result<T, E>` |
| `opt.ok_or_else(f)` | 同上 (エラー値は `None` のときだけ作る) |
| `transpose()` | `Option<Result<T, E>>` ⇄ `Result<Option<T>, E>` |

#### Result から Option へ

<span class="code-like">ok()</span>: エラーの内容は破棄される。

```rust
let success: Result<i32, &str> = Ok(42);
let failure: Result<i32, &str> = Err("エラー発生");

assert_eq!(success.ok(), Some(42));
assert_eq!(failure.ok(), None); // 破棄される
assert_eq!(failure.err(), Some("エラー発生"));
```

#### Option から Result へ

None だった場合にはエラー (err) を指定する必要がある。

<span class="code-like">ok_or()</span>: エラー値を直接渡す。`&str` (リテラル) などの安価な値でよい。

```rust
let empty_num: Option<i32> = None;

let res: Result<i32, &str> = empty_num.ok_or("値が空です");

assert_eq!(res, Err("値が空です"));
```

<span class="code-like">ok_or_else()</span>: エラー値の生成にコストがかかる場合 (`String` の生成など) に、`None` のときだけクロージャで生成する。

```rust
let empty_num: Option<i32> = None;

// None のときだけ String が生成される (無駄なメモリ確保を防ぐ)
let res = empty_num.ok_or_else(|| format!("エラーが発生しました: {}", 404));

assert_eq!(res, Err("エラーが発生しました: 404".to_string()));
```

#### transpose で内と外を入れ替える

「省略可能だが、指定されていたら正しい値でなければならない」という場合に便利。`?` と組み合わせて使う。

```rust
fn parse_limit(arg: Option<&str>) -> Result<Option<u32>, std::num::ParseIntError> {
    arg.map(|s| s.parse::<u32>()) // Option<Result<u32, _>>
        .transpose()              // Result<Option<u32>, _>
}

assert_eq!(parse_limit(None), Ok(None));       // 未指定は正常
assert_eq!(parse_limit(Some("5")), Ok(Some(5)));
assert!(parse_limit(Some("x")).is_err());      // 不正な値はエラー
```

### イテレータと組み合わせる

`Option` は「要素が0個か1個の列」としても扱える。

#### 成功したものだけ集める

```rust
let inputs = ["1", "two", "3"];

let nums: Vec<i32> = inputs.iter().filter_map(|s| s.parse().ok()).collect();
assert_eq!(nums, [1, 3]);

let opts = [Some(1), None, Some(3)];
let values: Vec<i32> = opts.into_iter().flatten().collect();
assert_eq!(values, [1, 3]);
```

`filter_map(|s| s.parse().ok())` はエラーを黙って捨てる。失敗を見逃してはいけない場合は、次の方法を使う。

#### 1つでも失敗したら全体を失敗にする

`collect` の行き先を `Result<Vec<_>, _>` や `Option<Vec<_>>` にする。最初の失敗で打ち切られる。

```rust
let ok: Result<Vec<i32>, _> = ["1", "2"].iter().map(|s| s.parse::<i32>()).collect();
assert_eq!(ok, Ok(vec![1, 2]));

let ng: Result<Vec<i32>, _> = ["1", "x"].iter().map(|s| s.parse::<i32>()).collect();
assert!(ng.is_err());

let all: Option<Vec<i32>> = [Some(1), None].into_iter().collect();
assert_eq!(all, None);

// 合計も同じ
let total: Option<i32> = [Some(1), Some(2)].into_iter().sum();
assert_eq!(total, Some(3));
```

#### 成功と失敗を分ける

```rust
let (oks, errs): (Vec<_>, Vec<_>) = ["1", "x", "3"]
    .iter()
    .map(|s| s.parse::<i32>())
    .partition(|r| r.is_ok());

let oks: Vec<i32> = oks.into_iter().flatten().collect(); // Result も flatten できる
let errs: Vec<_> = errs.into_iter().filter_map(|r| r.err()).collect();

assert_eq!(oks, [1, 3]);
assert_eq!(errs.len(), 1);
```

### 使い分けの目安

| やりたいこと | 書き方 |
| --- | --- |
| 呼び出し元に失敗を任せる | `?` |
| 失敗なら代わりの値で続ける | `unwrap_or` / `unwrap_or_else` / `unwrap_or_default` |
| 失敗なら早めに抜ける | `let else` |
| 成功・失敗で別々の処理をする | `match` |
| 成功のときだけ何かする | `if let` |
| 中身を加工して次へ渡す | `map` / `and_then` |
| 起きたらバグなので停止する | `expect` |

`unwrap` / `expect` は「ここで失敗するならプログラムが間違っている」場面に限る。ユーザー入力、ファイル、通信のように、実行時の状況で失敗するものは `Result` で返す。

---

## collections <a id="collections" data-name="collections"></a>

Rust の標準コレクション。

| Rust | 用途 | C++ |
| --- | --- | --- |
| `Vec<T>` | 可変長配列 | `std::vector<T>` |
| `VecDeque<T>` | 両端キュー | `std::deque<T>` |
| `LinkedList<T>` | 双方向リスト | `std::list<T>` |
| `HashMap<K, V>` | ハッシュマップ | `std::unordered_map<K, V>` |
| `BTreeMap<K, V>` | 木構造マップ | `std::map<K, V>` |
| `HashSet<T>` | ハッシュ集合 | `std::unordered_set<T>` |
| `BTreeSet<T>` | 木構造集合 | `std::set<T>` |
| `BinaryHeap<T>` | 優先度付きキュー | `std::priority_queue<T>` |

迷ったらまず `Vec` と `HashMap` を使う。`LinkedList` はほとんどの場合 `Vec` や `VecDeque` で足りるため、出番は少ない。

---

### Vec

ベクタは同じ型の値を動的にかつメモリ上で隣り合った形で保持できるコレクション。

#### 生成

- 空のベクタを生成
    ```rust
    let mut v: Vec<i32> = Vec::new();
    ```
- 初期値を与える
    ```rust
    let v = vec![1, 2, 3]; // 要素の値から型が推論される
    ```
- 型推論
    ```rust
    let v: Vec<_> = (1..3).collect();
    ```
- ターボフィッシュ + 型推論
    ```rust
    fn process_data(data: Vec<i32>) {
        // データを受け取って何かする関数
    }
    fn main() {
        // 変数に入れれば推論できるが、行数が増える
        // let v: Vec<_> = (1..5).collect();
        // process_data(v);
        // メソッドチェーンでターボフィッシュを使えば1行で書ける
        process_data((1..5).collect::<Vec<_>>());
    }
    ```

ターボフィッシュ (`::<>`) の構文については <a href="#turbofish">ジェネリクス</a> を参照。

#### アクセス

- インデックスでアクセス
    ```rust
    let v = vec![1, 2, 3, 4, 5];
    let third: &i32 = &v[2]; // 範囲外アクセスはパニックとなる
    println!("The third element is {third}");
    ```
- get メソッドでアクセス
    ```rust
    let third: Option<&i32> = v.get(2); // Optionで返される
    match third {
        Some(third) => println!("The third element is {third}"),
        None => println!("There is no third element."),
    }
    ```

#### 値の追加

```rust
let mut v = Vec::new();

v.push(5);
v.push(6);
v.push(7);
```

#### 値の削除・更新

```rust
let mut v = vec![1, 2, 3, 4, 5];

let last = v.pop();        // Some(5) (末尾を取り出す。空なら None)
let second = v.remove(1);  // 2 (指定位置の要素を削除して返す。後ろの要素は前に詰まる)
v.insert(1, 10);           // [1, 10, 3, 4]
v[0] = 100;                // [100, 10, 3, 4] (インデックスで代入。範囲外はパニック)
v.retain(|&x| x > 3);      // [100, 10, 4] (条件を満たす要素だけ残す)
v.clear();                 // []
```

#### 走査

```rust
let mut v = vec![1, 2, 3];

for x in &v {
    println!("{x}");      // 借用して読む
}

for x in &mut v {
    *x *= 2;              // 可変借用して書き換える
}

for (i, x) in v.iter().enumerate() {
    println!("{i}: {x}"); // インデックス付き
}
```

#### よく使うメソッド

| メソッド | 説明 |
| --- | --- |
| `len()` / `is_empty()` | 要素数 / 空かどうか |
| `contains(&x)` | 要素を含むか |
| `first()` / `last()` | 先頭 / 末尾の要素 (`Option<&T>`) |
| `extend(iter)` | イテレータの要素をすべて追加する |
| `sort()` / `sort_by_key(f)` | 並べ替える (`f64` の並べ替えは「std::cmp」を参照) |
| `dedup()` | 連続する重複を取り除く (先に `sort()` しておく) |
| `windows(n)` / `chunks(n)` | 長さ n のスライスを、1つずつずらしながら / n 個ずつ区切って返す |
| `drain(range)` | 範囲の要素を取り除きながら取り出す |
| `Vec::with_capacity(n)` | n 要素分の容量を先に確保して作る (再アロケーションを減らせる) |

---

### HashMap

型 `HashMap<K, V>` は、K 型のキーと V 型の値の対応関係を、ハッシュ関数を使用して保持する。

#### 生成

```rust
use std::collections::HashMap;

let mut scores = HashMap::new();

scores.insert(String::from("Blue"), 10);
scores.insert(String::from("Yellow"), 50);
```

配列やイテレータからも作れる。

```rust
use std::collections::HashMap;

// 配列から作る
let scores = HashMap::from([("Blue", 10), ("Yellow", 50)]);

// イテレータから作る (キーと値のペアを collect する)
let teams = vec!["Blue", "Yellow"];
let points = vec![10, 50];
let scores: HashMap<_, _> = teams.into_iter().zip(points).collect();
```

#### アクセス

```rust
use std::collections::HashMap;

let scores = HashMap::from([("Blue", 10), ("Yellow", 50)]);

let blue = scores.get("Blue"); // Option<&i32>: Some(&10)
let red = scores.get("Red");   // None (キーがなければ None)

// 値がなければデフォルト値を使う
let n = scores.get("Red").copied().unwrap_or(0); // 0

// インデックスでもアクセスできるが、キーがなければパニックする
println!("{}", scores["Blue"]); // 10

println!("{}", scores.contains_key("Blue")); // true
println!("{}", scores.len());                // 2
```

<pre><code class="tips">Vec と同様に、存在しないかもしれない値には get() を使う。
キーの型が String でも、get("Blue") のように &str で検索できる。</code></pre>

#### 値の追加・更新

`insert()` は、キーがなければ追加し、あれば値を上書きする。上書きした場合は古い値が返る。

```rust
let mut scores = HashMap::new();

scores.insert("Blue", 10);               // None (新規追加)
let old = scores.insert("Blue", 25);     // Some(10) (上書きされ、古い値が返る)
```

#### entry

`entry()` を使うと、「キーがなければ追加、あれば何もしない (または更新する)」という処理を、キーの検索1回で書ける。

| メソッド | 説明 |
| --- | --- |
| `or_insert(v)` | キーがなければ `v` を挿入する。どちらの場合も、値への `&mut V` を返す |
| `or_insert_with(f)` | キーがなければ `f()` の結果を挿入する (値の生成コストが高い場合) |
| `or_default()` | キーがなければ `V::default()` を挿入する |
| `and_modify(f)` | キーがあれば `f` で値を更新する (`or_insert` と組み合わせる) |

```rust
let mut scores = HashMap::new();
scores.insert("Blue", 10);

scores.entry("Blue").or_insert(50);   // 既にあるので何もしない (10 のまま)
scores.entry("Yellow").or_insert(50); // なければ挿入する

// 値を更新する (or_insert が返す &mut V を使う)
let count = scores.entry("Red").or_insert(0);
*count += 1;

// 「あれば更新、なければ挿入」を1行で書く
scores.entry("Blue").and_modify(|v| *v += 10).or_insert(10); // Blue は 20
```

単語の出現回数を数える定番の書き方。

```rust
use std::collections::HashMap;

let text = "hello world hello";
let mut count: HashMap<&str, i32> = HashMap::new();

for word in text.split_whitespace() {
    *count.entry(word).or_insert(0) += 1;
}
// {"hello": 2, "world": 1} (順序は不定)
```

`or_default()` を使うと、値が `Vec` のグループ分けも簡潔に書ける。

```rust
use std::collections::HashMap;

let words = ["apple", "avocado", "banana", "blueberry", "cherry"];
let mut groups: HashMap<char, Vec<&str>> = HashMap::new();

for word in words {
    let initial = word.chars().next().unwrap();
    groups.entry(initial).or_default().push(word);
}
// {'a': ["apple", "avocado"], 'b': ["banana", "blueberry"], 'c': ["cherry"]}
```

#### 削除

`remove()` は、削除した値を `Option` で返す。キーがなければ `None` を返す。

```rust
let mut scores = HashMap::from([("Blue", 10), ("Yellow", 50)]);

let removed = scores.remove("Blue"); // Some(10)
let none = scores.remove("Red");     // None
```

#### 走査

```rust
let mut scores = HashMap::from([("Blue", 10), ("Yellow", 50)]);

// キーと値を借用して走査する
for (key, value) in &scores {
    println!("{key}: {value}");
}

// 値を書き換えながら走査する
for value in scores.values_mut() {
    *value += 1;
}

let keys: Vec<_> = scores.keys().collect();     // キーだけ
let values: Vec<_> = scores.values().collect(); // 値だけ
```

| 書き方 | 説明 |
| --- | --- |
| `for (k, v) in &map` | キーと値を借用する (`map` はその後も使える) |
| `for (k, v) in &mut map` | キーは借用、値は可変借用する |
| `for (k, v) in map` | キーと値をムーブする (`map` はその後使えない) |

<pre><code class="caution">HashMap の走査順は不定で、実行のたびに変わることがある。
順序が必要な場合は、BTreeMap を使うか、キーを collect して sort() してから走査する。</code></pre>

#### 所有権とキーの条件

`String` のように所有権を持つ値は、`insert()` でマップにムーブされる。

```rust
let key = String::from("Blue");
let mut map = HashMap::new();
map.insert(key, 10);
// println!("{key}"); // ❌ key は map にムーブされたため使えない
```

参照 (`&str` など) をキーや値にすることもできるが、その場合は参照先がマップより長く生きている必要がある。

キーの型は `Eq` と `Hash` を実装している必要がある。`f64` は `Eq` を実装しないため、そのままではキーにできない。自作の型は `#[derive(PartialEq, Eq, Hash)]` で実装できる。

---

### その他のコレクション

| 型 | 特徴 |
| --- | --- |
| `HashSet<T>` | 重複のない集合。`contains` が高速。`union` / `intersection` / `difference` で集合演算ができる |
| `BTreeMap<K, V>` | キーの順に並んだマップ。走査するとキー順になる。範囲検索 (`range`) もできる |
| `VecDeque<T>` | 両端への追加・削除が高速 (`push_back` / `pop_front` など)。キューとして使う |
| `BinaryHeap<T>` | 最大の要素を効率よく取り出せる。最小値を取り出したい場合は `Reverse` で包む |

```rust
use std::collections::{BTreeMap, HashSet, VecDeque};

let mut set = HashSet::new();
println!("{}", set.insert(1)); // true (新しく追加された)
println!("{}", set.insert(1)); // false (既にあるので追加されない)

let mut tree = BTreeMap::new();
tree.insert("b", 2);
tree.insert("a", 1);
for (k, v) in &tree {
    println!("{k}: {v}"); // a: 1 → b: 2 の順 (キー順)
}

let mut queue = VecDeque::new();
queue.push_back(1);
queue.push_back(2);
println!("{:?}", queue.pop_front()); // Some(1) (先に入れたものから出る)
```

---

## 所有権 <a id="ownership" data-name="所有権"></a>

Rust の所有権には3つのルールがある。

1. すべての値には、所有者となる変数がある
2. 所有者は同時に1つだけ
3. 所有者がスコープを抜けると、値は破棄される

`Copy` を実装していない型 (`String` や `Vec` など) は、他の変数への代入や関数の呼び出しによって所有権がムーブされる。

```rust
let s1 = String::from("hello");
let s2 = s1; // helloの所有権がムーブ
// println!("{s1}"); // error: ムーブ済みのため使えない
```

ムーブではなく複製したい場合は、`clone()` で明示的に複製する (<a href="#trait">トレイト</a> の Clone を参照)。

### 引数の渡し方

Rust は大別して3パターンの引数の渡し方がある。

- 値渡し (move)
    ```rust
    fn func(s: String) {
        // s の所有権はここ
    }
    ```
    所有権が関数側に移動して、呼び出し元ではこの変数はもう使えない。<br>
    `Copy` 型 (`i32`, `bool` など) は所有権が移動せず、コピーが渡される。
- 参照渡し (不変参照)
    ```rust
    fn func(s: &str) {
        // ReadOnly
    }
    ```
    所有権は移動せずに、変数の値は書き換えできないが、同時に複数渡せる。<br>
    文字列を読むだけの引数は、`&String` ではなく `&str` で受け取るのが慣例。`&String` を渡しても自動で `&str` に変換される。
- 可変参照渡し
    ```rust
    fn f(s: &mut String) {
        s.push_str("!");
    }
    ```
    所有権は移動せずに、変数の値を書き換えできるが、同時に渡せるのはひとつだけで、不変参照も同時にはできない。

### スライス

スライスにより、コレクション全体ではなく、連続した要素の一部を参照できる。<br>
スライスは参照の一種であり、所有権を持たない。

```rust
let s = String::from("hello world");

let hello = &s[0..5];  // スライス
let world = &s[6..11]; // スライス
```

- 2連ピリオド (`..`) の前に添え字を書かなければ、これらは等価。
    ```rust
    let slice = &s[0..2];
    let slice = &s[..2];
    ```

- 同様に末尾を書かなければ、これらは等価。
    ```rust
    let len = s.len();
    let slice = &s[3..len];
    let slice = &s[3..];
    ```

- 両方の添え字を省略すれば全体を表す。よって、これらは等価。
    ```rust
    let len = s.len();
    let slice = &s[0..len];
    let slice = &s[..];
    ```

配列や `Vec` もスライスにできる。型は `&[T]` になる。

```rust
let v = vec![1, 2, 3, 4, 5];
let part: &[i32] = &v[1..3]; // [2, 3]
```

<pre><code class="tips">文字列のスライスの型は &amp;str になる。
関数の引数は、&amp;Vec&lt;T&gt; ではなく &amp;[T] で受け取るのが慣例 (Vec も配列も渡せる)。</code></pre>

### 所有権を軸にしたメソッドの命名規則

#### `to_*`

借用して、新しい型を作って返す。

```rust
let s = "Hello";
let lower = s.to_lowercase();
```

- 引数: `&self` (借用)
- 戻り値: 新しい所有権

#### `into_*`

所有権をムーブして変換。

```rust
let s = String::from("Hello");
let bytes = s.into_bytes();
```

- 引数: `self` (ムーブ)
- 元の型は使えなくなる

#### `as_*`

参照で別の型として見るだけ。

```rust
let s = String::from("Hello");
let slice = s.as_str();
```

- 引数: `&self` (借用)
- 戻り値: `&self` の一部などの参照

#### `get_*`

安全に取り出す(失敗あり)。

```rust
let v = vec![1, 2, 3];
let x = v.get(1); // Some(&2)
```

- 戻り値: `Option<T>` や `Option<&T>`
- フィールドを返すだけの getter には `get_` を付けない (<a href="#naming">関数の命名</a> の「getter / setter」を参照)

#### `from`

別の型から生成する (`From` トレイトの `from()`)。

#### `push` / `insert`

内部を変更。

- 引数: `&mut self` (可変借用)

#### `is_*` / `try_*`

`is_*` は `bool` を返す (`is_empty()`, `is_some()` など)。<br>
`try_*` は失敗しうる操作で、`Result` を返す (`try_from()`, `try_borrow()` など)。

このほかの命名パターン (`new` / `with_*` / `build` / `take` / `_mut` / `_by` など) は <a href="#naming">関数の命名</a> にまとめている。

---

## 変数 <a id="variable" data-name="変数"></a>

### let

`let` で宣言した変数は不変となり、再代入できない。<br>
宣言と初期化を分けることもできるが、初期化は1度だけ行える。

```rust
let i: i32 = 15;
// i = 30 // error
```

### let mut

`let mut` で可変な変数となる。

```rust
let mut i: i32 = 15;
i = 30; // ok
```

### const

不変である点は `let` と同じだが、`const` はコンパイル時に値が決まっている必要があり、型注釈も必須。<br>
`let` はコンパイル時に値が決まっている必要がなく、1度代入したら変更できない。<br>
詳しくは <a href="#constant">定数</a> を参照。

### シャドーイング

シャドーイングとは、前に定義した変数と同じ名前で変数を宣言することで、前に宣言された変数は新しい変数に覆い隠され、そのスコープ内では参照できなくなる (値自体は、スコープを抜けるまで破棄されない)。

#### メリット

- `mut` を付けて可変にせずに、値を加工して束縛し直せる。
    ```rust
    let x = 5;
    let x = x + 1; // シャドーイング
    ```
- 変換の流れを同じ名前で表現できる。
    ```rust
    let input = read_line();
    let input = input.trim();
    let input = input.parse::<i32>()?;
    ```
- 文脈的に変数名を変える必要がない場合などに型を変えられる。
    ```rust
    let x = "123";
    let x = x.parse::<i32>().unwrap();
    ```
- スコープを抜けると自動で以前の意味に戻る。
    ```rust
    let x = 10;
    // 一時的な計算
    {
        let x = x + 5;
        println!("{}", x); // 15
    }
    println!("{}", x); // 10
    ```

### 型変換 (キャスト)

`as` で型を変換する (詳細は <a href="#type">型</a> の「型キャスト」を参照)。

```rust
let ch = 'A';
let code = ch as u32; // 65
```

---

## ジェネリクス <a id="generics" data-name="ジェネリクス"></a>

ジェネリクスは、型などを「パラメータ」として受け取ることで、同じコードを複数の型に使い回せるようにする仕組み。<br>
パラメータは山括弧 `<>` の中に書く。`<>` に入るのは主に次の3種類。

| 種類 | 宣言 | 使う側 |
| --- | --- | --- |
| 型 | `<T>` | `Vec<i32>` |
| ライフタイム | `<'a>` | `&'a str` |
| 定数 | `<const N: usize>` | `[T; N]` / `Buffer<i32, 3>` |

これに加えて、トレイト境界 (`T: Clone`) や関連型の指定 (`Iterator<Item = i32>`) も `<>` の周辺に現れる。

<pre><code class="tips">&lt;&gt; には「宣言」と「使用」の2つの場面がある。
宣言: struct Point&lt;T&gt; / fn identity&lt;T&gt; / impl&lt;T&gt; のように、パラメータを導入する。
使用: Point&lt;i32&gt; / Vec&lt;String&gt; のように、パラメータに具体的なものを当てはめる。</code></pre>

### 型パラメータ

最も基本的なパターン。`T` は型を表すプレースホルダー。

```rust
struct Point<T> {
    x: T,
    y: T,
}

let p1: Point<i32> = Point { x: 10, y: 20 };
let p2: Point<f64> = Point { x: 1.0, y: 2.0 };
```

`T` という名前に特別な意味はなく、`U` や `V` でもよい (慣習として大文字1文字がよく使われる)。

メソッドを定義する `impl` ブロックでも、パラメータを使うには `impl` の直後で宣言する必要がある。

```rust
impl<T> Point<T> {   // impl<T> が宣言、Point<T> が使用
    fn x(&self) -> &T {
        &self.x
    }
}
```

関数の場合は、関数名の直後に宣言する。

```rust
fn identity<T>(value: T) -> T {
    value
}
```

カンマ区切りで複数のパラメータを指定できる。

```rust
struct Pair<T, U> {
    first: T,
    second: U,
}
```

### ターボフィッシュ <a id="turbofish"></a>

関数やメソッドを呼び出すときに、型パラメータを明示する構文。<br>
型の位置では `Vec<i32>` と書けるが、式の中では `<` が比較演算子と区別できないため、`::<>` のように `::` を付けて書く必要がある。

```rust
let a = identity::<i32>(10);
let b = identity(10);                       // 推論できる場合は省略できる (T = i32)

let n = "42".parse::<i32>();                // 変換先の型を明示する
let v = (0..3).collect::<Vec<i32>>();       // collect の結果の型を明示する
```

`collect` や `parse` のように、戻り値の型だけが決まらない関数でよく使う。<br>
具体的な使い方は <a href="#collections">collections</a> の Vec の生成も参照。

### ライフタイムパラメータ

ライフタイムは `'a` のように、**シングルクォート付きの名前**で表す。参照が有効である期間の関係をコンパイラに伝えるためのもので、実行時に何かが渡されるわけではない。

```rust
struct Text<'a> {
    value: &'a str, // 文字列を所有せず、参照を保持する
}

fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() { x } else { y }
}
```

`longest` の `'a` は4か所に登場する。

| 箇所 | 意味 |
| --- | --- |
| `<'a>` | ライフタイムパラメータ `'a` を**宣言** |
| `x: &'a str` | 引数 `x` の参照に `'a` を**使用** |
| `y: &'a str` | 引数 `y` の参照に `'a` を**使用** |
| `-> &'a str` | 戻り値の参照にも `'a` を**使用** |

「戻り値の参照は、`x` と `y` の両方が有効な間だけ有効」という関係を表している。

#### 型と一緒に使う

```rust
struct Container<'a, T> {
    value: &'a T,
}

let number = 100;
let container: Container<'_, i32> = Container { value: &number };
```

`'_` は、ライフタイムをコンパイラの推論に任せる記法。<a href="#cow">`Cow<'_, str>`</a> のような戻り値の型でもよく見る。

<pre><code class="tips">引数が参照1つだけの関数など、関係が明らかな場合はライフタイムを省略できる (ライフタイム省略規則)。
fn first_word(s: &amp;str) -&gt; &amp;str  // fn first_word&lt;'a&gt;(s: &amp;'a str) -&gt; &amp;'a str と同じ意味</code></pre>

`'static` については <a href="#constant">定数</a> の static も参照。

### 定数ジェネリクス

型やライフタイムのほかに、**コンパイル時に決まる定数値**もパラメータにできる。配列の長さが代表的な用途。<br>
`const 名前: 型` の形で宣言し、`N` には整数型・`bool`・`char` が使える。

```rust
struct Buffer<T, const N: usize> {
    data: [T; N],
}

let a: Buffer<i32, 3> = Buffer { data: [10, 20, 30] };
let b: Buffer<i32, 5> = Buffer { data: [10, 20, 30, 40, 50] };
```

`Buffer<i32, 3>` と `Buffer<i32, 5>` は、長さが異なる別の型として扱われる。

### 宣言の順序

パラメータを宣言するときは、**ライフタイムを最初**に書く。型と定数はその後に、どちらが先でもよい (慣習としては型 → 定数の順で書くことが多い)。

```rust
struct Example<'a, T, const N: usize> {
    value: &'a [T; N],
}

// NG: 型パラメータをライフタイムより前に置くことはできない
// struct Example<T, 'a> { value: &'a T }
```

### トレイト境界

`<>` の中では、型パラメータの後ろに `:` でトレイト境界を指定できる。

```rust
use std::fmt::Display;

fn print_value<T: Display>(value: T) {
    println!("{value}");
}
```

シグネチャの各部分は次のように対応する。

```rust
fn print_value<T: Display>(value: T)
//             ^  ^
//             |  └─ トレイト境界
//             └──── 型パラメータ
```

`T` は型パラメータで、`Display` は `T` に課す制約であり、両者は別物。<br>
境界を複数指定するときは `T: Display + Debug` のように `+` でつなぐ。`where` 句での書き方も含め、詳しくは <a href="#trait">トレイト</a> のトレイト境界を参照。

<pre><code class="tips">&amp;dyn Display や Box&lt;dyn Display&gt; のような dyn Trait はジェネリクスではなく、トレイトオブジェクトという別の仕組み。
T: Display は型ごとにコードが生成される (静的ディスパッチ) のに対し、dyn は実行時に呼び出し先を決める (動的ディスパッチ)。</code></pre>

`Box<dyn Trait>` の使用例は <a href="#box">Box</a> を参照。

### 関連型の指定

トレイトが持つ関連型 (`type Item;` など) は、`<>` の中に `名前 = 型` の形で指定する。

```rust
fn process(iter: impl Iterator<Item = i32>) {
    for value in iter {
        println!("{value}");
    }
}
```

`Iterator<Item = i32>` は「要素の型が `i32` であるイテレータ」を表す。<br>
関連型の定義側については <a href="#trait">トレイト</a> のトレイトの定義も参照。

### `<>` を読み解く順番

コードの `<>` を見たら、次の順で中身を判別すると読みやすい。

1. `'a` のようなライフタイムか？
2. `T` や `i32` のような型か？
3. `const N: usize` のような定数か？
4. `T: Clone` のようなトレイト境界が付いているか？
5. `Item = i32` のような関連型の指定か？

あわせて、**宣言** (`fn foo<T>` / `impl<T>`) なのか**使用** (`Vec<i32>`) なのかも見分けると、どこで何が導入されているかが追いやすくなる。

---

## トレイト <a id="trait" data-name="トレイト"></a>

Rust における Trait は他の言語で言うところのインターフェースのようなもので、特定の型が共通して持つべき振る舞いを定義する。

### トレイトの定義

代表的な定義パターン。

- シグネチャのみ

    実装側は必ずこのメソッドを実装する必要がある。

    ```rust
    trait Greet {
        fn greet(&self) -> String;
    }
    ```

- デフォルト実装付きのパターン

    ```rust
    trait Greet {
        // 必須で実装してもらうメソッド
        fn name(&self) -> &str;

        // デフォルト実装 (name() を利用して自動的に動く)
        fn greet(&self) -> String {
            format!("こんにちは、{}さん！", self.name())
        }
    }
    ```

- 関連型 (type) を使うパターン

    Iterator のように取り出す要素の型が1つに決まる場合。

    ```rust
    trait Container {
        type Item; // 使う側が具体的な型 (i32 や String など) を指定する

        fn add(&mut self, item: Self::Item);
        fn get(&self) -> Option<&Self::Item>;
    }
    ```

- ジェネリクス `<T>` を使うパターン

    異なる型に対して同じトレイトを何パターンも実装できるようにしたい場合。

    ```rust
    // T という任意の型を受け取る能力
    trait Converter<T> {
        fn convert(&self) -> T;
    }
    ```

    1つの構造体に対して `Converter<String>` と `Converter<i32>` の両方を同時実装できる。

- スーパートレイト (依存関係) パターン

    このトレイトを実装するには、別のトレイトも実装していないとダメという場合。

    ```rust
    use std::fmt::Display;

    // Loggable を実装するには、先に Display を実装していないとエラーになる
    trait Loggable: Display {
        fn log(&self) {
            println!("[LOG]: {}", self); // Display があるから {} で出せると保証されている
        }
    }
    ```

### トレイトの実装

定義したトレイトを特定の構造体や enum に実装する。ここでは次のトレイトを例にする。

```rust
trait Greet {
    fn say_hello(&self) -> String; // 必須メソッド

    fn say_goodbye(&self) { // デフォルト実装
        println!("さようなら！");
    }
}
```

```rust
struct Person {
    name: String,
}

struct Robot;

// Person 型に Greet を実装
impl Greet for Person {
    fn say_hello(&self) -> String {
        format!("こんにちは、私は{}です。", self.name)
    }
}

// Robot 型に Greet を実装
impl Greet for Robot {
    fn say_hello(&self) -> String {
        String::from("ピポパ。私はロボットです。")
    }
}
```

### メソッドの呼び出し

```rust
fn main() {
    let p = Person { name: String::from("太郎") };
    let r = Robot;

    println!("{}", p.say_hello()); // こんにちは、私は太郎です。
    println!("{}", r.say_hello()); // ピポパ。私はロボットです。

    p.say_goodbye(); // デフォルト実装が呼ばれる：さようなら！
}
```

### トレイト境界

トレイト境界とは、ジェネリック型に対する制約のこと。<br>
トレイト境界を指定すると、ジェネリック型パラメータに特定の Trait が実装されていることを保証できる。

書き方は3パターンある。

- ジェネリクス + トレイト境界 (基本形)
    ```rust
    fn print<T: std::fmt::Display>(x: T) {
        println!("{}", x);
    }
    ```

- `impl Trait` (省略形)
    ```rust
    fn print(x: impl std::fmt::Display) {
        println!("{}", x);
    }
    ```

- where 句 (境界が増えた時に使う)
    ```rust
    fn print<T>(x: T)
    where
        T: std::fmt::Display,
    {
        println!("{}", x);
    }
    ```

境界を複数指定する場合は `+` でつなぐ (`T: Display + Debug`)。<br>
`<>` の中身全般 (型・ライフタイム・定数) については <a href="#generics">ジェネリクス</a> を参照。

### 様々なトレイト

#### Debug

開発者向けの表示で通常 `#[derive(Debug)]` で実装する。

```rust
#[derive(Debug)]
struct User {
    name: String,
    age: u32,
}

println!("{:?}", user);
```

#### Display

人間向けの表示。

```rust
impl std::fmt::Display for User {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        write!(f, "User: {}", self.name)
    }
}
```

`fmt` の中では `format!` で `String` を作らず、`write!` で直接 `Formatter` に書き込む (余計なアロケーションを避けられる)。

#### Clone

値を明示的に複製する。

```rust
trait Clone {
    fn clone(&self) -> Self;
}
```

Rust ではコピー (`Copy`) と複製 (`Clone`) が区別されるため、複製は明示的に `clone()` を呼ぶ必要がある。

```rust
let a = String::from("hello");
let b = a.clone();
```

#### Copy

ビット単位でコピーできる型に付けるマーカートレイトで、代入や関数呼び出しで所有権がムーブされず、コピーされる (`Clone` も必要)。

```rust
#[derive(Copy, Clone)]
struct Point {
    x: i32,
    y: i32,
}
```

Copy になれる型には厳格なルールがある。

- i32, u64, bool, char などのプリミティブ型
- 不変な参照 &T (共有参照はいくつあっても安全)
- 関数のポインタ
- すべての要素が Copy である構造体、タプル、列挙型

ただし、`String` や `Vec` のようにヒープを所有する型は `Copy` になれない。

#### Default

デフォルト値を作る。

```rust
#[derive(Default)]
struct Config {
    port: u16,
    debug: bool,
}

let config = Config::default();
```

数値や `bool` などのプリミティブ型は、デフォルト値が決まっている (数値は `0`、`bool` は `false` など)。

独自に定義する場合。

```rust
struct Config {
    port: u16,
    debug: bool,
}

impl Default for Config {
    fn default() -> Self {
        Config {
            port: 8080,   // 独自のデフォルト値
            debug: false, // 通常通り false
        }
    }
}
```

#### Iterator / IntoIterator

for 文やイテレータアダプタの土台となる、Rust で重要なトレイト。

`Iterator` は次の要素を取り出せる。

`IntoIterator` はイテレータに変換できる (`into_iter()` を呼べる)。

```rust
// 範囲オブジェクトはすでにIterator
let mut iter = 1..=3;

assert_eq!(iter.next(), Some(1));
assert_eq!(iter.next(), Some(2));
assert_eq!(iter.next(), Some(3));
assert_eq!(iter.next(), None); // 空っぽ
```

`Iterator` は自動的に `IntoIterator` を実装する。

```rust
let v = vec![1, 2, 3]; // v自体はIntoIteratorを実装している

// forループに渡すと裏で自動的に v.into_iter() が呼ばれる
for x in v {
    println!("{}", x);
}
```

#### FromIterator

`FromIterator` を実装している型は、`collect()` で作れるようになる。

```rust
let v: Vec<_> = iterator.collect();
```

#### Extend

既存のコレクションにイテレータの要素を追加する。

```rust
collection.extend(iterator);
```

#### Deref

`AsRef` が `.as_ref()` による手動変換なら、`Deref` は `*x` または自動変換。

通常、参照の前に `*` (アスタリスク) を付けると、その参照の実体にアクセスできる (参照外し) が、<br>
自作の構造体に `Deref` を実装すると、`*my_struct` と書いたときに、構造体そのものではなく、<br>
内部にある別のデータにアクセスできるようになる。

```rust
use std::ops::Deref;

struct BoxedString {
    inner: String,
}

// BoxedString を参照外しした時、内部の String (さらにその先の str) を指すようにする
impl Deref for BoxedString {
    type Target = str; // 変換先の型を指定

    fn deref(&self) -> &Self::Target {
        &self.inner
    }
}
```

明示的に `*` を書かなくても、Deref 型強制 (deref coercion) により自動的に変換してくれる。

```rust
fn print_msg(msg: &str) { // 引数は &str を要求している
    println!("{}", msg);
}

fn main() {
    let s = String::from("hello");

    // &String を渡しているが、String は Deref<Target = str> を実装しているため
    // コンパイラが自動的に &s から &s[..] (&str) へと型を強制 (変換) してくれる
    print_msg(&s);
}
```

混乱を招くため、`Deref` はスマートポインタに対してのみ実装するのが原則。

#### DerefMut

Deref の可変参照版。

#### Drop

値がスコープから消えて破棄されるときに呼ばれる。

```rust
impl Drop for MyType {
    fn drop(&mut self) {
        println!("destroy");
    }
}
```

`drop()` メソッドを直接呼ぶことはできない。早く破棄したい場合は `drop(x)` 関数 (prelude に含まれる) に渡す。<br>
変数は、宣言した順と逆の順で破棄される。

#### Future

非同期関数が返すものを表す。

```rust
Future<Output = T>
```

#### From / Into

From はある型から別の型をつくる。

```rust
impl From<String> for MyType {
    fn from(value: String) -> Self {
        // ...
    }
}

let x = MyType::from(string);
```

`Into` は `From` を逆方向から見たトレイトで、`From` を実装すると `Into` も自動で実装される。

```rust
let x: MyType = string.into();
```

#### ToString / FromStr

`Display` を実装した型は、自動で `to_string()` が使える (`ToString` が自動で実装される)。<br>
逆に、`FromStr` を実装すると、`parse()` で文字列からその型を作れる。

```rust
use std::str::FromStr;

struct Point {
    x: i32,
    y: i32,
}

impl FromStr for Point {
    type Err = String;

    fn from_str(s: &str) -> Result<Self, Self::Err> {
        let (x, y) = s.split_once(',').ok_or("カンマがありません")?;
        Ok(Point {
            x: x.trim().parse().map_err(|_| "x が数値ではありません")?,
            y: y.trim().parse().map_err(|_| "y が数値ではありません")?,
        })
    }
}

let p: Point = "3, 4".parse().unwrap(); // x = 3, y = 4
```

#### Error

`Error` トレイトは、「この型はエラーを表すオブジェクトである」ということをコンパイラや他のライブラリに伝えるための標準インターフェース。

`Error` トレイトを実装するには `Debug` と `Display` を実装する必要がある。<br>
`Error` トレイトの中身はデフォルト実装が用意されているため、`impl` するだけで実装できる。

```rust
use std::fmt;
use std::error::Error;

#[derive(Debug)] // Debugを導出
enum MyError {
    NetworkFailed,
    InvalidInput(String),
}

// Displayを実装 (ユーザー向けメッセージ)
impl fmt::Display for MyError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            MyError::NetworkFailed => write!(f, "ネットワーク接続に失敗しました"),
            MyError::InvalidInput(msg) => write!(f, "不正な入力です: {}", msg),
        }
    }
}

impl Error for MyError {
    // 中身は空っぽでOK (標準の挙動が自動で適用される)
}
```

#### AsRef / AsMut

`AsRef<U>` を実装している型であれば、&U (U の参照) として扱うことができるという意味。

```rust
fn foo<T: AsRef<str>>(value: T) {
    println!("{}", value.as_ref());
}
```

```rust
// どちらでも呼べる
foo("hello");
foo(String::from("hello"));
```

`AsMut<T>` は `AsRef<T>` の可変参照版。

#### Borrow

コレクションやジェネリック API などで、「この型は別の型を借用する形で扱えます」という関係を表す。

```rust
Borrow<T>
```

例えば `HashMap<String, V>` を `&str` で検索できる (`get("key")`) のは、`String` が `Borrow<str>` を実装しているため。

#### Hash

ハッシュ値を生成できることを表す。

例えば HashMap のキーには Hash が必要。

```rust
#[derive(Hash)]
struct User {
    id: u32,
}
```

#### Sized

コンパイル時にサイズが分かっている型で、普通の型は基本的に `Sized`。一方、

```rust
str
[T]
dyn Trait
```

などはサイズがコンパイル時に決まらない (動的サイズ型)。そのため `&str` や `Box<dyn Trait>` のように、参照やポインタ経由で扱う。

#### Send / Sync <a id="send-sync"></a>

`Send` は値を別スレッドに送れることを表す。

`Sync` はある型への参照を複数スレッドから共有できることを表す。

例えば `Rc<T>` は `Send` でも `Sync` でもないため、スレッド間で共有する場合は `Arc<T>` を使う。<br>
主な型の対応は、<a href="#thread">スレッド</a> を参照。

#### Fn / FnMut / FnOnce

`Fn` は不変借用だけで何度でも呼べるクロージャ (関数)。

`FnMut` は内部で状態を変更するため、可変借用が必要なクロージャ (関数)。何度でも呼べる。

`FnOnce` は所有権を消費するため、1度だけ呼べるクロージャ (関数)。

#### PartialEq / Eq

`PartialEq` は `==` と `!=` を使えるようにする。

```rust
#[derive(PartialEq)]
struct User {
    id: u32,
}
```

`Eq` は `PartialEq` よりも厳格な、完全な同値関係。

```rust
#[derive(PartialEq, Eq)]
struct User {
    id: u32,
}
```

`f32` / `f64` は `NaN != NaN` のため `PartialEq` のみで、`Eq` は実装できない。

#### PartialOrd / Ord

`PartialOrd` は大小の比較 (`<` や `>` など) を可能にする。

`Ord` は全順序 (どの2つの値も必ず比較できる)。

`sort()` には `Ord` が必要で、`f64` のように `NaN` を含む型は `PartialOrd` のみを実装する。

#### Add / Sub / Mul / Div / Rem / Neg / Not / BitAnd

演算子をオーバーロードするためのトレイト。

```text
a + b // Add
a - b // Sub
a * b // Mul
a / b // Div
a % b // Rem
-a // Neg
!a // Not
a & b // BitAnd
```

`BitOr`、`BitXor`、`Shl`、`Shr` なども同様に用意されている。

---

## スレッド <a id="thread" data-name="スレッド"></a>

スレッドは、プログラムの中で、**複数の処理を同時に進める**ための仕組み。Rust の標準ライブラリの `std::thread` は、OS のスレッドを、そのまま使う (1つの Rust のスレッドが、1つの OS のスレッドになる)。

Rust は、**データ競合 (複数のスレッドが、同時に同じデータを書き換えて、壊すこと) を、コンパイル時に防ぐ**。所有権と、`Send` / `Sync` のルールによって、安全でないコードは、コンパイルエラーになる。<br>
共有の仕組み (`Arc`、`Mutex`、`RwLock`) は、<a href="#smart-pointer">スマートポインタ</a> の章を参照。

### 並行と並列

| 用語 | 意味 |
| --- | --- |
| 並行 (concurrent) | 複数の処理を、交互に進める (1つの CPU でも成り立つ) |
| 並列 (parallel) | 複数の処理を、実際に同時に実行する (複数の CPU コアが必要) |

### スレッドと非同期の使い分け

| | スレッド (`std::thread`) | 非同期 (`async/await`) |
| --- | --- | --- |
| 単位 | OS のスレッド | タスク (ランタイムが、少数のスレッドで動かす) |
| 軽さ | 重い (1つごとに、スタックのメモリを持つ。数千個が、限度の目安) | 軽い (数万個でも動かせる) |
| 向いている処理 | CPU を使う計算、ブロッキングする処理 | ネットワークなど、待ち時間の多い I/O |
| 追加の依存 | なし (標準ライブラリだけ) | ランタイム (`tokio` など) が必要 |
| 書き方 | 通常の関数 | `async fn` と `.await` |

<pre><code class="tips">計算が重い処理は、スレッド (または rayon)。待ち時間が多い大量の通信は、非同期。
この2つは組み合わせられる。非同期のコードから重い処理を呼ぶときは、spawn_blocking で、専用のスレッドに逃がす (非同期の章を参照)。</code></pre>

---

### スレッドを起動する

`thread::spawn` に、クロージャを渡すと、新しいスレッドで実行される。戻り値の `JoinHandle` の `join()` で、終了を待って、結果を受け取る。

```rust
use std::thread;

fn main() {
    let handle = thread::spawn(|| {
        println!("別のスレッド");
        42
    });

    println!("メインスレッド");

    let result = handle.join().unwrap(); // スレッドの終了を待つ。戻り値は 42
    println!("結果: {result}");
}
```

| 要素 | 内容 |
| --- | --- |
| `thread::spawn(f)` | クロージャ `f` を、新しいスレッドで実行する。`JoinHandle<T>` を返す |
| `handle.join()` | スレッドの終了を待つ。`Result<T, ...>` を返す (スレッドがパニックすると `Err`) |
| `handle.is_finished()` | スレッドが終了したかを、待たずに確認する |
| `handle.thread()` | スレッドの情報 (`Thread`) を取り出す (名前、`unpark` など) |

<pre><code class="caution">main 関数が終わると、他のスレッドが実行中でも、プログラムごと終了する (実行中のスレッドは、打ち切られる)。
スレッドの結果や完了が必要なら、必ず join() で待つ。</code></pre>

JoinHandle を、`join` せずに `drop` すると、スレッドは「切り離され (detach)」て、そのまま動き続ける。ただし、`main` が終わると、打ち切られる。

#### 複数のスレッドを起動する

```rust
use std::thread;

fn main() {
    let handles: Vec<_> = (0..4)
        .map(|i| thread::spawn(move || i * i))
        .collect();

    let results: Vec<i32> = handles
        .into_iter()
        .map(|h| h.join().unwrap())
        .collect();

    println!("{:?}", results); // [0, 1, 4, 9] (起動した順に、結果が並ぶ)
}
```

<pre><code class="tips">スレッドの実行順は、保証されない。println! の出力が、実行のたびに、順番が変わるのは、正常な動作。
順番が必要なら、join の順や、チャネルで受け取る順を、制御する。</code></pre>

### move クロージャ

`thread::spawn` に渡すクロージャは、`'static` (呼び出し元の関数より、長く生きられる) でなければならない。そのため、**ローカル変数を借用できず、所有権を `move` で渡す**必要がある。

```rust
use std::thread;

fn main() {
    let v = vec![1, 2, 3];

    let handle = thread::spawn(move || {
        println!("{:?}", v); // v の所有権が、スレッドに移る
    });

    // println!("{:?}", v); // ❌ v は、すでにムーブされている

    handle.join().unwrap();
}
```

`move` を付けないと、「closure may outlive the current function, but it borrows `v`」というエラーになる (スレッドが、`v` よりも長く生きる可能性があるため)。

#### 複数のスレッドで同じデータを使う

| 方法 | 内容 |
| --- | --- |
| `clone` して、それぞれに渡す | データが小さいときに、各スレッドが、自分のコピーを持つ |
| `Arc` で、共有する | 大きなデータを、コピーせずに、共有する (読み取り専用) |
| `thread::scope` | ローカル変数を、借用する (後述) |

```rust
use std::sync::Arc;
use std::thread;

fn main() {
    let data = Arc::new(vec![1, 2, 3]);

    let handles: Vec<_> = (0..3)
        .map(|i| {
            let data = Arc::clone(&data); // 参照カウントを増やして、スレッドに渡す
            thread::spawn(move || println!("thread {i}: {:?}", data))
        })
        .collect();

    for h in handles {
        h.join().unwrap();
    }
}
```

### スレッドのパニック

スレッドの中でパニックしても、他のスレッドや、メインスレッドは、**そのまま動き続ける**。パニックは、`join()` の戻り値が `Err` になることで、知らせられる。

```rust
use std::thread;

fn main() {
    let handle = thread::spawn(|| {
        panic!("失敗しました");
    });

    match handle.join() {
        Ok(_) => println!("成功"),
        Err(payload) => {
            // パニックのメッセージを、取り出す
            if let Some(msg) = payload.downcast_ref::<&str>() {
                println!("スレッドがパニックしました: {msg}");
            } else if let Some(msg) = payload.downcast_ref::<String>() {
                println!("スレッドがパニックしました: {msg}");
            }
        }
    }
}
```

| `panic!` の書き方 | ペイロードの型 |
| --- | --- |
| `panic!("固定の文字列")` | `&'static str` |
| `panic!("値: {}", x)` | `String` |

<pre><code class="tips">スレッドのパニックを、プログラム全体の失敗として扱いたいときは、join().unwrap() (または expect) を使う。
パニックを、エラーとして処理して続けたいときは、join() の Err を、match で処理する。</code></pre>

### スレッドの設定 (Builder)

`thread::Builder` で、スレッドの名前やスタックサイズを、指定できる。

```rust
use std::thread;

fn main() {
    let handle = thread::Builder::new()
        .name("worker-1".to_string())
        .stack_size(4 * 1024 * 1024) // スタックサイズ (4 MiB)
        .spawn(|| {
            println!("名前: {:?}", thread::current().name()); // Some("worker-1")
        })
        .unwrap(); // OS がスレッドを作れないとき、Err になる

    handle.join().unwrap();
}
```

| 項目 | 内容 |
| --- | --- |
| `name(...)` | スレッドの名前。パニックのメッセージや、デバッガーに表示される |
| `stack_size(...)` | スレッドのスタックのサイズ (バイト) |
| `spawn(...)` | `io::Result<JoinHandle<T>>` を返す (`thread::spawn` は、失敗するとパニックする) |

名前を付けておくと、パニックのメッセージが、`thread 'worker-1' panicked at ...` の形になり、原因を探しやすい。

---

### スコープ付きスレッド

`thread::scope` の中で起動したスレッドは、**スコープが終わるときに、自動で join される**。そのため、`'static` の制約がなく、**ローカル変数を、借用できる**。

```rust
use std::thread;

fn main() {
    let numbers: Vec<u32> = (1..=100).collect();

    let total: u32 = thread::scope(|s| {
        // 25 個ずつに分けて、別々のスレッドで、合計を計算する (numbers を借用している)
        let handles: Vec<_> = numbers
            .chunks(25)
            .map(|chunk| s.spawn(move || chunk.iter().sum::<u32>()))
            .collect();

        handles.into_iter().map(|h| h.join().unwrap()).sum()
    });

    println!("{total}"); // 5050
}
```

#### 分割して、書き換える

データを、重ならない部分に分ければ、それぞれのスレッドが、**別々の部分を、可変で借用**できる (ロックは不要)。

```rust
use std::thread;

fn main() {
    let mut data = vec![1, 2, 3, 4, 5, 6];

    thread::scope(|s| {
        for chunk in data.chunks_mut(2) {
            s.spawn(move || {
                for x in chunk.iter_mut() {
                    *x *= 10;
                }
            });
        }
    }); // ここで、すべてのスレッドの終了が、保証される

    println!("{:?}", data); // [10, 20, 30, 40, 50, 60]
}
```

| | `thread::spawn` | `thread::scope` |
| --- | --- | --- |
| 借用 | できない (`'static` が必要) | できる |
| join | 自分で行う | スコープの終了時に、自動で行われる |
| 向いている場面 | 長く動き続けるスレッド | 計算を分割して、結果を集める |

<pre><code class="tips">計算を分割して、結果を集める処理は、まず thread::scope を検討する。Arc も Mutex も不要で、コードが簡潔になる。</code></pre>

---

### スレッドを制御する

| 関数 | 内容 |
| --- | --- |
| `thread::sleep(d)` | 指定した時間、スレッドを止める |
| `thread::yield_now()` | CPU を、他のスレッドに譲る |
| `thread::park()` | `unpark` されるまで、スレッドを止める |
| `thread::park_timeout(d)` | `unpark` されるか、時間が経つまで、止める |
| `thread.unpark()` | `park` で止まっているスレッドを、起こす |
| `thread::current()` | 現在のスレッドの情報 (`Thread`) を取得する |
| `thread::available_parallelism()` | 同時に動かせるスレッド数の目安 (CPU のコア数など) |

```rust
use std::thread;
use std::time::Duration;

fn main() {
    let handle = thread::spawn(|| {
        println!("待機します");
        thread::park(); // unpark されるまで、止まる
        println!("再開しました");
    });

    thread::sleep(Duration::from_millis(100));
    handle.thread().unpark(); // 起こす
    handle.join().unwrap();
}
```

```rust
// 使うスレッド数の目安を取得する
let n = thread::available_parallelism()
    .map(|n| n.get())
    .unwrap_or(1);
println!("{n} スレッドを使う");
```

<pre><code class="caution">park は、unpark されていなくても、起きることがある (偽の起床)。
park を使うときは、「条件が満たされたか」を、別の変数 (AtomicBool など) で確認して、満たされるまで、ループして park する。
簡単に待ち合わせたいだけなら、チャネルや Condvar を使う方が、安全で分かりやすい。</code></pre>

---

### Send と Sync

スレッド間で、値を安全に扱えるかは、2つのトレイトで、コンパイラが検査する。

| トレイト | 意味 |
| --- | --- |
| `Send` | その型の値を、**別のスレッドに送れる** (所有権を移せる) |
| `Sync` | その型への参照 (`&T`) を、**複数のスレッドで共有できる** |

`T` が `Sync` であることと、`&T` が `Send` であることは、同じ意味。<br>
ほとんどの型は、自動で `Send` と `Sync` になる。構成する要素のすべてが、`Send` / `Sync` なら、その型も、そうなる (自動トレイト)。

`thread::spawn` の定義は、次のようになっている (簡略化)。

```rust
pub fn spawn<F, T>(f: F) -> JoinHandle<T>
where
    F: FnOnce() -> T + Send + 'static, // クロージャは、Send で、'static
    T: Send + 'static,                 // 戻り値も、Send で、'static
```

#### 主な型の対応

| 型 | `Send` | `Sync` | 補足 |
| --- | --- | --- | --- |
| `i32`、`String`、`Vec<T>` | ○ | ○ | `T` が `Send` / `Sync` のとき |
| `Rc<T>` | ✕ | ✕ | 参照カウントが、アトミックではないため |
| `Arc<T>` | ○ | ○ | `T` が `Send` かつ `Sync` のとき |
| `Cell<T>`、`RefCell<T>` | ○ | ✕ | 借用の検査が、スレッドに対して安全でないため |
| `Mutex<T>` | ○ | ○ | `T` が `Send` のとき |
| `RwLock<T>` | ○ | ○ | `Sync` は、`T` が `Send` かつ `Sync` のとき |
| `MutexGuard<T>` | ✕ | ○ | ロックを取ったスレッドで、解除する必要があるため |
| `mpsc::Receiver<T>` | ○ | ✕ | 受信側は、1つのスレッドだけが持つ |
| 生ポインタ (`*const T`) | ✕ | ✕ | 安全性を、コンパイラが保証できないため |

```rust
use std::rc::Rc;
use std::thread;

fn main() {
    let rc = Rc::new(5);

    // ❌ コンパイルエラー: `Rc<i32>` cannot be sent between threads safely
    thread::spawn(move || {
        println!("{}", rc);
    });
}
```

<pre><code class="caution">Send / Sync を、unsafe impl で、手動で実装すると、コンパイラの検査が、効かなくなる。
生ポインタを持つ型などで、安全性を自分で保証できる場合だけに、限る。保証が間違っていると、データ競合が起きる。</code></pre>

---

### データの共有と通信

| やりたいこと | 方法 |
| --- | --- |
| データを、別のスレッドに渡す | `move` で、所有権を移す |
| 読み取り専用のデータを、共有する | `Arc<T>` (<a href="#arc">Arc&lt;T&gt;</a>) |
| 共有したデータを、書き換える | `Arc<Mutex<T>>` (<a href="#mutex">Mutex&lt;T&gt;</a>) |
| 読み取りが多い、共有データ | `Arc<RwLock<T>>` (<a href="#rwlock">RwLock&lt;T&gt;</a>) |
| 数値やフラグを、軽く共有する | アトミック型 (後述) |
| 処理の結果や、メッセージを送る | チャネル (`mpsc`) |
| データを分割して、それぞれを処理する | `thread::scope` と `chunks_mut` |

<pre><code class="tips">Go の「メモリを共有して通信するのではなく、通信によってメモリを共有する」という考え方は、Rust でも有効。
ロックで共有するより、チャネルでメッセージを渡す方が、データの持ち主が、常に1つになり、デッドロックなどの問題を避けやすい。</code></pre>

---

### チャネル

`mpsc` (multiple producer, single consumer) は、複数のスレッドから、1つのスレッドへ、メッセージを送る。基本は、<a href="#std">std</a> の `std::thread` の項を参照。ここでは、詳細を説明する。

| 関数 | 種類 | 説明 |
| --- | --- | --- |
| `mpsc::channel()` | 無制限 | 送信は、待たずに完了する。受信が追いつかないと、メッセージが、メモリに溜まり続ける |
| `mpsc::sync_channel(n)` | 容量付き | 容量 `n` が満杯なら、`send` は、空くまで待つ (バックプレッシャー)。`n = 0` は、受け取るまで待つ |

#### 受信の方法

| メソッド | 動作 |
| --- | --- |
| `rx.recv()` | メッセージが来るまで、待つ。すべての送信側が `drop` されると、`Err(RecvError)` |
| `rx.try_recv()` | 待たずに、確認する。なければ `Err(TryRecvError::Empty)` |
| `rx.recv_timeout(d)` | 最大 `d` の間、待つ。超えると `Err(RecvTimeoutError::Timeout)` |
| `for msg in rx` / `rx.iter()` | 届いたメッセージを、順に処理する。すべての送信側が `drop` されると、終わる |
| `rx.try_iter()` | 今すでに届いているメッセージだけを、待たずに処理する |

#### 送信の失敗

`tx.send(v)` は、**受信側が `drop` されていると、`Err(SendError(v))`** になる (送ろうとした値が、返される)。

#### ワーカースレッドにジョブを渡す

```rust
use std::sync::mpsc;
use std::thread;

fn main() {
    let (tx, rx) = mpsc::channel::<String>();

    // ジョブを受け取って処理する、ワーカースレッド
    let worker = thread::spawn(move || {
        for job in rx {
            // すべての送信側が drop されると、ループが終わる
            println!("処理: {job}");
        }
        println!("ワーカー終了");
    });

    tx.send("job1".to_string()).unwrap();
    tx.send("job2".to_string()).unwrap();

    drop(tx); // 送信側を閉じる (これを忘れると、ワーカーが、終わらない)
    worker.join().unwrap();
}
```

#### 結果を、返してもらう (返信用のチャネル)

リクエストに、返信用の `Sender` を含めると、ワーカーから、結果を受け取れる。

```rust
use std::sync::mpsc;
use std::thread;

fn main() {
    // (入力, 返信用の送信側)
    let (req_tx, req_rx) = mpsc::channel::<(u32, mpsc::Sender<u32>)>();

    thread::spawn(move || {
        for (n, reply) in req_rx {
            reply.send(n * n).unwrap();
        }
    });

    let (reply_tx, reply_rx) = mpsc::channel();
    req_tx.send((7, reply_tx)).unwrap();
    println!("{}", reply_rx.recv().unwrap()); // 49
}
```

#### 容量付きのチャネル

```rust
use std::sync::mpsc;
use std::thread;
use std::time::Duration;

fn main() {
    let (tx, rx) = mpsc::sync_channel::<i32>(2); // 容量 2

    let producer = thread::spawn(move || {
        for i in 0..5 {
            tx.send(i).unwrap(); // 満杯なら、受信側が取り出すまで、待つ
            println!("送信: {i}");
        }
    });

    thread::sleep(Duration::from_millis(100));
    for v in rx {
        println!("受信: {v}");
    }
    producer.join().unwrap();
}
```

<pre><code class="tips">受信側が、複数のスレッドに分かれる (複数の消費者) 必要がある場合は、標準の mpsc ではなく、crossbeam-channel や flume を使う。
これらは、複数の受信側を持て、select (複数のチャネルのうち、準備ができたものを待つ) も使える。</code></pre>

---

### ロックの注意点

#### ポイズニング

`Mutex` のロックを持ったスレッドが、パニックすると、その `Mutex` は「ポイズン状態」になり、以降の `lock()` は、`Err` を返す。データが、中途半端な状態の可能性があることを、知らせる仕組み。

```rust
use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    let m = Arc::new(Mutex::new(0));
    let m2 = Arc::clone(&m);

    let _ = thread::spawn(move || {
        let _guard = m2.lock().unwrap();
        panic!("ロックを持ったまま、パニック");
    })
    .join();

    println!("ポイズン状態: {}", m.is_poisoned()); // true

    // ポイズン状態でも、データを取り出して使う (内容が壊れていないと判断できる場合)
    let guard = m.lock().unwrap_or_else(|e| e.into_inner());
    println!("値: {}", *guard);
}
```

#### デッドロック

複数のスレッドが、互いに相手の持つロックを待って、永久に進まなくなる状態。Rust の型システムでは、**デッドロックは防げない**。

```rust
// スレッド 1: a のロック → b のロック
// スレッド 2: b のロック → a のロック
// → それぞれが、相手のロックを待って、止まる可能性がある
```

| 対策 | 内容 |
| --- | --- |
| ロックの順序を、揃える | 複数のロックが必要なら、すべてのスレッドで、同じ順序で取る |
| ロックを持つ時間を、短くする | ロックを持ったまま、別の関数 (特にロックを取る関数) を、呼ばない |
| ロックを、まとめる | 1つの `Mutex` に、関連するデータを、まとめて入れる |
| `try_lock` を使う | ロックを取れなければ、待たずに、別の処理をする |
| チャネルを使う | ロックを使わず、メッセージで、やりとりする |

<pre><code class="caution">同じスレッドで lock() を2回呼ぶ (再入) と、デッドロックするか、パニックする。
ロックを持つスコープを、必要最小限に絞って、ロックを持ったまま、時間のかかる処理 (I/O や sleep) をしない。</code></pre>

---

### アトミック型

`std::sync::atomic` の型 (`AtomicBool`、`AtomicUsize`、`AtomicI32` など) は、**ロックなしで、スレッド間から安全に読み書きできる**。カウンターやフラグなど、単純な値に向く。

```rust
use std::sync::atomic::{AtomicBool, AtomicUsize, Ordering};
use std::sync::Arc;
use std::thread;
use std::time::Duration;

fn main() {
    // 停止フラグ
    let running = Arc::new(AtomicBool::new(true));
    let r = Arc::clone(&running);

    let worker = thread::spawn(move || {
        while r.load(Ordering::Relaxed) {
            thread::sleep(Duration::from_millis(10)); // 作業
        }
        println!("停止しました");
    });

    thread::sleep(Duration::from_millis(50));
    running.store(false, Ordering::Relaxed); // 停止を、知らせる
    worker.join().unwrap();

    // カウンター
    let counter = Arc::new(AtomicUsize::new(0));
    let handles: Vec<_> = (0..4)
        .map(|_| {
            let c = Arc::clone(&counter);
            thread::spawn(move || {
                for _ in 0..1000 {
                    c.fetch_add(1, Ordering::Relaxed);
                }
            })
        })
        .collect();
    for h in handles {
        h.join().unwrap();
    }
    println!("{}", counter.load(Ordering::SeqCst)); // 4000
}
```

| メソッド | 内容 |
| --- | --- |
| `load(order)` | 値を読む |
| `store(v, order)` | 値を書く |
| `fetch_add(v, order)` / `fetch_sub` | 加算・減算して、**変更前の値**を返す |
| `swap(v, order)` | 値を入れ替えて、変更前の値を返す |
| `compare_exchange(current, new, ok, fail)` | 現在の値が `current` のときだけ、`new` に更新する (`Result` を返す) |

### Ordering (メモリ順序)

アトミック操作が、他のスレッドから、どの順序で見えるかを指定する。

| Ordering | 意味 |
| --- | --- |
| `Relaxed` | 順序の保証なし。その変数だけの操作の、原子性だけを保証する。単純なカウンターや、停止フラグ向け |
| `Release` | 書き込み側。それまでの書き込みが、`Acquire` で読んだスレッドから、見えるようにする |
| `Acquire` | 読み取り側。`Release` された書き込みと、それ以前の書き込みが、見えるようにする |
| `AcqRel` | 読み書きの両方 (`fetch_add` や `compare_exchange` で使う) |
| `SeqCst` | すべてのスレッドから、同じ順序で見える。最も強く、最も簡単 |

<pre><code class="caution">アトミック型は、1つの値の読み書きだけが、安全になる。複数の変数にまたがる整合性 (「A を更新したら B も更新する」) は、保証されない。
そのような場合や、Ordering に自信がない場合は、Mutex を使う。迷ったら SeqCst を選ぶ。</code></pre>

---

### Condvar と Barrier

#### Condvar (条件変数)

「ある条件が成り立つまで、スレッドを、効率よく待たせる」ための仕組み。`Mutex` と組み合わせて使う。

```rust
use std::sync::{Arc, Condvar, Mutex};
use std::thread;
use std::time::Duration;

fn main() {
    let pair = Arc::new((Mutex::new(false), Condvar::new()));
    let pair2 = Arc::clone(&pair);

    thread::spawn(move || {
        thread::sleep(Duration::from_millis(100));
        let (lock, cvar) = &*pair2;
        *lock.lock().unwrap() = true; // 条件を満たす
        cvar.notify_one();            // 待っているスレッドを、起こす
    });

    let (lock, cvar) = &*pair;
    // 条件が true になるまで、待つ (偽の起床があっても、条件を確認し直す)
    let _ready = cvar.wait_while(lock.lock().unwrap(), |ready| !*ready).unwrap();
    println!("準備ができました");
}
```

| メソッド | 内容 |
| --- | --- |
| `cvar.wait(guard)` | ロックを解放して待ち、起こされたら、ロックを取り直す |
| `cvar.wait_while(guard, 条件)` | 条件が `true` の間、待ち続ける (推奨) |
| `cvar.wait_timeout(guard, d)` | 最大 `d` まで、待つ |
| `notify_one()` / `notify_all()` | 待っているスレッドを、1つ / すべて起こす |

#### Barrier (待ち合わせ)

指定した数のスレッドが、**全員そろうまで**、待たせる。

```rust
use std::sync::{Arc, Barrier};
use std::thread;

fn main() {
    let barrier = Arc::new(Barrier::new(3)); // 3 スレッドが、そろうまで待つ

    let handles: Vec<_> = (0..3)
        .map(|i| {
            let b = Arc::clone(&barrier);
            thread::spawn(move || {
                println!("準備 {i}");
                b.wait(); // 3つそろうまで、ここで待つ
                println!("開始 {i}"); // 全員そろってから、実行される
            })
        })
        .collect();

    for h in handles {
        h.join().unwrap();
    }
}
```

---

### スレッドローカル

`thread_local!` は、**スレッドごとに、別々の値**を持てる。他のスレッドからは、見えないため、ロックは不要。

```rust
use std::cell::RefCell;
use std::thread;

thread_local! {
    static COUNTER: RefCell<u32> = RefCell::new(0);
}

fn main() {
    COUNTER.with(|c| *c.borrow_mut() += 1);

    thread::spawn(|| {
        COUNTER.with(|c| *c.borrow_mut() += 100);
        COUNTER.with(|c| println!("子スレッド: {}", c.borrow())); // 100
    })
    .join()
    .unwrap();

    COUNTER.with(|c| println!("メインスレッド: {}", c.borrow())); // 1
}
```

`Cell` を使う場合は、Rust 1.73 以降、`with` を使わずに、`get` / `set` で、直接操作できる。

```rust
use std::cell::Cell;

thread_local! {
    static ID: Cell<u32> = const { Cell::new(0) };
}

fn main() {
    ID.set(5);
    println!("{}", ID.get()); // 5
}
```

<pre><code class="tips">スレッドローカルは、スレッドごとのキャッシュ、リクエストごとの ID、乱数生成器などに使う (rand::rng() も、スレッドごとの生成器を返す)。
一度だけ初期化するグローバルな値は、OnceLock や LazyLock (std の項を参照)。</code></pre>

---

### スレッドプール

リクエストのたびに、スレッドを起動すると、起動のコストが大きく、数が増えすぎる危険もある。**あらかじめ決まった数のスレッド (ワーカー) を用意して、仕事を渡す**仕組みが、スレッドプール。

#### 自作する (チャネルを共有する)

`Receiver` は、複数のスレッドで共有できないため、`Arc<Mutex<Receiver>>` で包んで、ワーカー同士で、ジョブを取り合う。

```rust
use std::sync::{mpsc, Arc, Mutex};
use std::thread;

type Job = Box<dyn FnOnce() + Send + 'static>;

fn main() {
    let (tx, rx) = mpsc::channel::<Job>();
    let rx = Arc::new(Mutex::new(rx));

    let workers: Vec<_> = (0..4)
        .map(|id| {
            let rx = Arc::clone(&rx);
            thread::spawn(move || loop {
                // ジョブを1つ受け取る (この文が終わると、ロックは解放される)
                let job = rx.lock().unwrap().recv();
                match job {
                    Ok(job) => {
                        println!("worker {id}: 実行");
                        job();
                    }
                    Err(_) => break, // 送信側がすべて drop されたら、終了
                }
            })
        })
        .collect();

    for i in 0..8 {
        tx.send(Box::new(move || println!("job {i}"))).unwrap();
    }

    drop(tx); // 送信側を閉じる
    for w in workers {
        w.join().unwrap();
    }
}
```

#### rayon (データ並列)

実用では、`rayon` crate を使うのが、簡単。コレクションの `iter()` を `par_iter()` に変えるだけで、自動で並列処理される。

```bash
cargo add rayon
```

```rust
use rayon::prelude::*;

fn main() {
    let v: Vec<i32> = (1..=1000).collect();

    // map と sum が、複数のスレッドで並列に実行される
    let sum: i32 = v.par_iter().map(|x| x * 2).sum();
    println!("{sum}");

    // 並列にソート
    let mut data = vec![5, 3, 8, 1, 9, 2];
    data.par_sort();
    println!("{:?}", data);

    // 2つの処理を、並列に実行する
    let (a, b) = rayon::join(|| (1..=100).sum::<i32>(), || (1..=10).product::<i32>());
    println!("{a} {b}");
}
```

| 道具 | 内容 |
| --- | --- |
| `par_iter()` / `into_par_iter()` / `par_iter_mut()` | 並列版のイテレータ。`map`、`filter`、`sum`、`collect` などが使える |
| `rayon::join(a, b)` | 2つのクロージャを、並列に実行する |
| `rayon::scope` | 複数のタスクを、起動する (スコープ付き) |
| `ThreadPoolBuilder::new().num_threads(n)` | スレッド数を指定した、独自のプールを作る |

<pre><code class="tips">rayon は、処理が重いときに効果がある。要素ごとの処理が軽い場合は、スレッドの切り替えのコストの方が大きく、かえって遅くなることがある。
計測 (ベンチマーク) して、効果を確認する。</code></pre>

| crate | 内容 |
| --- | --- |
| `rayon` | データ並列。`par_iter()` で、並列処理する。プールは、自動で管理される |
| `crossbeam` | チャネル (`crossbeam-channel`)、スコープ付きスレッド、ロックフリーのデータ構造など |
| `threadpool` | シンプルな、スレッドプール |
| `parking_lot` | 標準より軽量で高機能な、`Mutex` や `RwLock` (ポイズニングがない) |
| `loom` | スレッドの、あらゆる実行順序を試して、バグを探すテストツール |

---

### 防げるものと防げないもの

| 問題 | Rust で防げるか | 内容 |
| --- | --- | --- |
| データ競合 | **コンパイル時に防げる** | 複数のスレッドが、同時に同じデータを、書き換える (または書き換えと読み取りが重なる) |
| メモリの不正アクセス | 防げる | 解放後のメモリの利用など |
| デッドロック | **防げない** | ロックの待ち合わせが、循環して止まる |
| 競合状態 (race condition) | **防げない** | 実行順によって、結果が変わる、ロジックのバグ (例: 確認してから更新する間に、他のスレッドが割り込む) |
| 飢餓 (starvation) | 防げない | 特定のスレッドが、いつまでもロックを取れない |

```rust
// 競合状態の例: 確認と更新が、別々のロックになっている
let exists = {
    let map = shared.lock().unwrap();
    map.contains_key("a")
}; // ここでロックが解放される → 他のスレッドが、割り込める

if !exists {
    shared.lock().unwrap().insert("a", 1); // 確認した時点とは、状況が変わっているかもしれない
}

// 修正: 確認と更新を、1つのロックの中で、行う
let mut map = shared.lock().unwrap();
if !map.contains_key("a") {
    map.insert("a", 1);
}
```

---

### スレッドのテスト

| 方法 | 内容 |
| --- | --- |
| `cargo test` | テストは、既定で、複数のスレッドで並列に実行される (`--test-threads=1` で、直列にできる) |
| `join` で結果を確認する | スレッドを起動して、`join` した結果を、`assert!` で確認する |
| `loom` | 並行処理のコードを、あらゆる実行順序で試して、データ競合やデッドロックを探す |
| Miri | `cargo +nightly miri test` で、未定義動作やデータ競合を、検出できる |

```rust
use std::sync::{Arc, Mutex};
use std::thread;

fn increment_in_threads(n: usize) -> u32 {
    let counter = Arc::new(Mutex::new(0));

    let handles: Vec<_> = (0..n)
        .map(|_| {
            let counter = Arc::clone(&counter);
            thread::spawn(move || {
                *counter.lock().unwrap() += 1;
            })
        })
        .collect();

    for h in handles {
        h.join().unwrap();
    }

    let result = *counter.lock().unwrap();
    result
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn counts_all_increments() {
        assert_eq!(increment_in_threads(10), 10);
    }
}
```

<pre><code class="caution">sleep を使って、スレッドの完了を待つテストは、不安定になる (マシンの負荷で、時間が足りなくなる)。
完了の確認は、join、チャネル、Condvar などの、同期の仕組みで行う。
テストの詳細は、「Rustのテスト」のドキュメントを参照。</code></pre>

---

### よくある落とし穴

| 症状 | 原因 | 対処 |
| --- | --- | --- |
| スレッドの出力が、途中で消える | `main` が終わって、プログラムごと終了した | `join()` で、スレッドの終了を待つ |
| `closure may outlive the current function` | クロージャが、ローカル変数を借用している | `move` を付ける。または `thread::scope` を使う |
| `Rc<...> cannot be sent between threads safely` | `Rc` は `Send` ではない | `Arc` を使う |
| `RefCell<...> cannot be shared between threads safely` | `RefCell` は `Sync` ではない | `Mutex` や `RwLock` を使う |
| `MutexGuard` が、`Send` でないというエラー | ロックのガードを、スレッドをまたいで保持している | ガードのスコープを狭くする。ガードを、別のスレッドへ渡さない |
| チャネルのループが、終わらない | 送信側が、1つでも `drop` されずに残っている | 手元の `tx` を、`drop` する |
| プログラムが、固まる | デッドロック | ロックの順序を揃える。ロックを持つ時間を短くする |
| 結果が、実行のたびに変わる | 競合状態 (確認と更新が、別々のロック) | 確認と更新を、1つのロックの中で行う |
| `lock()` が `Err` を返す | ロックを持ったスレッドが、パニックした (ポイズニング) | `PoisonError` の `into_inner()` で、中身を取り出す (前述の「ポイズニング」を参照)。または、パニックの原因を直す |
| スレッドを、大量に起動して、遅い・失敗する | スレッドは、重い | スレッドプール (`rayon` など)、または非同期にする |
| `sleep` で待つ処理が、たまに失敗する | 実行時間は、マシンの状態で変わる | `join`、チャネル、`Condvar` で、同期する |
| 計算が、速くならない | スレッドの切り替えや、ロックの競合のコストが、大きい | 処理を大きな単位に分ける。ロックの範囲を狭くする。計測する |
| 非同期のコードで、スレッドが止まる | async の中で、ブロッキングする処理をしている | `spawn_blocking` を使う (非同期の章を参照) |

---

---

## 非同期 (async/await) <a id="async" data-name="非同期"></a>

`async fn` は、呼び出しただけでは実行されず、`Future` を返す。`.await` すると、その `Future` が完了するまで待つ。待っている間、スレッドは他のタスクの実行に使われる。<br>
標準ライブラリには非同期ランタイムが含まれないため、`tokio` などの外部クレートを使う (`cargo add tokio --features full`)。<br>
`Future` と `Pin` の仕組みは、<a href="#pin">Pin</a> と <a href="#trait">トレイト</a> の Future を参照。<br>
OS のスレッドを直接使う場合や、スレッドとの使い分けは、<a href="#thread">スレッド</a> を参照。

```rust
use std::time::Duration;

#[tokio::main]
async fn main() {
    let value = fetch().await;
    println!("{value}");
}

async fn fetch() -> u32 {
    tokio::time::sleep(Duration::from_millis(100)).await; // 待つ間、他のタスクに実行を譲る
    42
}
```

### 主な道具

| 道具 | 説明 |
| --- | --- |
| `.await` | その `Future` の完了を待つ。同じタスクの中では、次の行には進まない |
| `tokio::spawn(fut)` | `Future` を新しいタスクとしてランタイムに登録する。並行に実行され (マルチスレッドランタイムなら並列にも)、`JoinHandle` を返す |
| `tokio::join!(a, b)` | 同じタスクの中で複数の `Future` を並行に進め、すべての完了を待つ |
| `tokio::select!` | 最初に完了した `Future` の結果を採用し、残りは破棄する |
| `tokio::time::timeout(d, fut)` | 時間制限を付ける。超過すると `Err` になる |

### 逐次実行と並行実行

`.await` を並べると、1つ終わってから次が始まる (逐次実行)。並行に進めたい場合は `join!` か `spawn` を使う。

```rust
// 逐次: 合計で約 200ms (各 100ms の場合)
let a = task_a().await;
let b = task_b().await;

// 並行: 約 100ms
let (a, b) = tokio::join!(task_a(), task_b());
```

`spawn` したタスクは、`'static` かつ `Send` である必要がある。所有権を `move` で渡し、結果は `JoinHandle` を `.await` して受け取る。

```rust
let handle = tokio::spawn(async move {
    42 // 別タスクで実行される
});
let value = handle.await.unwrap(); // タスクがパニックした場合は Err (JoinError)
```

<pre><code class="caution">spawn するタスクの中で、.await をまたいで Rc や std::sync::MutexGuard を保持すると、Send ではないためコンパイルエラーになる。</code></pre>

### ブロッキングに注意

`async` の中で `std::thread::sleep` や重い計算、同期的なファイル I/O を行うと、そのスレッドごと止まり、同じスレッドで動く他のタスクも進めなくなる。

```rust
async fn bad() {
    std::thread::sleep(Duration::from_secs(1)); // ❌ スレッドをブロックする
}

async fn good() {
    tokio::time::sleep(Duration::from_secs(1)).await; // ✅ タスクを中断して実行を譲る
}

// 避けられない重い処理は、専用のスレッドに逃がす
let result = tokio::task::spawn_blocking(|| heavy_computation()).await.unwrap();
```

<pre><code class="tips">#[tokio::main] は既定でマルチスレッドランタイムを使う。
シングルスレッドで動かしたい場合は #[tokio::main(flavor = "current_thread")] を指定する。
非同期用の Mutex / mpsc は tokio::sync にあり、std のものとは別。</code></pre>

---

## std <a id="std" data-name="std"></a>

標準ライブラリでよく使うもの。<br>
prelude に含まれないものは、`use` するか、フルパスで書く必要がある。

<pre><code class="tips">std は core (OS に依存しない基本機能) と alloc (ヒープを使う型) を再公開している。
組み込み開発などでは #![no_std] を指定して、core と alloc だけを使う。</code></pre>

### 主なモジュール

| モジュール | 用途 | 代表的な型・関数 |
| --- | --- | --- |
| `std::fs` | ファイルの読み書き、ディレクトリ操作 | `read_to_string`, `write`, `create_dir_all`, `read_dir`, `remove_file` |
| `std::path` | パスの操作 | `Path`, `PathBuf` |
| `std::io` | 入出力 | `stdin`, `stdout`, `Read`, `Write`, `BufRead`, `BufReader` |
| `std::env` | コマンドライン引数・環境変数 | `args`, `var`, `current_dir` |
| `std::process` | 外部コマンドの実行、プロセスの終了 | `Command`, `ExitCode`, `exit` |
| `std::time` | 時間の計測・表現 | `Instant`, `Duration`, `SystemTime` |
| `std::thread` | スレッド | `spawn`, `sleep`, `scope`, `JoinHandle` |
| `std::sync` | スレッド間の同期・通信 | `Arc`, `Mutex`, `RwLock`, `mpsc`, `atomic` |
| `std::mem` | メモリ上の値の入れ替え・取り出し | `swap`, `replace`, `take` |
| `std::cmp` | 比較 | `min`, `max`, `Ordering`, `Reverse` |
| `std::iter` | イテレータを作る関数 | `repeat`, `successors`, `from_fn` |
| `std::collections` | コレクション | <a href="#collections">collections</a> を参照 |
| `std::rc` / `std::cell` | 参照カウント、内部可変性 | <a href="#smart-pointer">スマートポインタ</a> を参照 |
| `std::fmt` | フォーマットの実装 | `Display`, `Debug`, `Formatter` (<a href="#string-formatting">文字列のフォーマット</a> を参照) |
| `std::error` | エラー型の共通インターフェース | `Error` (<a href="#trait">トレイト</a> を参照) |

### std::fs

ファイル・ディレクトリを操作する。ほとんどの関数が `io::Result` を返す。

| 関数 | 説明 |
| --- | --- |
| `fs::read_to_string(path)` | ファイル全体を `String` として読む (UTF-8 である必要がある) |
| `fs::read(path)` | ファイル全体を `Vec<u8>` として読む |
| `fs::write(path, contents)` | ファイルに書き込む (なければ作成、あれば上書き) |
| `fs::create_dir_all(path)` | ディレクトリを親ごと作成する (既にあってもエラーにならない) |
| `fs::read_dir(path)` | ディレクトリ内のエントリを列挙する |
| `fs::copy(from, to)` / `fs::rename(from, to)` | コピー / 移動 (名前変更) |
| `fs::remove_file(path)` / `fs::remove_dir_all(path)` | ファイル / ディレクトリを中身ごと削除する |
| `fs::metadata(path)` | サイズや種別などのメタデータを取得する |

```rust
use std::fs;
use std::io;

fn main() -> io::Result<()> {
    fs::create_dir_all("out")?;                      // ディレクトリを作成
    fs::write("out/hello.txt", "こんにちは\n")?;     // 書き込み (既存なら上書き)

    let text = fs::read_to_string("out/hello.txt")?; // 全体を読み込む
    print!("{text}");

    for entry in fs::read_dir("out")? {
        let entry = entry?; // 各エントリも Result
        println!("{}", entry.path().display());
    }

    fs::remove_file("out/hello.txt")?;
    Ok(())
}
```

`fs::write` は既存のファイルを上書きする。追記したい場合は `OpenOptions` を使う。

```rust
use std::fs::OpenOptions;
use std::io::Write;

let mut file = OpenOptions::new()
    .create(true) // なければ作成
    .append(true) // 末尾に追記
    .open("log.txt")?;
writeln!(file, "追記する行")?;
```

大きなファイルの読み方の使い分けは、後述の「補足: ファイル読み込み手法の使い分け」を参照。

### std::path

`PathBuf` は所有するパス (`String` に相当)、`Path` は借用するパス (`&str` に相当) で、関係は `String` と `&str` と同じ。

| メソッド | 説明 |
| --- | --- |
| `Path::new("a/b.txt")` | `&str` などから `&Path` を作る (所有権は持たない) |
| `PathBuf::from("a/b.txt")` | 所有する `PathBuf` を作る |
| `join(p)` | パスを連結した新しい `PathBuf` を返す |
| `push(p)` | `PathBuf` に連結する (自身を変更する) |
| `file_name()` | 末尾の名前を返す (`Option<&OsStr>`) |
| `file_stem()` / `extension()` | 拡張子を除いた名前 / 拡張子 |
| `parent()` | 親ディレクトリを返す (`Option<&Path>`) |
| `exists()` / `is_file()` / `is_dir()` | 存在するか / ファイルか / ディレクトリか |
| `display()` | 表示用のラッパーを返す |

```rust
use std::path::{Path, PathBuf};

let mut dir = PathBuf::from("data");
dir.push("sub");                       // data/sub
let file = dir.join("archive.tar.gz"); // data/sub/archive.tar.gz

println!("{:?}", file.file_name());    // Some("archive.tar.gz")
println!("{:?}", file.file_stem());    // Some("archive.tar")
println!("{:?}", file.extension());    // Some("gz")
println!("{:?}", file.parent());       // Some("data/sub")
println!("{}", file.display());        // Path は Display を実装しないため display() を使う

let config = Path::new("config.toml"); // &str から &Path を作る
println!("{}", config.exists());
```

<pre><code class="caution">join に絶対パスを渡すと、元のパスは破棄されて置き換わる。
例: Path::new("data").join("/etc") は /etc になる。</code></pre>

#### Path と PathBuf の関係

`PathBuf` は `Path` に `Deref` するため、`Path` のメソッドは `PathBuf` からそのまま呼べる (`String` と `str` の関係と同じ。詳しくは <a href="#smart-pointer">スマートポインタ</a> を参照)。

```rust
use std::path::{Path, PathBuf};

let buf = PathBuf::from("data/a.txt");
let p: &Path = &buf;                  // &PathBuf → &Path (Deref による自動変換)
println!("{}", buf.is_file());        // is_file は Path のメソッドだが、PathBuf から呼べる
let owned: PathBuf = p.to_path_buf(); // &Path → PathBuf (コピーして所有する)
```

- `Path` は `str` と同じく大きさが決まらない型 (DST) なので、`&Path` や `Box<Path>` のように、ポインタ越しでしか扱えない。
- `Path::new` は文字列をコピーせず、同じ領域を `&Path` として見せるだけ (実質ゼロコスト)。引数は `AsRef<OsStr>` なので、`&str`、`&String`、`&OsStr` などを渡せる。
- `PathBuf::from` や `to_path_buf()` は、新しく領域を確保してコピーする。

#### 関数の引数・戻り値・フィールドの型

標準ライブラリの `fs::read_to_string` なども `AsRef<Path>` を受け取るため、`&str` / `String` / `&Path` / `PathBuf` のどれでも渡せる。自作の関数もこれに合わせると使いやすい。

| 場面 | 書き方 | 理由 |
| --- | --- | --- |
| 引数 (読むだけ) | `&Path` または `impl AsRef<Path>` | `&PathBuf` にすると、`&str` や `&Path` を渡せなくなる (clippy の `ptr_arg` でも指摘される) |
| 引数 (所有したい) | `impl Into<PathBuf>` | 呼び出し側が `PathBuf` を持っていれば、コピーなしで渡せる |
| 戻り値・構造体のフィールド | `PathBuf` | 所有する値として返す・持つため |

```rust
use std::fs;
use std::io;
use std::path::{Path, PathBuf};

// &str / String / &Path / PathBuf のどれでも渡せる
fn read_config(path: impl AsRef<Path>) -> io::Result<String> {
    fs::read_to_string(path.as_ref()) // as_ref() で &Path にする
}

// 所有する PathBuf を返す
fn config_path(dir: &Path) -> PathBuf {
    dir.join("config.toml")
}

// 構造体は PathBuf を持つ。受け取りは Into<PathBuf> にすると呼び出しが楽
struct Project {
    root: PathBuf,
}

impl Project {
    fn new(root: impl Into<PathBuf>) -> Self {
        Self { root: root.into() }
    }
}

// 呼び出し側
// read_config("config.toml")?;
// read_config(String::from("config.toml"))?;
// let project = Project::new("./my_project");
```

#### 文字列との変換 (OsStr と UTF-8)

`Path` の中身は `String` ではなく OS のネイティブな文字列 (`OsStr` / `OsString`。<a href="#string">文字列</a> の章を参照) で、UTF-8 とは限らない。Linux ではパスは NUL と `/` 以外の任意のバイト列で、Windows では不正な UTF-16 を含むことがあるため。そのため、`&str` や `String` への変換には失敗や情報の欠落がありえる。

| メソッド | 戻り値 | 説明 |
| --- | --- | --- |
| `to_str()` | `Option<&str>` | UTF-8 として正しければ `Some`、そうでなければ `None` |
| `to_string_lossy()` | `Cow<str>` | UTF-8 として不正な部分を `�` (U+FFFD) に置き換えて文字列にする。必ず成功する |
| `display()` | `Display` を実装したラッパー | 表示専用 (内部は lossy と同じ扱い) |
| `as_os_str()` / `into_os_string()` | `&OsStr` / `OsString` | OS の生の文字列表現に戻す |

```rust
use std::path::Path;

let p = Path::new("data/レポート.txt");

// 名前を &str として取り出す (file_name() は Option<&OsStr>)
let name: Option<&str> = p.file_name().and_then(|s| s.to_str());
println!("{:?}", name); // Some("レポート.txt")

// 不正なバイト列があっても止めず、表示や警告ログ用に文字列にする
let s: String = p.to_string_lossy().into_owned();

// 厳密に扱いたいなら、UTF-8 でないパスをエラーとして扱う
let s: &str = p.to_str().ok_or("パスが UTF-8 ではない")?;
```

- 表示は `display()`、`{:?}` で出力すると引用符付きで、特殊文字はエスケープされる (デバッグ向け)。
- パスを文字列として保存・送信する (JSON や DB など) 場合は、UTF-8 でないパスをどう扱うかを決めておく必要がある。

#### パスの組み立てと書き換え

```rust
use std::path::PathBuf;

// 複数の要素から作る (PathBuf は FromIterator を実装している)
let p: PathBuf = ["data", "sub", "a.txt"].iter().collect(); // data/sub/a.txt

// 既存の PathBuf に追加する
let mut q = PathBuf::from("data");
q.extend(["sub", "a.txt"]); // data/sub/a.txt
```

文字列を `format!("{}/{}", a, b)` で連結せず、`join` や `push` を使う。区切り文字の違い (`/` と `\`) や、連結する側が絶対パスだった場合の扱いを、標準ライブラリが処理してくれる。

自身を書き換えるメソッドと、新しい `PathBuf` を返すメソッドがある。

| 自身を書き換える | 新しい値を返す | 説明 |
| --- | --- | --- |
| `push(p)` | `join(p)` | 末尾に連結する |
| `pop()` | `parent()` | 末尾の要素を取り除く (`pop` は取り除けたかを `bool` で返す) |
| `set_file_name(n)` | `with_file_name(n)` | 末尾のファイル名を置き換える (なければ追加) |
| `set_extension(e)` | `with_extension(e)` | 拡張子を置き換える (なければ追加。`""` を渡すと拡張子を削除) |

```rust
use std::path::PathBuf;

let mut p = PathBuf::from("data/archive.tar.gz");
p.set_extension("zip");
println!("{}", p.display()); // data/archive.tar.zip (最後の拡張子だけが置き換わる)

let ok = p.pop();            // 末尾を取り除く
println!("{} {}", ok, p.display()); // true data

p.set_file_name("out");      // 末尾の data を out に置き換える
println!("{}", p.display()); // out

// 入力ファイルから出力先を作る
let input = PathBuf::from("notes/memo.md");
let output = input.with_extension("html"); // notes/memo.html
```

##### 端のケースで返る値

`file_name()` や `parent()` などは、特殊な形のパスで意外な値を返す。

| 式 | 結果 | 補足 |
| --- | --- | --- |
| `Path::new(".bashrc").extension()` | `None` | 先頭のドットだけのファイルは、拡張子なしの扱い |
| `Path::new(".bashrc").file_stem()` | `Some(".bashrc")` | 同上 |
| `Path::new("a/b/").file_name()` | `Some("b")` | 末尾の `/` は無視される |
| `Path::new("a/..").file_name()` | `None` | 末尾が `..` のとき |
| `Path::new("/").file_name()` | `None` | ルートには名前がない |
| `Path::new("a").parent()` | `Some("")` | 空のパスが返る (`None` ではない) |
| `Path::new("/").parent()` | `None` | ルートに親はない |
| `Path::new("").parent()` | `None` | 空のパスにも親はない |

<pre><code class="caution">parent() の結果が空のパス ("") になりうる点に注意。
Path::new("a.txt").parent() は Some("") を返すので、そのまま fs::create_dir_all に渡すのは問題ないが、
exists() などで存在確認をすると、空のパスは存在しない扱いになる (カレントディレクトリとは別物)。</code></pre>

#### components で要素に分解する

`components()` は、パスを要素 (`Component`) に分けて順に返す。文字列を `split('/')` するより正確で、連続する区切り文字や、途中の `.`、末尾の `/` は取り除いて正規化される。

```rust
use std::path::Path;

let p = Path::new("/a//b/./c/../d.txt");
for c in p.components() {
    println!("{:?}", c);
}
// RootDir
// Normal("a")
// Normal("b")      ← 連続する // は1つ扱い
// Normal("c")      ← 途中の ./ は取り除かれる
// ParentDir        ← .. は解決されず、そのまま残る
// Normal("d.txt")
```

| `Component` のバリアント | 意味 |
| --- | --- |
| `Prefix` | Windows のドライブ (`C:`) や UNC など。Unix では現れない |
| `RootDir` | ルートの `/` |
| `CurDir` | 先頭の `.` (途中の `.` は取り除かれる) |
| `ParentDir` | `..` |
| `Normal(&OsStr)` | 通常の名前 |

`ancestors()` は、自身から順に親をたどって、ルートまでを返す (自身も含む)。

```rust
for a in Path::new("/foo/bar").ancestors() {
    println!("{}", a.display());
}
// /foo/bar
// /foo
// /
```

#### starts_with・strip_prefix・比較

`starts_with` / `ends_with` や `==` は、文字列ではなく要素 (component) 単位で比較する。

```rust
use std::path::Path;

let etc = Path::new("/etc");
println!("{}", Path::new("/etc/passwd").starts_with(etc)); // true
println!("{}", Path::new("/etcetera").starts_with(etc));   // false (文字列としては前方一致でも、要素が違う)

println!("{}", Path::new("/etc/resolv.conf").ends_with("resolv.conf")); // true
println!("{}", Path::new("/etc/resolv.conf").ends_with("conf"));        // false (要素単位)

// 連続する区切りや末尾の / の違いは無視される
assert_eq!(Path::new("a/b"), Path::new("a//b/"));
```

`strip_prefix` は、前の部分を取り除いた相対パスを `Result` で返す。基準のディレクトリからの相対パスを求めたいときに使う。

```rust
let full = Path::new("/home/me/proj/src/main.rs");
if let Ok(rel) = full.strip_prefix("/home/me/proj") {
    println!("{}", rel.display()); // src/main.rs
}
```

- 比較は字句的に行われるだけなので、`./a` と `a`、`a/../b` と `b` は等しくならない (先頭の `.` は要素として残る)。
- 大文字・小文字は区別して比較される。
- `PathBuf` は `Hash` / `Eq` / `Ord` を実装しているため、`HashMap` のキーや `sort()` の対象にできる。

#### 字句的な操作と、ファイルシステムを見る操作

`Path` のメソッドは、次の2種類に分かれる。

| 種類 | 主なメソッド |
| --- | --- |
| 字句的 (文字列として処理するだけで、ディスクは見ない) | `join`, `parent`, `file_name`, `extension`, `components`, `starts_with`, `strip_prefix`, `is_absolute`, `with_extension` |
| ファイルシステムを見る (I/O が発生する) | `exists`, `try_exists`, `is_file`, `is_dir`, `metadata`, `canonicalize`, `read_dir`, `read_link` |

字句的な操作は、存在しないパスに対しても使えて、`..` もシンボリックリンクも解決しない (`a/b/../c` は `a/b/../c` のまま)。

##### exists と try_exists

`exists()` は、権限がないなどの理由で確認できなかった場合も `false` を返す。「存在しない」と「確認できない」を区別したいときは、`io::Result<bool>` を返す `try_exists()` (Rust 1.63 以降) を使う。

```rust
match Path::new("secret.txt").try_exists() {
    Ok(true) => println!("ある"),
    Ok(false) => println!("ない"),
    Err(e) => println!("確認できない: {e}"), // 権限エラーなど
}
```

<pre><code class="tips">「exists() で確認してから開く」は、確認と使用の間に状況が変わりうる (TOCTOU)。
ファイルを使うのが目的なら、先に確認せず、そのまま開いて NotFound などのエラーを処理する方が確実。

match fs::read_to_string(&path) {
    Ok(text) => { /* ... */ }
    Err(e) if e.kind() == io::ErrorKind::NotFound => { /* なかった場合 */ }
    Err(e) => return Err(e),
}</code></pre>

##### 絶対パスにする: canonicalize と absolute

| | `canonicalize()` | `std::path::absolute()` (Rust 1.79 以降) |
| --- | --- | --- |
| パスの存在 | 必要 (なければ `Err`) | 不要 |
| シンボリックリンク | 解決する | 解決しない |
| `..` | 解決して取り除く | (Unix では) そのまま残る |
| ファイルシステムへのアクセス | する | しない |

- Windows の `canonicalize()` は、`\\?\C:\...` という形式 (verbatim パス) を返す。これを受け付けないツールに渡すと失敗することがあり、その場合は `dunce` クレートなどで通常の形に直す。
- 相対パスを基準のディレクトリ内に収めたいなど、実体を確認したい場合は `canonicalize`、存在しないパスも絶対パスにしたいだけなら `absolute` を使う。

#### プラットフォームによる違い

- パスの解釈は、実行している OS の規則に従う。Windows では `/` も区切り文字として使えるが、`\` が標準 (`std::path::MAIN_SEPARATOR` で確認できる)。
- Unix では `\` は区切り文字ではなく、ファイル名の一部になる。`Path::new(r"C:\a\b")` は、Linux では1つの `Normal` 要素になる。
- Windows のドライブ (`C:`) や UNC は `Component::Prefix` として現れ、`join` に別ドライブや絶対パスを渡すと、元のパスは置き換わる。

#### 実践例

##### ディレクトリ内の特定の拡張子のファイルを列挙する

```rust
use std::fs;
use std::io;
use std::path::{Path, PathBuf};

fn md_files(dir: &Path) -> io::Result<Vec<PathBuf>> {
    let mut files = Vec::new();
    for entry in fs::read_dir(dir)? {
        let path = entry?.path();
        // 拡張子を大文字・小文字を区別せずに比較する
        let is_md = path
            .extension()
            .is_some_and(|e| e.eq_ignore_ascii_case("md"));
        if is_md && path.is_file() {
            files.push(path);
        }
    }
    files.sort(); // read_dir の順序は不定。PathBuf は Ord を実装しているので並べ替えられる
    Ok(files)
}
```

##### ユーザー入力のパスを、基準のディレクトリの下に連結する

`join` は、渡されたパスが絶対パスだと元のパスを置き換え、`..` を含んでいれば基準ディレクトリの外に出られる。外部から受け取ったパスを連結する場合は、`components()` で中身を確認する。

```rust
use std::path::{Component, Path, PathBuf};

/// 相対パスだけを許可して、base の下に連結する
fn safe_join(base: &Path, user: &str) -> Option<PathBuf> {
    let user = Path::new(user);
    // 絶対パス (RootDir / Prefix) や ".." (ParentDir) を含むものは拒否する
    let ok = user
        .components()
        .all(|c| matches!(c, Component::Normal(_) | Component::CurDir));
    ok.then(|| base.join(user))
}
```

<pre><code class="caution">上の safe_join は字句的なチェックなので、base の下にあるシンボリックリンクを経由した外部への脱出は防げない。
厳密に守る必要がある場合は、連結した結果を canonicalize して、canonicalize した base で starts_with して確認する。</code></pre>

### std::io

| 型・トレイト | 説明 |
| --- | --- |
| `Read` | バイト列を読む (`read`, `read_to_string`, `read_to_end`) |
| `Write` | バイト列を書く (`write`, `write_all`, `flush`) |
| `BufRead` | バッファ付きで行単位などに読む (`read_line`, `lines`) |
| `BufReader<R>` | `Read` を包んで、内部にバッファを持たせる。`File` などを、少ないシステムコールで読める (詳しくは <a href="#bufreader">BufReader</a> を参照) |
| `io::Result<T>` | `Result<T, io::Error>` の別名 |

標準入力から1行読む。

```rust
use std::io;

fn main() -> io::Result<()> {
    let mut input = String::new();
    io::stdin().read_line(&mut input)?; // 末尾の改行も含まれる

    let n: i32 = input.trim().parse().expect("数値を入力してください");
    println!("{}", n * 2);
    Ok(())
}
```

すべての行を順に処理する場合は `lines()` を使う。

```rust
use std::io;

fn main() -> io::Result<()> {
    for line in io::stdin().lines() {
        let line = line?;
        println!("{line}");
    }
    Ok(())
}
```

`print!` は改行が来るまで出力されない (行バッファ) ため、改行なしのプロンプトを出す場合は `flush()` が必要。

```rust
use std::io::{self, Write};

print!("名前: ");
io::stdout().flush()?;
```

エラーの種類は `kind()` で判定できる。

```rust
use std::fs;
use std::io::ErrorKind;

match fs::read_to_string("config.txt") {
    Ok(text) => println!("{text}"),
    Err(e) if e.kind() == ErrorKind::NotFound => println!("ファイルがありません"),
    Err(e) => println!("読み込みに失敗: {e}"),
}
```

#### BufReader (バッファ付きの読み込み) <a id="bufreader"></a>

`BufReader<R>` は、任意の `Read` を包んで、**内部にバッファを持たせる**型である。`File` や `TcpStream` のように、`read` を呼ぶたびに OS へのシステムコール (カーネルへの要求) が発生する読み込み元を、少ない回数のシステムコールで、効率よく読めるようにする。さらに `BufRead` トレイトを実装するため、`read_line` や `lines` のような、行単位の読み込みも使えるようになる。

##### 仕組み

```text
読み込み元 (File など)
    │  read (1 回で、最大 容量 バイト。既定は 8 KiB)
    ▼
┌─────────────────────────────────┐
│ BufReader の内部バッファ         │ ◀── 呼び出し側の read / read_line / lines は、
└─────────────────────────────────┘     まず、ここから切り出して返す (システムコールなし)
```

- 呼び出し側が読むとき、バッファに**残りがあれば**、そこからコピーして返す。システムコールは発生しない。
- バッファが**空になったら**、読み込み元から、最大で容量いっぱいまで、まとめて読み込んで、バッファを埋める。
- バッファが空で、要求されたサイズが容量**以上**のときは、バッファを経由せず、読み込み元から直接読む (余分なコピーを避ける)。

仕組みは、読み込み元を数える自作の `Read` で確認できる。

```rust
use std::io::{BufReader, Read};

/// read が呼ばれた回数と、そのとき要求されたサイズを記録する
struct Counting<R> {
    inner: R,
    requests: Vec<usize>,
}

impl<R: Read> Read for Counting<R> {
    fn read(&mut self, buf: &mut [u8]) -> std::io::Result<usize> {
        self.requests.push(buf.len());
        self.inner.read(buf)
    }
}

fn main() -> std::io::Result<()> {
    let data = vec![b'x'; 100];
    let source = Counting { inner: &data[..], requests: Vec::new() };

    // 容量 8 バイトの BufReader
    let mut reader = BufReader::with_capacity(8, source);

    // 1 バイトずつ 20 回読む: 読み込み元には、8 バイトずつ要求される
    let mut one = [0u8; 1];
    for _ in 0..20 {
        reader.read_exact(&mut one)?;
    }
    println!("{:?}", reader.get_ref().requests); // [8, 8, 8]

    // バッファが空になるまで読んでから、容量以上のサイズを要求すると、直接読み込まれる
    let mut rest = [0u8; 4];
    reader.read_exact(&mut rest)?; // バッファの残り 4 バイトを使い切る
    let mut big = [0u8; 16];
    reader.read_exact(&mut big)?; // 16 バイトは、容量 (8) 以上なので、バッファを経由しない
    println!("{:?}", reader.get_ref().requests); // [8, 8, 8, 16]

    Ok(())
}
```

<pre><code class="tips">BufReader の効果は、「小さな読み込みを何度も繰り返す」ときに出る。1 回で、バッファより大きなサイズを読む場合は、バッファを通らないため、速くならないが、遅くもならない。
読み込み元が、すでにメモリ上にある (&amp;[u8] や Cursor) 場合は、システムコールがないため、BufReader で包んでも、速くはならない。</code></pre>

##### システムコールの回数

約 64 KiB のファイル (65,545 バイト) を、同じ内容で、読み方だけを変えて、`strace` で `read` システムコールの回数を数えた結果である (プログラムの起動時に発生する、数回の `read` を含む)。

| 読み方 | `read` の回数 | 説明 |
| --- | --- | --- |
| `File` を直接、1 バイトずつ `read` | 65,551 | バイト数と、ほぼ同じ回数 |
| `File::bytes()` | 65,551 | 内部で 1 バイトずつ `read` するため、上と同じ |
| `BufReader::new` で包んで、1 バイトずつ `read` | 15 | 8 KiB ずつ、まとめて読み込む |
| `BufReader::new` で包んで、`bytes()` | 15 | 同上 |
| `BufReader::with_capacity(64 * 1024, ...)` で、1 バイトずつ `read` | 8 | 容量を増やすと、さらに減る |
| `fs::read_to_string` | 7 | ファイルのサイズを先に調べて、一括で読む |

回数が、約 4,000 分の 1 に減っている。システムコールは、1 回ごとに、ユーザーモードとカーネルモードの切り替えを伴うため、回数が減ると、時間が大きく短縮される (実際の時間は、環境によって変わる)。

<pre><code class="caution">File の bytes() は、バッファがないため、1 バイトごとにシステムコールが発生する。大きなファイルに使うと、極端に遅くなる。
バイト単位で処理したい場合は、BufReader::new(file).bytes() のように、BufReader で包む。</code></pre>

#### BufReader の主なメソッド <a id="bufreader-methods"></a>

##### BufReader 自身のメソッド

| メソッド | 説明 |
| --- | --- |
| `BufReader::new(inner)` | 既定の容量 (現在は 8 KiB。将来、変わる可能性がある) で作る |
| `BufReader::with_capacity(n, inner)` | 容量を、n バイトにして作る |
| `buffer()` | 内部バッファに残っている、未読のデータを、`&[u8]` で返す。読み込みは行わない |
| `capacity()` | 内部バッファの容量 |
| `get_ref()` / `get_mut()` | 包んでいる読み込み元への、参照 / 可変な参照。直接読むと、バッファとずれるため、避ける |
| `into_inner()` | 包んでいる読み込み元を、取り出す。**バッファに残っていた未読のデータは、失われる** |
| `seek_relative(offset)` | 現在位置から、相対的に移動する。移動先が、バッファの範囲内なら、バッファを捨てない |

`peek(n)` (バッファを進めずに、先頭の n バイトを見る) は、現時点では、nightly の Rust でしか使えない不安定な API である (`bufreader_peek`)。

##### BufRead トレイトのメソッド

| メソッド | 説明 |
| --- | --- |
| `fill_buf()` | 内部バッファの内容を返す。空なら、読み込み元から読み込んで、埋める |
| `consume(n)` | バッファの先頭 n バイトを、「読み終えた」ことにする |
| `read_line(&mut String)` | 改行 (`\n`) まで読んで、`String` の**末尾に追加**する。改行も含まれる。戻り値は読んだバイト数で、`0` が EOF |
| `read_until(byte, &mut Vec<u8>)` | 指定したバイトまで読んで、`Vec<u8>` に追加する (区切りのバイトも含まれる) |
| `skip_until(byte)` | 指定したバイトまで、読み飛ばす (Rust 1.83 以降) |
| `lines()` | 行ごとの `io::Result<String>` を返すイテレータ。行末の `\n` と `\r\n` は取り除かれる |
| `split(byte)` | 指定したバイトで区切った、`io::Result<Vec<u8>>` を返すイテレータ (区切りは含まれない) |

`Read` トレイトのメソッド (`read`、`read_exact`、`read_to_string`、`read_to_end`、`bytes` など) も、そのまま使える。

```rust
use std::io::{BufRead, BufReader};

fn main() -> std::io::Result<()> {
    // &[u8] も Read を実装しているので、ファイルの代わりに使える
    let text = "alpha\r\nbeta\n\ngamma";

    // lines(): 改行は取り除かれる (\r\n も)
    let lines: Vec<String> = BufReader::new(text.as_bytes())
        .lines()
        .collect::<Result<_, _>>()?;
    println!("{lines:?}"); // ["alpha", "beta", "", "gamma"]

    // read_line(): 改行も含まれ、EOF で 0 を返す
    let mut reader = BufReader::new(text.as_bytes());
    let mut line = String::new();
    let n = reader.read_line(&mut line)?;
    println!("{n} {line:?}"); // 7 "alpha\r\n"

    // read_until(): 任意のバイトで区切る (区切りも含まれる)
    let mut reader = BufReader::new("a,b,c".as_bytes());
    let mut field = Vec::new();
    reader.read_until(b',', &mut field)?;
    println!("{:?}", String::from_utf8_lossy(&field)); // "a,"

    // split(): 区切りのバイトを含めずに、順に取り出す
    let fields: Vec<String> = BufReader::new("a,b,c".as_bytes())
        .split(b',')
        .map(|f| String::from_utf8(f.unwrap()).unwrap())
        .collect();
    println!("{fields:?}"); // ["a", "b", "c"]

    // skip_until(): 区切りまで読み飛ばす (Rust 1.83 以降)
    let mut reader = BufReader::new("# comment\nvalue".as_bytes());
    reader.skip_until(b'\n')?;
    let mut rest = String::new();
    reader.read_line(&mut rest)?;
    println!("{rest}"); // value

    Ok(())
}
```

##### fill_buf と consume

`fill_buf` と `consume` は、`BufRead` の最も基本の部品で、`read_line` や `lines` は、これらを使って作られている。バッファの中身を、**コピーせずに**、直接見て処理できる。

```rust
use std::io::{BufRead, BufReader};

fn main() -> std::io::Result<()> {
    let data = b"hello, world";
    let mut reader = BufReader::with_capacity(8, &data[..]);

    println!("{}", reader.buffer().len()); // 0 (まだ何も読み込んでいない)

    // fill_buf: バッファを埋めて、その内容を返す (最大で容量の 8 バイト)
    let chunk = reader.fill_buf()?;
    println!("{:?}", std::str::from_utf8(chunk)); // Ok("hello, w")

    // consume: 5 バイト分を、読み終えたことにする
    reader.consume(5);
    println!("{:?}", std::str::from_utf8(reader.buffer())); // Ok(", w")

    // 次の fill_buf は、バッファに残りがあるので、読み込み元を読まない
    println!("{:?}", std::str::from_utf8(reader.fill_buf()?)); // Ok(", w")
    Ok(())
}
```

<pre><code class="caution">fill_buf で得たスライスは、consume を呼ぶまで、バッファの先頭のまま、変わらない。処理した分だけ、consume で進めないと、同じデータを、何度も受け取って、無限ループになる。
fill_buf が空のスライスを返したら、EOF である。</code></pre>

#### BufRead を受け取る関数にする <a id="bufread-generic"></a>

ファイルを読む関数を、`File` や `&str` の引数ではなく、**`R: BufRead`** を受け取る形にすると、読み込み元を、差し替えられる。本番ではファイルや標準入力を渡し、テストでは、メモリ上のバイト列を渡せるため、テストファイルを用意しなくてよい。

```rust
use std::fs::File;
use std::io::{self, BufRead, BufReader};

/// 読み込み元に依存しない: BufRead を実装していれば、何でも受け取れる
fn count_words<R: BufRead>(reader: R) -> io::Result<usize> {
    let mut count = 0;
    for line in reader.lines() {
        count += line?.split_whitespace().count();
    }
    Ok(count)
}

fn main() -> io::Result<()> {
    // 引数があればファイル (BufReader で包む)、なければ標準入力 (すでに BufRead) を読む
    let count = match std::env::args().nth(1) {
        Some(path) => count_words(BufReader::new(File::open(path)?))?,
        None => count_words(io::stdin().lock())?,
    };
    println!("{count}");
    Ok(())
}

#[cfg(test)]
mod tests {
    use super::*;
    use std::io::Cursor;

    #[test]
    fn 空の入力は_0() {
        // &[u8] は BufRead を実装しているので、そのまま渡せる
        assert_eq!(count_words("".as_bytes()).unwrap(), 0);
    }

    #[test]
    fn 複数行を数える() {
        assert_eq!(count_words(Cursor::new("one two\nthree\n")).unwrap(), 3);
    }
}
```

| 読み込み元 | `BufRead` の実装 |
| --- | --- |
| `&[u8]` | 実装されている (テスト向き) |
| `Cursor<T>` (`T: AsRef<[u8]>`) | 実装されている (テスト向き。位置の確認もできる) |
| `StdinLock` (`io::stdin().lock()`) | 実装されている (すでにバッファ付き) |
| `File` / `TcpStream` | **実装されていない**。`BufReader::new(...)` で包む |

<pre><code class="tips">R: BufRead を引数に取る関数に、BufReader&lt;File&gt; を渡すときは、値で渡す (所有権を移す) と、あとで使えなくなる。続けて使いたいときは、&amp;mut reader を渡す (&amp;mut R も BufRead を実装している)。</code></pre>

#### BufReader の使い方の注意点 <a id="bufreader-caution"></a>

##### 途中まで読んで、残りを別の処理に渡す

`lines()` は、`self` を消費する。途中でやめて、同じリーダーで続けたいときは、`by_ref()` で、借用して使う。

```rust
use std::io::{BufRead, BufReader, Read};

fn main() -> std::io::Result<()> {
    let text = "header1\nheader2\nbody1\nbody2\n";
    let mut reader = BufReader::new(text.as_bytes());

    // 先頭の 2 行 (ヘッダー) だけを読む。by_ref() で、reader の所有権を、保つ
    let header: Vec<String> = reader
        .by_ref()
        .lines()
        .take(2)
        .collect::<Result<_, _>>()?;
    println!("{header:?}"); // ["header1", "header2"]

    // 残りは、同じ reader から、続けて読める
    let body: Vec<String> = reader.lines().collect::<Result<_, _>>()?;
    println!("{body:?}"); // ["body1", "body2"]
    Ok(())
}
```

##### UTF-8 でない行

`lines()` と `read_line()` は、UTF-8 として読めない行で、`ErrorKind::InvalidData` のエラーを返す。ログなど、文字コードが保証されないデータは、`read_until` で、バイト列として読んで、`String::from_utf8_lossy` で、変換する。

```rust
use std::io::{BufRead, BufReader, ErrorKind};

fn main() -> std::io::Result<()> {
    // 2 行目が、UTF-8 として、不正なバイト列 (0xFF)
    let data: &[u8] = b"ok\n\xFF\xFE\nnext\n";

    // lines(): 不正な行だけが Err になり、その後の行は読める
    for line in BufReader::new(data).lines() {
        match line {
            Ok(s) => println!("Ok({s})"),
            Err(e) if e.kind() == ErrorKind::InvalidData => println!("不正な行"),
            Err(e) => return Err(e),
        }
    }

    // read_until: バイト列として読んで、不正な部分を U+FFFD に置き換える
    let mut reader = BufReader::new(data);
    let mut buf = Vec::new();
    while reader.read_until(b'\n', &mut buf)? > 0 {
        let line = String::from_utf8_lossy(&buf);
        println!("{:?}", line.trim_end());
        buf.clear(); // read_until は追記するので、毎回クリアする
    }
    Ok(())
}
```

```text
Ok(ok)
不正な行
Ok(next)
"ok"
"��"
"next"
```

<pre><code class="caution">lines().filter_map(Result::ok) は、読み込みの失敗が続くと、無限ループになる可能性があるため、clippy の lines_filter_map_ok が警告する (代わりに map_while(Result::ok) を提案する)。
ただし、map_while(Result::ok) も、最初のエラーで、残りの行をすべて無視して、エラーを黙って捨てる。読み込みの失敗 (ディスクのエラーなど) と、文字コードの不正を、見逃さないために、? か match で、Err を処理する。</code></pre>

##### バッファの未読データが失われる場合

`BufReader` は、読み込み元から、容量いっぱいまで先に読み込んでいる。そのため、`into_inner()` で、読み込み元を取り出したり、`BufReader` を `drop` したりすると、**バッファに残っていた、未読のデータは、失われる**。

```rust
use std::io::{BufRead, BufReader, Cursor};

fn main() -> std::io::Result<()> {
    let source = Cursor::new("first\nsecond\nthird\n");
    let mut reader = BufReader::new(source);

    // 1 行だけ読む
    let mut line = String::new();
    reader.read_line(&mut line)?;
    println!("{line:?}"); // "first\n"

    // 読み込み元を取り出す: 位置は、1 行目の末尾 (6 バイト目) ではなく、データの末尾 (19 バイト目) まで進んでいる
    let source = reader.into_inner();
    println!("{}", source.position()); // 19

    Ok(())
}
```

| 状況 | 結果 |
| --- | --- |
| `into_inner()` で、読み込み元を取り出す | 取り出した読み込み元は、バッファに読み込み済みの分だけ、先に進んでいる |
| `BufReader` を `drop` する | バッファの内容は、捨てられる |
| 同じストリームに、複数の `BufReader` を作る | それぞれが、先読みするため、データが欠ける |

<pre><code class="caution">同じ TcpStream や File に、別々の BufReader を、何度も作り直して読むと、先読みされたデータが失われる。
1 つのストリームには、BufReader を 1 つだけ作り、それを、最後まで使い続ける。複数の関数に渡すときは、&amp;mut で、借用して渡す。</code></pre>

##### シーク (位置の移動)

`BufReader<R>` は、`R` が `Seek` を実装していれば、`Seek` も実装する。

| メソッド | バッファの扱い |
| --- | --- |
| `seek(...)` | 常に、バッファを**捨てる** (移動先が、バッファの範囲内でも) |
| `seek_relative(offset)` | 移動先が、バッファの範囲内なら、バッファを**捨てない** (効率がよい) |
| `stream_position()` | バッファを考慮した、論理的な現在位置を返す |

```rust
use std::io::{BufRead, BufReader, Cursor, Read, Seek};

fn main() -> std::io::Result<()> {
    let mut reader = BufReader::new(Cursor::new("0123456789"));

    let mut first = String::new();
    reader.by_ref().take(4).read_line(&mut first)?; // 4 バイト読む: "0123"
    println!("{first}"); // 0123
    println!("{}", reader.stream_position()?); // 4 (論理的な位置)

    // 2 バイト戻る: バッファの範囲内なので、バッファは維持される
    reader.seek_relative(-2)?;
    println!("{}", !reader.buffer().is_empty()); // true
    println!("{}", reader.stream_position()?); // 2

    // seek は、バッファを捨てる
    reader.rewind()?;
    println!("{}", reader.buffer().is_empty()); // true
    Ok(())
}
```

##### 容量の調整

| 項目 | 内容 |
| --- | --- |
| 既定の容量 | 8 KiB (`BufReader::new`)。標準ライブラリのドキュメントでは、「現在は 8 KiB だが、将来、変わる可能性がある」とされている |
| 増やす場合 | 大きなファイルを、先頭から末尾まで、順に読む場合に、システムコールの回数を、さらに減らせる (例: 64 KiB) |
| 減らす場合 | メモリに制約があり、読み込み元が、多数ある場合 (数百の接続を、それぞれ、バッファ付きで読む場合など) |
| 注意 | 容量を増やしても、1 回の読み込みで、読み込み元が返すサイズ以上には、一度に読めない (ネットワークでは、届いた分だけ) |

```rust
use std::io::BufReader;

fn main() {
    // 64 KiB のバッファで、大きなファイルを読む
    let data = [0u8; 4];
    let reader = BufReader::with_capacity(64 * 1024, &data[..]);
    println!("{}", reader.capacity()); // 65536
}
```

<pre><code class="tips">容量を変えて、速くなるかどうかは、環境と読み込み元に依存する。変更する前に、実際のデータで、計測する。
ほとんどの用途は、既定の容量 (BufReader::new) で、十分に速い。</code></pre>

##### 他の型との関係

| 型 | 内容 |
| --- | --- |
| `BufWriter<W>` | 書き込み側の対応する型。小さな `write` をまとめる。最後に `flush()` するか、`drop` で書き出される |
| `LineWriter<W>` | 改行ごとに、書き出す (`stdout` の動作と、同じ考え方) |
| `StdinLock` | すでに、バッファ付きで、`BufRead` を実装しているため、`BufReader` で包む必要がない |
| `tokio::io::BufReader` | 非同期版。`AsyncBufReadExt` の `lines()` などと組み合わせて使う |

<pre><code class="tips">ファイルを丸ごと読むだけなら、BufReader よりも、fs::read_to_string や fs::read の方が、簡潔で、読み込み回数も、少ない。
BufReader は、行単位や、区切り単位で、少しずつ処理するときや、巨大なファイルを、メモリに載せずに処理するときに使う。</code></pre>

### std::env

| 関数 | 説明 |
| --- | --- |
| `env::args()` | コマンドライン引数のイテレータ (最初の要素は実行ファイル自身) |
| `env::var(key)` | 環境変数を取得する (未設定または Unicode でない場合は `Err`) |
| `env::vars()` | すべての環境変数のイテレータ |
| `env::current_dir()` | カレントディレクトリ |
| `env::current_exe()` | 実行中のファイルのパス |

```rust
use std::env;

fn main() {
    // コマンドライン引数 (args[0] は実行ファイル自身)
    let args: Vec<String> = env::args().collect();

    // 環境変数 (未設定なら Err)
    let home = env::var("HOME").unwrap_or_else(|_| String::from("(未設定)"));
    println!("{args:?} {home}");

    let cwd = env::current_dir().unwrap();
    println!("{}", cwd.display());
}
```

<pre><code class="tips">env::args() は、引数が Unicode でないとパニックする。その場合は env::args_os() を使う。
引数が複雑になる場合は、外部クレートの clap を使う (CLIでよく使うエコシステムを参照)。</code></pre>

### std::process

`Command` で外部コマンドを実行する。

| メソッド | 説明 |
| --- | --- |
| `output()` | 終了を待ち、標準出力・標準エラー・終了ステータスをまとめて取得する |
| `status()` | 終了を待ち、終了ステータスだけを取得する (出力は親プロセスの端末にそのまま出る) |
| `spawn()` | 起動だけして `Child` を返す (待たずに他の処理ができる) |

```rust
use std::process::Command;

fn main() -> std::io::Result<()> {
    let output = Command::new("echo").arg("hello").output()?;
    println!("status: {}", output.status);
    print!("{}", String::from_utf8_lossy(&output.stdout));

    let status = Command::new("ls").args(["-l", "-a"]).status()?;
    if !status.success() {
        eprintln!("ls が失敗しました");
    }
    Ok(())
}
```

<pre><code class="caution">Command::new はシェルを介さない。パイプ (|) やワイルドカード (*) は展開されない。
process::exit(code) は即座にプロセスを終了し、デストラクタが実行されない。終了コードを制御したい場合は main から ExitCode を返す。</code></pre>

### std::time

| 型 | 説明 |
| --- | --- |
| `Instant` | 経過時間の計測用。単調に増加し、システム時刻の変更の影響を受けない |
| `SystemTime` | 現在の日時 (壁時計)。`UNIX_EPOCH` からの経過時間などを取得できる |
| `Duration` | 時間の長さ。`Duration::from_secs(1)`、`Duration::from_millis(500)` など |

```rust
use std::thread;
use std::time::{Duration, Instant};

let start = Instant::now();
thread::sleep(Duration::from_millis(100)); // 計測したい処理の代わり
println!("{:?} かかった", start.elapsed()); // 例: 100.3ms
```

```rust
use std::time::{SystemTime, UNIX_EPOCH};

let secs = SystemTime::now().duration_since(UNIX_EPOCH).unwrap().as_secs();
```

<pre><code class="tips">日付・タイムゾーンの扱いは標準ライブラリにない。chrono や time などの外部クレートを使う。
経過時間の計測には、SystemTime ではなく Instant を使う。</code></pre>

### std::thread

`thread::spawn` でスレッドを起動し、`join()` で終了を待つ。スレッドの戻り値は `join()` で受け取れる。

```rust
use std::thread;

let handle = thread::spawn(|| {
    println!("別スレッド");
    42
});
let result = handle.join().unwrap(); // 42 (スレッドの終了を待つ)
```

`thread::scope` を使うと、スコープ内のスレッドがスコープ終了時に自動で `join` されるため、ローカル変数を借用できる (`spawn` は `'static` を要求するため、通常は `move` が必要)。

```rust
use std::thread;

let v = vec![1, 2, 3];
thread::scope(|s| {
    s.spawn(|| println!("{:?}", v));   // ローカル変数 v を借用できる
    s.spawn(|| println!("{}", v.len()));
});
```

共有データを可変にするには `Arc<Mutex<T>>` を使う (<a href="#mutex">Mutex&lt;T&gt;</a> を参照)。<br>
パニックの扱い、`Builder`、スレッドプール、`Condvar` など、スレッドの詳しい説明は、<a href="#thread">スレッド</a> を参照。

#### チャネル (mpsc)

`mpsc` は複数の送信側 (multiple producer) と1つの受信側 (single consumer) を持つチャネルで、スレッド間でメッセージを送る。

```rust
use std::sync::mpsc;
use std::thread;

fn main() {
    let (tx, rx) = mpsc::channel();

    for id in 0..3 {
        let tx = tx.clone(); // 送信側は clone して各スレッドに渡す
        thread::spawn(move || {
            tx.send(format!("worker {id}")).unwrap();
        });
    }
    drop(tx); // 元の送信側を閉じる (忘れると受信側のループが終わらない)

    for msg in rx { // すべての送信側が drop されるとループが終わる
        println!("{msg}");
    }
}
```

### std::sync

`Arc` / `Mutex` / `mpsc` 以外にも、次の型がある。

| 型 | 説明 |
| --- | --- |
| `atomic::AtomicUsize` など | ロックなしでスレッド間から読み書きできる整数・bool |
| `OnceLock<T>` | 一度だけ初期化できる値 (Rust 1.70 以降) |
| `LazyLock<T>` | 最初にアクセスされたときに初期化される値 (Rust 1.80 以降) |
| `Condvar` / `Barrier` | 条件が整うまでの待機 / 複数スレッドの待ち合わせ |

```rust
use std::collections::HashMap;
use std::sync::atomic::{AtomicUsize, Ordering};
use std::sync::{LazyLock, OnceLock};

static COUNTER: AtomicUsize = AtomicUsize::new(0);

// 初回アクセス時に一度だけ初期化される (グローバルなテーブルなどに)
static TABLE: LazyLock<HashMap<&str, i32>> = LazyLock::new(|| HashMap::from([("a", 1), ("b", 2)]));

static CONFIG: OnceLock<String> = OnceLock::new();

fn main() {
    COUNTER.fetch_add(1, Ordering::Relaxed);
    println!("{}", COUNTER.load(Ordering::Relaxed)); // 1

    println!("{:?}", TABLE.get("a")); // Some(1)

    CONFIG.set("production".to_string()).unwrap(); // 2回目の set は Err になる
    println!("{}", CONFIG.get().unwrap());
}
```

<pre><code class="tips">アトミック操作の Ordering (メモリ順序) は、単純なカウンタなら Relaxed で足りる。
迷ったら、最も厳しい SeqCst を選べば安全。</code></pre>

### std::mem

`&mut` 参照の先の値は、そのままムーブして取り出せない。代わりに、別の値と入れ替えることで取り出す。

| 関数 | 説明 |
| --- | --- |
| `mem::swap(&mut a, &mut b)` | 2つの値を入れ替える |
| `mem::replace(&mut a, new)` | 新しい値を入れて、古い値を返す |
| `mem::take(&mut a)` | `Default` の値を入れて、古い値を返す |

```rust
use std::mem;

let mut a = 1;
let mut b = 2;
mem::swap(&mut a, &mut b); // a = 2, b = 1

let mut name = String::from("old");
let old = mem::replace(&mut name, String::from("new")); // old = "old", name = "new"

let mut v = vec![1, 2, 3];
let taken = mem::take(&mut v); // taken = [1, 2, 3], v = []
```

<pre><code class="tips">Option&lt;T&gt; には同様のメソッド take() / replace() がある。
例: let x = opt.take(); // opt は None になり、元の値が x に入る</code></pre>

### std::cmp

```rust
use std::cmp::{max, min, Ordering, Reverse};

let a = max(3, 5); // 5
let b = min(3, 5); // 3

let x: i32 = 3;
match x.cmp(&5) {
    Ordering::Less => println!("小さい"),
    Ordering::Equal => println!("等しい"),
    Ordering::Greater => println!("大きい"),
}

let mut v = vec![3, 1, 2];
v.sort_by_key(|&n| Reverse(n)); // 降順: [3, 2, 1]
```

`f64` は `Ord` を実装しないため `sort()` は使えない。`total_cmp` を使う。

```rust
let mut f: Vec<f64> = vec![2.5, 1.0, 3.7];
f.sort_by(|a, b| a.total_cmp(b)); // [1.0, 2.5, 3.7]
```

### std::iter

イテレータを作る関数が用意されている。

| 関数 | 説明 |
| --- | --- |
| `iter::repeat(x)` | `x` を無限に繰り返す (`take(n)` で個数を絞る) |
| `iter::once(x)` | `x` を1回だけ返す |
| `iter::successors(first, f)` | 前の値から次の値を作り続ける (`None` を返すと終わる) |
| `iter::from_fn(f)` | クロージャが返す値を順に取り出す (`None` を返すと終わる) |

```rust
use std::iter;

let ab: Vec<_> = iter::repeat("ab").take(3).collect(); // ["ab", "ab", "ab"]

// 1, 2, 4, 8, 16
let powers: Vec<u32> = iter::successors(Some(1u32), |&x| x.checked_mul(2))
    .take(5)
    .collect();

let mut n = 0;
let counter: Vec<i32> = iter::from_fn(|| {
    n += 1;
    if n <= 3 { Some(n) } else { None }
})
.collect(); // [1, 2, 3]
```

### 標準ライブラリにないもの

次のような機能は標準ライブラリに含まれないため、外部クレートを使う。

| 用途 | 代表的なクレート |
| --- | --- |
| 乱数 | `rand` |
| 正規表現 | `regex` |
| 日付・タイムゾーン | `chrono`, `time` |
| JSON・TOML などの読み書き | `serde`, `serde_json`, `toml` |
| 非同期処理 | `tokio` |
| HTTP クライアント | `reqwest` |
| コマンドライン引数のパース | `clap` |

詳しくは <a href="#ecosystem">CLI でよく使うエコシステム</a> を参照。

---

## アトリビュート <a id="attribute" data-name="アトリビュート"></a>

アトリビュートはモジュール、クレート、要素に対するメタデータで、

- コンパイル時の条件分岐
- クレート名、バージョン、種類 (バイナリか、ライブラリか) の設定
- リントの無効化
- コンパイラ付属の機能(マクロ、グロブ、インポートなど)の使用
- 外部ライブラリへのリンク
- ユニットテスト用の関数を明示
- ベンチマーク用の関数を明示

の用途がある。

アトリビュートがクレート全体に適用される場合は<br>
`#![crate_attribute]`<br>
と書き、モジュールや要素に適用される場合は<br>
`#[item_attribute]`<br>
と書く。

### よく使うアトリビュート

| アトリビュート | 説明 |
| --- | --- |
| `#[derive(Debug, Clone, PartialEq)]` | トレイトの実装を自動生成する |
| `#[allow(...)]` / `#[warn(...)]` / `#[deny(...)]` | リント (警告) のレベルを変える |
| `#[expect(...)]` | 警告が出ることを想定する。出なくなったら教えてくれる (Rust 1.81 以降) |
| `#[cfg(test)]` / `#[cfg(target_os = "windows")]` | 条件付きコンパイル |
| `#[test]` | テスト関数であることを示す |
| `#[inline]` | インライン展開のヒント |
| `#[must_use]` | 戻り値を使わないと警告する |

---

## マクロ <a id="macro" data-name="マクロ"></a>

文字列のフォーマット系マクロは <a href="#string-formatting">こちら</a> を参照。

### よく使うマクロ

| マクロ | 説明 |
| --- | --- |
| `vec![]` | `Vec` を作る |
| `assert!` / `assert_eq!` / `assert_ne!` | 条件を検査する (<a href="#test">テスト</a> を参照) |
| `panic!` | パニックを起こす |
| `todo!()` / `unimplemented!()` | 未実装の目印。到達するとパニックするが、どんな型としてもコンパイルが通る |
| `unreachable!()` | 到達しないはずの分岐に書く |
| `matches!(x, pat)` | 値がパターンに一致するかを `bool` で返す |
| `include_str!("file")` | コンパイル時にファイルを文字列として埋め込む |
| `env!("NAME")` | コンパイル時に環境変数を読む |

自作のマクロは `macro_rules!` で定義できる。

```rust
macro_rules! square {
    ($x:expr) => {
        $x * $x
    };
}

println!("{}", square!(3)); // 9
```

`#[derive(...)]` のような手続きマクロは、これとは別の仕組みで実装される。

### fmt::Debug

主に開発用の機能で、構造体や enum の定義の前に、以下のようにアトリビュート `#[derive(Debug)]` を追加するだけで、

```rust
#[derive(Debug)]
struct Rectangle {
    width: u32,
    height: u32,
}
```

`{:?}` により、デバッグ用の出力を得られる。

```rust
println!("{:?}", rect);
// Rectangle { width: 30, height: 50 }
```

または `{:#?}` により、整形された読みやすい形で出力される。

```rust
println!("{:#?}", rect);
// Rectangle {
//     width: 30,
//     height: 50,
// }
```

### fmt::Display

エンドユーザー (アプリ利用者) のための機能で、自由に表示形式を定義できる。

```rust
use std::fmt;

struct User {
    id: u32,
    name: String,
}

// Display トレイトを手動で実装する
impl fmt::Display for User {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        // ユーザーに id は見せず、名前だけを表示したい
        write!(f, "User: {}", self.name)
    }
}
```

```rust
let u = User {
    id: 32,
    name: String::from("Alice"),
};
println!("{u}"); // User: Alice
```

---

## CLI でよく使うエコシステム <a id="ecosystem" data-name="CLI でよく使うエコシステム"></a>

### 引数パース

`std::env::args()` は生の文字列しか返さないため、`--help` の生成、サブコマンド、型変換、バリデーションを自前で書くことになる。

- **clap**: 事実上の標準。`derive` 機能を使うと、構造体を定義するだけでパーサー・ヘルプ・補完スクリプトまで得られる。
- **lexopt / pico-args**: 依存を極力増やしたい小規模ツール向けの軽量な選択肢。

```rust
use clap::Parser;

/// 簡単な挨拶ツール
#[derive(Parser, Debug)]
#[command(version, about)]
struct Cli {
    /// 挨拶する相手の名前
    name: String,

    /// 繰り返す回数
    #[arg(short, long, default_value_t = 1)]
    count: u8,

    /// 詳細ログを出す (環境変数 VERBOSE でも指定可)
    #[arg(short, long, env = "VERBOSE")]
    verbose: bool,
}

fn main() {
    let cli = Cli::parse();
    for _ in 0..cli.count {
        println!("こんにちは、{}さん！", cli.name);
    }
}
```

`env = "..."` を指定すると、`std::env::var` で行っていた環境変数のフォールバックも宣言的に書ける (`Cargo.toml` では `clap = { version = "4", features = ["derive", "env"] }`)。

### エラーハンドリング

`main` が `Result` を返せるようになっても、エラー型の定義や文脈の付与には手間がかかる。<br>
まずは `std` だけで自作エラーを書く方法を押さえ、そのあとに手間を減らすクレートを見ていく。

#### `std::error::Error` トレイトの基本

自作のエラー型を「エラーとして扱える」ようにするには、次の3点を満たす必要がある。

- `Debug` を実装する (通常は `#[derive(Debug)]`)
- `Display` を実装する (ユーザーに見せるメッセージ)
- `std::error::Error` を実装する (中身が空でもよい)

`Error` トレイトの `source()` は、原因となった下位のエラーを返すメソッドである。<br>
これを実装しておくと、エラーの連鎖 (チェーン) をたどれる。<br>
なお、旧来の `description()` は非推奨なので実装しない。

最小の例は次のとおり。

```rust
use std::error::Error;
use std::fmt;

#[derive(Debug)]
struct EmptyInputError;

impl fmt::Display for EmptyInputError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "入力が空です")
    }
}

impl Error for EmptyInputError {} // source() は既定で None
```

#### 実用的なパターン: `enum` + `From` + `source()`

実際の CLI では、「IO エラー」「パースエラー」「独自の検証エラー」など複数の失敗要因があるため、1つの enum にまとめるのが定番。

```rust
use std::error::Error;
use std::fmt;
use std::fs;
use std::io;
use std::num::ParseIntError;

#[derive(Debug)]
enum ConfigError {
    // どのファイルかを持たせたいので、フィールド付きにする
    Io { path: String, source: io::Error },
    InvalidPort(ParseIntError),
    MissingKey(&'static str),
}

impl fmt::Display for ConfigError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            ConfigError::Io { path, .. } => write!(f, "{path} を読み込めませんでした"),
            ConfigError::InvalidPort(_) => write!(f, "ポート番号が不正です"),
            ConfigError::MissingKey(key) => write!(f, "設定キー `{key}` がありません"),
        }
    }
}

impl Error for ConfigError {
    fn source(&self) -> Option<&(dyn Error + 'static)> {
        match self {
            ConfigError::Io { source, .. } => Some(source),
            ConfigError::InvalidPort(e) => Some(e),
            ConfigError::MissingKey(_) => None,
        }
    }
}

// `?` で ParseIntError を自動変換するための実装
impl From<ParseIntError> for ConfigError {
    fn from(e: ParseIntError) -> Self {
        ConfigError::InvalidPort(e)
    }
}

fn load_port(path: &str) -> Result<u16, ConfigError> {
    // パス情報を足したいので、From ではなく map_err で包む
    let text = fs::read_to_string(path).map_err(|source| ConfigError::Io {
        path: path.to_string(),
        source,
    })?;

    let value = text
        .lines()
        .find_map(|line| line.strip_prefix("port="))
        .ok_or(ConfigError::MissingKey("port"))?;

    Ok(value.trim().parse::<u16>()?) // ここで From<ParseIntError> が使われる
}
```

ポイントは次のとおり。

- **`?` の仕組み**: `?` はエラー時に `From::from(e)` を呼んで型を変換する。<br>
つまり `impl From<X> for MyError` を書くと、`?` だけで `X` を `MyError` に変換できる。
- **`From` を実装するか `map_err` を使うか**: 追加情報 (ファイルパスなど) を載せたいときは `map_err` で包む。<br>同じ `io::Error` でも「どのファイルか」を区別できるようになる。
- **`Display` と `source()` の役割分担**: `Display` には「この層で何が失敗したか」だけを書く。原因のメッセージは `source()` 側に任せる。<br>両方に同じ内容を入れると、チェーンを表示したときに二重になる。
- **メッセージの書式**: 慣例として、英語なら小文字始まり・末尾にピリオドなしにする。<br>上位層が `: ` でつなぐ前提だから。

エラーチェーンを自分で表示するには、`source()` をたどる。終了コードも制御したいので、`ExitCode` を返す形にする。

```rust
use std::error::Error;
use std::process::ExitCode;

fn run() -> Result<(), ConfigError> {
    let port = load_port("config.txt")?;
    println!("port = {port}");
    Ok(())
}

fn main() -> ExitCode {
    if let Err(e) = run() {
        eprintln!("error: {e}");
        let mut cause = e.source();
        while let Some(c) = cause {
            eprintln!("  caused by: {c}");
            cause = c.source();
        }
        return ExitCode::from(2);
    }
    ExitCode::SUCCESS
}
```

#### `Box<dyn Error>`: 型を定義せずに済ませる

小さなツールなら、エラー型を定義せず `Box<dyn Error>` で受ける方法もある。<br>
`Error` を実装した型なら何でも `?` で変換され、`&str` や `String` も `.into()` でエラーにできる。

```rust
use std::error::Error;

fn run() -> Result<(), Box<dyn Error>> {
    let n: i32 = "abc".parse()?; // ParseIntError が自動で Box 化される
    if n < 0 {
        return Err("負の値は指定できません".into()); // &str から変換
    }
    Ok(())
}
```

注意点は次のとおり。

- **`main` が `Err` を返した場合の表示は `Debug` 形式**。<br>自作エラーを `Box<dyn Error>` で返すと、`Display` ではなく `Debug` の出力 (`MissingKey("port")` のような形) が出る。<br>見せ方を整えたいなら、上の `main` のように自前で表示する。
- **マルチスレッドで渡すなら `Box<dyn Error + Send + Sync>`** にする。
- 呼び出し側で種類を判定したいときは、`downcast_ref` で元の型に戻せる。<br>ただし多用するなら、素直に enum にしたほうが網羅性チェックが効く。

```rust
if let Some(ConfigError::MissingKey(key)) = e.downcast_ref::<ConfigError>() {
    eprintln!("`{key}` を設定してください");
}
```

#### `thiserror` で定型コードを減らす

`Display` / `Error` / `From` の実装は、`thiserror` (`cargo add thiserror`) を使うとほぼ属性だけで書ける。

```rust
use std::io;
use std::num::ParseIntError;

#[derive(Debug, thiserror::Error)]
enum ConfigError {
    #[error("{path} を読み込めませんでした")]
    Io {
        path: String,
        #[source]
        source: io::Error,
    },

    #[error("ポート番号が不正です")]
    InvalidPort(#[from] ParseIntError), // From と source() を同時に生成

    #[error("設定キー `{0}` がありません")]
    MissingKey(&'static str),
}
```

- `#[error("...")]` が `Display` を生成する。`{0}` やフィールド名で値を埋め込める。
- `#[from]` は `From` の実装と `source()` の両方を生成する。
- `#[source]` は `source()` だけを生成する (`source` という名前のフィールドは自動で認識される)。

生成されるのは通常の `std::error::Error` の実装なので、先ほどの `main` のチェーン表示や `downcast_ref` はそのまま使える。

#### `anyhow` との使い分け

| 状況 | 向いているもの |
| --- | --- |
| ライブラリ。呼び出し側がエラーの種類で分岐する | 自作 enum (`thiserror` または手書き) |
| アプリのトップレベル。ユーザーに表示して終了するだけ | `anyhow::Result` + `.context(...)` |
| 外部依存を増やしたくない小さなツール | `Box<dyn Error>` |

実際には、**下位のモジュールは `thiserror` で型を定義し、`main` 付近では `anyhow` で束ねる**組み合わせがよく使われる。<br>
`thiserror` のエラーは `Error` を実装しているため、そのまま `?` で `anyhow::Error` に変換される。

```rust
use anyhow::{Context, Result};

fn main() -> Result<()> {
    let port = load_port("config.txt")
        .context("設定の読み込みに失敗しました")?; // ConfigError を anyhow で包む
    println!("port = {port}");
    Ok(())
}
```

`bail!` / `anyhow!` を使うと、エラー型を定義せずにその場でエラーを作れる。

```rust
use anyhow::{bail, Result};

fn check(n: i32) -> Result<()> {
    if n < 0 {
        bail!("負の値は指定できません: {n}"); // return Err(anyhow!(...)) の短縮形
    }
    Ok(())
}
```

`main` から `Err` が返ると、プロセスは終了コード 1 で終了し、エラーチェーンが stderr に出力される。<br>
`process::exit` を直接呼ばなくて済むため、デストラクタも正しく実行される。<br>
終了コードを細かく制御したい場合は `std::process::ExitCode` を返す形が便利。

### シリアライズ・設定ファイル

- **serde**: シリアライズ／デシリアライズのフレームワーク。ほぼすべてのフォーマット系クレートの土台。
- **serde_json / toml**: JSON・TOML の読み書き。<br>CLI の出力を `--json` で機械可読にする用途でも多用される。
- **YAML**: かつて標準的だった `serde_yaml` は 2024 年に開発が終了しており (`serde_yml` も非推奨)、新規で使う場合は、現在メンテナンスされているクレート (`serde-saphyr` など) を crates.io で確認する (2026 年 11 月時点)。
- **directories** (または `dirs`): OS ごとの設定・キャッシュディレクトリ (`~/.config` や `%APPDATA%` など) を取得する。

### ターミナル出力・対話

- **owo-colors / colored**: 文字色・装飾。
- **indicatif**: プログレスバーやスピナー。
- **dialoguer / inquire**: 確認プロンプト、選択式メニュー、パスワード入力などの対話 UI。
- **comfy-table**: 表形式の整形出力。

色付き出力は、パイプやリダイレクト時には無効にするのがマナー。環境変数 `NO_COLOR` が設定されている場合も無効にするのが慣例。<br>
標準ライブラリの `std::io::IsTerminal` (Rust 1.70 以降) で、出力先が端末かどうかを判定できる。

```rust
use std::io::{self, IsTerminal};

let use_color = io::stdout().is_terminal();
```

### 補足: ファイル読み込み手法の使い分け

ファイルを読む方法は大きく3つあり、「何をどの単位で処理したいか」で選び分ける。

| 手法 | 内部動作・仕組み | メリット | デメリット・注意点 |
| --- | --- | --- | --- |
| `fs::read_to_string` / `fs::read` | ファイルを開いてメタデータからサイズを取得し、その分の容量を `String` / `Vec<u8>` に事前確保して、全データを読み切る。 | ・コードが最も簡潔 (1行) <br>・サイズを事前に把握するため再アロケーションが起きにくい | ・ファイルサイズに比例してメモリを消費する<br>・全体を読み終えるまで処理を始められない<br>・`read_to_string` は UTF-8 でないと `InvalidData` エラーになる |
| `File::open` + `Read` | 呼び出し側が用意したバッファ (配列など) に対し、`read` のたびに OS のシステムコールを発行する。`File` 自体にはバッファがない。 | ・一度に読むサイズを細かく制御できる<br>・バイナリ形式のヘッダ解析など、読む範囲が決まっている用途に向く | ・数 B〜数 KB の小さな読み込みをループで繰り返すと、システムコールのオーバーヘッドで極端に遅くなる<br>・`read` は要求より少ないバイト数しか返さないことがあるため、`read_exact` や `read_to_end` の使い分けが必要 |
| `BufReader` | 内部に固定サイズのバッファ (標準8KiB) を持ち、まとめて読み込んでメモリ上から少しずつ切り出して返す。 | ・1行単位や小さな塊での繰り返し読み込みが圧倒的に速い<br>・巨大ファイルでもメモリ使用量が一定 (バッファサイズ分) <br>・`lines()` や `read_line()` など `BufRead` の便利なメソッドが使える | ・全体を一括で読むだけなら、`fs::read_to_string` のほうが簡潔で、バッファ分のコピーも発生しない<br>・`lines()` は1行ごとに新しい `String` を確保する |

#### 選び方の目安

- **設定ファイルなど小さなファイルを丸ごと読む** → `fs::read_to_string`
- **ログのような大きなファイルを1行ずつ処理する** → `BufReader` + `lines()`
- **バイナリを決まったサイズで読む** → `File` + `read_exact`
- **途中で処理を打ち切りたい (先頭だけ見たい、`grep` 的な検索など)** → `BufReader` (全体を読み込まずに済む)

```rust
use std::fs::File;
use std::io::{self, BufRead, BufReader};

fn count_matching_lines(path: &str, keyword: &str) -> io::Result<usize> {
    let file = File::open(path)?;
    let reader = BufReader::new(file);

    let mut count = 0;
    for line in reader.lines() {
        // 行ごとに io::Result<String> が返る (UTF-8 でない行はここでエラーになる)
        if line?.contains(keyword) {
            count += 1;
        }
    }
    Ok(count)
}
```

行ごとの `String` 確保が気になる大量データの処理では、1つの `String` を使い回す `read_line` のほうが効率的である。ただし、使い回す場合は毎回 `clear()` が必要 (呼ばないと前の行に追記される)。

```rust
let mut reader = BufReader::new(File::open(path)?);
let mut line = String::new();
while reader.read_line(&mut line)? > 0 {
    // line を処理する (末尾に改行が含まれる点に注意)
    line.clear();
}
```

#### 知っておくと役立つ点

- **標準入力はすでにバッファ付き**: `io::stdin()` は内部でバッファリングされており、`stdin().lock()` は `BufRead` を実装している。そのため、標準入力に `BufReader` をかぶせる必要はない。
- **書き込み側も同じ発想**: `File` への書き込みも、小さな `write!` を繰り返すとシステムコールが増える。大量に書く場合は `BufWriter` で包み、最後に `flush()` するか、スコープを抜けて `drop` させる。`stdout` は行バッファのため、1行ごとに出力が走る点も同様に意識しておくと安心。
- **`BufReader` は大きな読み込みをバイパスする**: バッファより大きなサイズを一度に要求した場合、内部バッファを経由せず直接読み込まれる。そのため、「`BufReader` を使うと必ず余分なコピーが入る」というわけではなく、小さな読み込みを多数行うケースで効果が出る仕組み。
- **`BufReader` の仕組み・メソッド・注意点の詳細**: <a href="#bufreader">BufReader</a> を参照。システムコールの回数の実測、`fill_buf` / `consume`、`into_inner` でバッファの未読データが失われる点などをまとめている。
- **エラー文脈の付与**: ファイル読み込みのエラーは `No such file or directory` だけでは、どのファイルか分からない。先ほどの **anyhow** の `.context(format!("{path} を読み込めませんでした"))` を併用すると、原因の特定が格段に楽になる。

### ログ・トレーシング

- **log + env_logger**: `RUST_LOG=debug` のように環境変数でレベルを切り替える、最もシンプルな構成。
- **tracing + tracing-subscriber**: 構造化ログや非同期処理の追跡が必要な場合に。

### ファイル探索・テキスト処理

- **walkdir**: ディレクトリの再帰走査。
- **ignore**: `.gitignore` を尊重した走査 (ripgrep と同じ実装)。
- **glob / globset**: ワイルドカードによるパスのマッチング。
- **regex**: 正規表現。線形時間で動作する安全な実装。

### 並列・非同期・シグナル

- **rayon**: `iter()` を `par_iter()` に変えるだけでデータ並列化できる。
- **tokio**: 非同期ランタイム。ネットワークを多用する CLI で利用する。
- **reqwest**: HTTP クライアント (`blocking` 機能なら非同期ランタイム不要)。
- **ctrlc**: `Ctrl+C` (SIGINT) を捕捉して、後始末をしてから終了できる。

### テスト

- **assert_cmd**: ビルドしたバイナリを実際に起動し、終了コードや出力を検証する。
- **predicates**: `assert_cmd` と組み合わせる出力の判定条件 (部分一致・正規表現など)。
- **assert_fs / tempfile**: テスト用の一時ファイル・ディレクトリを安全に用意する。

```rust
use assert_cmd::cargo::cargo_bin_cmd;

#[test]
fn prints_greeting() {
    cargo_bin_cmd!("mytool")
        .arg("しん")
        .assert()
        .success()
        .stdout(predicates::str::contains("こんにちは、しんさん"));
}
```

`cargo add --dev assert_cmd predicates` で追加する。assert_cmd 2.1 以降では、従来の `Command::cargo_bin("...")` は非推奨で、`cargo_bin_cmd!` マクロに置き換えられている。

### 補足: 依存を選ぶときの目安

- 1ファイルで済む小さなツールなら、まず `std` だけで書き、引数が複雑になった時点で **clap** を足す。
- バイナリ配布を意識するなら、依存の多さはビルド時間とバイナリサイズに直結するため、`clap` の `default-features = false` や軽量クレートの選択も検討する。
- Rust 2024 エディションでは `std::env::set_var` / `remove_var` が `unsafe` になる (マルチスレッド環境でのデータ競合を避けるため)。環境変数の変更は、他スレッドを起動する前の `main` 冒頭で行うか、そもそも子プロセスに渡す形 (`Command::env`) で済ませるのが安全。

---

## テスト <a id="test" data-name="テスト"></a>

### テストの書き方

`#[cfg(test)]` アトリビュートによってコンパイラに、テスト時のみモジュールを有効にするように指定する。

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test] // テスト時ここが実行される
    fn it_works() {
        assert_eq!(2 + 2, 4);
    }
}
```

### アサート関数

#### assert!

式が `true` なら何も起きず、`false` なら panic する。

```rust
assert!(x > 0);
```

#### assert_eq!

左辺と右辺が等しければ何も起きず、等しくなければ panic する。

```rust
assert_eq!(add(2, 3), 5);
```

#### assert_ne!

左辺と右辺が等しくなければ何も起きず、等しければ panic する。

```rust
assert_ne!(add(2, 2), 5);
```

#### should_panic

panic することが期待されるケース。`expected` を付けると、panic メッセージの一部も検証できる。

```rust
#[test]
#[should_panic]
fn test_panic() {
    panic!("error");
}

#[test]
#[should_panic(expected = "divide by zero")]
fn test_divide() {
    divide(1, 0);
}
```

#### ignore

時間のかかるテストなどを、通常の実行から外す。

```rust
#[test]
#[ignore]
fn slow_test() {}
```

#### Result を返すパターン

`Err` を返したらテスト失敗。

```rust
#[test]
fn test_result() -> Result<(), String> {
    let result = some_func()?;
    assert_eq!(result, 42);
    Ok(())
}
```

#### カスタムメッセージ

assert 系のマクロには、最後の引数でメッセージを付けられる。

```rust
assert_eq!(a, b, "計算結果がおかしい");
```

#### debug_assert!

デバッグビルドでは有効で、リリースビルドでは無視される。

```rust
debug_assert!(x > 0);
```

### テストの実行

| コマンド | 説明 |
| --- | --- |
| `cargo test` | すべてのテストを実行する |
| `cargo test 名前` | 名前に部分一致するテストだけ実行する |
| `cargo test -- --nocapture` | 成功したテストの `println!` 出力も表示する |
| `cargo test -- --test-threads=1` | テストを1つずつ順に実行する |
| `cargo test -- --ignored` | `#[ignore]` 付きのテストだけ実行する |

`--` より前は cargo への、後ろはテストプログラムへのオプション。

### テストの置き場所

| 種類 | 場所 | 特徴 |
| --- | --- | --- |
| ユニットテスト | 各ファイルの `#[cfg(test)] mod tests` | 同じ module の非公開の関数もテストできる |
| 結合テスト | `tests/` ディレクトリ (1ファイルが1つの独立したクレート) | 公開 API だけをテストする |
| ドキュメントテスト | `///` のコメント内のコードブロック | `cargo test` で実行され、使用例が古くなるのを防げる |

~~~rust
/// 2つの数を足す。
///
/// ```
/// assert_eq!(my_crate::add(2, 3), 5);
/// ```
pub fn add(a: i32, b: i32) -> i32 {
    a + b
}
~~~

---

## 用語 <a id="term" data-name="用語"></a>

| 用語 | 意味 |
| --- | --- |
| トレイト (Trait) | 型が持つべき振る舞いの定義。他言語の interface に近い |
| プレリュード (Prelude) | インポートせずに使える Rust の機能 |
| ジェネリクス (Generics) | 型を抽象化すること。パラメータは `<>` の中に書く |
| ライフタイム (Lifetime) | 参照が有効である期間 |
| ターボフィッシュ (Turbofish) | `::<>` の形で、関数やメソッドの型パラメータを明示する構文 |
| 定数ジェネリクス (Const generics) | `<const N: usize>` のように、コンパイル時に決まる定数値をパラメータにすること |
| トレイト境界 (Trait bound) | ジェネリック型に課す制約。`T: Display` のように書く |
| 関連型 (Associated type) | トレイトの中で定義する型。`Iterator<Item = i32>` のように `<>` の中で指定できる |
| パッケージ (Package) | Cargo で管理されるプロジェクト単位 |
| クレート (Crate) | Rust のコンパイル単位で、バイナリクレートとライブラリクレートの2種類がある |
| バイナリクレート | 実行可能ファイルとなる |
| ライブラリクレート | 再利用されるコード |
| モジュール (Module) | コードの整理・名前空間管理 |
| アトリビュート | `#[...]` という記述でコンパイラに情報を与える |
| 所有権 (Ownership) | 値の持ち主となる変数は常に1つだけで、持ち主がスコープを抜けると値が破棄されるというルール |
| ムーブ (Move) | 所有権を別の変数や関数に移すこと。ムーブ後の元の変数は使えない |
| 借用 (Borrow) | 所有権を移さず、参照 (`&T` / `&mut T`) を通して値を使うこと |
| バリアント (Variant) | enum の各選択肢 (列挙子) |
| 内部可変性 (Interior mutability) | 不変な参照からでも中身を変更できる仕組み。`Cell`、`RefCell`、`Mutex` など |
| 並行 (Concurrency) / 並列 (Parallelism) | 並行は複数の処理を交互に進めること、並列は複数のコアで実際に同時に実行すること |
| スレッドセーフ | 複数のスレッドから同時に使っても安全な性質。Rust では `Send` / `Sync` で表す |
| データ競合 (Data race) | 複数のスレッドが、同期なしに、同じデータを同時に書き換える (または読み書きが重なる) こと。Rust はコンパイル時に防ぐ |
| デッドロック (Deadlock) | 複数のスレッドが、互いの持つロックを待って、進めなくなる状態。Rust でも防げない |
| ポイズニング (Poisoning) | ロックを持ったスレッドがパニックしたとき、その `Mutex` などを、データが壊れている可能性がある状態にすること |
| 糖衣構文 (Syntactic sugar) | 読みやすさのために用意された短い書き方。`if let` や `?` など |
| エディション (Edition) | 後方互換性を壊す変更を取り込むための、言語の区切り (2015 / 2018 / 2021 / 2024) |
| ワークスペース (Workspace) | 複数のパッケージを1つのプロジェクトとして管理する仕組み |
| 仮想ワークスペース (Virtual workspace) | `[package]` を持たず、`[workspace]` だけを書いたルートの Cargo.toml。メンバーを束ねるだけの役割 |
| マニフェスト (Manifest) | package の設定ファイル Cargo.toml |
| フィーチャ (Feature) | `[features]` で定義する、コンパイル時に切り替えられる任意の機能 |

---

## 外部クレート <a id="external-crates" data-name="外部クレート"></a>

### 標準のリポジトリ

#### cargo add コマンド

2022年(Rust 1.62) から標準搭載された cargo の機能で、最新バージョンの検索、Cargo.toml への追記、依存関係の解決まで行ってくれる。<br>
基本的に add コマンドを使い、細かい調整が必要な時は Cargo.toml を編集するのが一般的。

```bash
cargo add serde --features derive  # フィーチャを有効にして追加
cargo add assert_cmd --dev         # [dev-dependencies] に追加
```

#### Cargo.toml に直接書く

微調整向きで、GitHub のこのブランチの、このディレクトリにあるクレートなど、複雑な指定をする場合は直接編集した方が早い。

### Git リポジトリ

GitHub や GitLab リポジトリ上のソースを直接参照できる。特定のブランチやコミットハッシュを指定することもできる。

<pre><code class="example">[dependencies]
# リポジトリURLを指定
regex = { git = "https://github.com/rust-lang/regex" }

# 特定のブランチやタグを指定する場合
rand = { git = "https://github.com/rust-lang-nursery/rand", branch = "master" }</code></pre>

### バージョン指定とフィーチャ

| 書き方 | 意味 |
| --- | --- |
| `"1.2.3"` (= `"^1.2.3"`) | 1.2.3 以上、2.0.0 未満 (互換性のある更新を許可。既定)。`0.x` の場合は `"0.2.3"` なら 0.3.0 未満 |
| `"~1.2.3"` | 1.2.3 以上、1.3.0 未満 |
| `"=1.2.3"` | 1.2.3 に固定する |

```toml
[dependencies]
serde = { version = "1", features = ["derive"] } # フィーチャ (任意の機能) を有効にする

[dev-dependencies]   # テストなど、開発中だけ使う依存
assert_cmd = "2"
```

実際に使われたバージョンは Cargo.lock に記録される。アプリケーションでは、再現性のあるビルドのために Cargo.lock もコミットする。

### ローカルのパス

同じ PC 内の別のディレクトリにあるクレートを参照する。巨大なプロジェクトを複数のパッケージに分割して開発する場合などにも用いられる。

<pre><code class="example">[dependencies]
my_library = { path = "../my_library" }</code></pre>

### クレートの登録

crates.io にパブリッシュして、自分のコードをクレートとして登録して誰でも cargo add できるようにする。

1. `cargo login` でトークンを設定する。
2. Cargo.toml に `description` や `license` などの必須項目を記入する。
3. `cargo publish --dry-run` で事前確認してから、`cargo publish` を実行する。公開したバージョンは削除できず、`cargo yank` で新規の利用を止められるだけ。

### ワークスペース

複数の関連するクレートをひとつのプロジェクト(ディレクトリ)内で管理する方法。

- ルートの Cargo.toml の `[workspace]` セクションで `members` を指定し、メンバーのクレート同士は path でつなぐ。
- コンパイル結果 (target ディレクトリ) を共有できるため、ビルド時間の短縮につながる。
- 共通の依存のバージョンは、ルートの `[workspace.dependencies]` でまとめて管理できる。

```toml
# ルートの Cargo.toml
[workspace]
members = ["app", "my_core"]
resolver = "2"

[workspace.dependencies]
serde = "1"

# app/Cargo.toml (メンバー側)
[dependencies]
serde = { workspace = true }
my_core = { path = "../my_core" }
```

メタデータやリントの共有、フィーチャの統合、公開の注意点などは、「パッケージ」の章の「ワークスペース」にまとめている。

---

## 開発 <a id="development" data-name="開発"></a>

### 複数のバイナリクレートを切り替える

同じプロジェクト内で複数のバイナリクレート (実行ファイル) を作るには、通常 `src/bin/` ディレクトリに複数の `.rs` ファイルを作成する。

```text
my_project/
├── Cargo.toml
├── src/
│   ├── main.rs      (パッケージ名のバイナリ: cargo run --bin my_project)
│   └── bin/
│       ├── tool_a.rs (別のバイナリ: cargo run --bin tool_a)
│       └── tool_b.rs (別のバイナリ: cargo run --bin tool_b)
```

実行・ビルド時に、`--bin` でファイル名 (拡張子なし) を指定して切り替える。

```bash
cargo run --bin tool_a
```

バイナリが複数あると、`cargo run` だけではどれを実行するか決まらずエラーになる。`default-run` を指定すると、引数なしの `cargo run` の対象を決められる。

```toml
[package]
name = "my_project"
default-run = "tool_a"
```

### 警告を消す

使っていない変数や、呼び出されていない関数に対する警告を消すには主に2つの方法がある。

#### アンダースコアを付ける

名前の先頭に `_` を付けることであえて使っていないことを明示する。

#### アトリビュート `#![allow(unused)]` を使う

ファイルの先頭に以下を記述する。

| 警告メッセージ | 意味 | 対策アトリビュート |
| --- | --- | --- |
| unused_variables | 定義した変数が一度も使われていない | `#![allow(unused_variables)]` |
| dead_code | 関数や構造体がどこからも呼び出されていない | `#![allow(dead_code)]` |
| unused_imports | use したけれど使っていない | `#![allow(unused_imports)]` |
| 全部まとめて | 上記すべて | `#![allow(unused)]` |

`#![allow(...)]` はファイル (クレート) 全体に効く。特定の関数や構造体だけなら、その直前に `#[allow(...)]` を書く。

```rust
#[allow(dead_code)] // この関数だけ警告を消す
fn helper() {}
```

`#[expect(dead_code)]` にすると、警告が出なくなったとき (不要になったとき) に知らせてくれる (Rust 1.81 以降)。警告を消す前に、`cargo clippy` の指摘で直せないかも確認するとよい。

---

## WSL2 で Windows 開発 <a id="WSL2-for-windows" data-name="WSL2でWindows開発"></a>

### 初期セットアップ (初回のみ)

Rust のターゲットとリンカをインストールする。

```bash
# RustにWindows用ターゲットを追加
rustup target add x86_64-pc-windows-gnu

# C/C++リンカ (MinGW) をWSL2にインストール
sudo apt update
sudo apt install -y mingw-w64
```

ターゲットを指定してビルドする。

```bash
cargo build --target x86_64-pc-windows-gnu --release
```

または、設定ファイルでデフォルトのターゲットを固定すれば、通常の `cargo build` / `cargo run` のままビルドできる。

```bash
mkdir -p .cargo
touch .cargo/config.toml
```

<span class="code-like">.cargo/config.toml</span> に以下を設定。

```toml
[build]
# cargo build や cargo run のデフォルトターゲットをWindows(MinGW)に固定
target = "x86_64-pc-windows-gnu"

[target.x86_64-pc-windows-gnu]
# リンカに x86_64-w64-mingw32-gcc を指定
linker = "x86_64-w64-mingw32-gcc"
```

<pre><code class="tips">プロジェクトごとではなく、WSL2 上のすべての Rust プロジェクトで有効化したい場合は
<span class="code-like">~/.cargo/config.toml</span> で上記の内容を記述する。</code></pre>

ビルドして実行すると、Windows 側で実行される。<br>
成果物は `target/x86_64-pc-windows-gnu/release/アプリ名.exe` に出力される (ターゲットを指定すると、`target/release/` ではなく、ターゲット名のディレクトリの下になる)。
