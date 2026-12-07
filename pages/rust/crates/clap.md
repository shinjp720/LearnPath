---
title: clap
layout: default
---

# clap <a id="top" data-name="TOP"></a>

clapはCLIを作るための定番ライブラリ。コマンドライン引数の解析、`--help` / `--version` の自動生成、エラーメッセージの表示までをまとめて面倒見てくれる。

ここでは基本的に **derive** マクロを使った書き方で統一する。

**builder** パターンという実装方法もある(後述)。

### clapがやってくれること

- 引数の解析と型変換(文字列 → `u16` や `PathBuf` など)
- 必須・任意・デフォルト値・選択肢などのチェック
- `-h` / `--help` と `-V` / `--version` の自動生成
- 間違った使い方をしたときのエラーメッセージ表示(終了コード `2`)
- シェル補完スクリプトの生成(`clap_complete` を併用)

---

## 導入 <a id="introduction" data-name="導入"></a>

```toml
[dependencies]
clap = { version = "4", features = ["derive"] }
```

または

```bash
cargo add clap@4.5 --features derive
```

環境変数を取り込む場合

```bash
cargo add clap@4.5 --features derive,env
```

<pre><code class="tips">features の derive を付け忘れると #[derive(Parser)] が使えない。env を付け忘れると #[arg(env = "...")] がコンパイルエラーになる</code></pre>

---

## 基本 <a id="basic" data-name="基本"></a>

deriveは、構造体・enumに `#[derive(Parser)]` や `#[derive(Subcommand)]` を付けるだけで CLIの 定義ができる方式。

- コマンド全体 → `struct`
- サブコマンド → `enum`
- 引数・オプション → 構造体のフィールド

型がそのままCLIの形になるので、書く量が少なく、間違いにも気づきやすい。

普通のCLIを作るならほぼこれで十分。動的にコマンドを組み立てたい・プラグイン的に増減させたいなど特殊な事情がある場合だけ、後述の builder 方式を検討する。

### 全体像

最小構成は「構造体を定義して `parse()` するだけ」。

```rust
use clap::Parser;

#[derive(Parser, Debug)]
struct Cli {
    /// 挨拶する相手の名前
    #[arg(short, long)]
    name: String,
}

fn main() {
    let cli = Cli::parse();
    println!("Hello, {}!", cli.name);
}
```

```bash
$ myapp --name Alice
Hello, Alice!

$ myapp
error: the following required arguments were not provided:
  --name <NAME>
```

`parse()` は、解析に失敗したりヘルプ・バージョンを表示したりした場合に、**メッセージを出力してそのままプロセスを終了する**。

### 設計の考え方

まずは「引数(オプション)で足りるか」を考え、処理そのものを切り替えたくなったらサブコマンドを使う。

```bash
# 引数だけで足りる
myapp --input input.txt --output output.txt

# 処理を切り替えたい → サブコマンド
myapp add
myapp remove
myapp list

# サブコマンドごとに必要な引数が違う → サブコマンド + 専用の引数
myapp add --name Alice
myapp remove --id 10
```

「引数かサブコマンドか」の二択ではなく、**親の構造体の中にサブコマンドを持たせる**ことができる。

| やりたいこと | 使うもの |
| --- | --- |
| `--input` `--output` `-v` などを受け取る | 引数(`#[arg]`) |
| `add` `remove` `list` のように処理を切り替える | サブコマンド(`enum`) |
| サブコマンドごとに別のオプションを受け取る | サブコマンド + 専用の引数 |
| CLI全体で共通のオプションを受け取る | 親の構造体のフィールド |

### 登場する型・マクロの役割

| 型 / マクロ | 役割 |
| --- | --- |
| `Parser` | CLI全体の引数を解析する。ルートの構造体に付ける |
| `Subcommand` | コマンドの種類を定義する。`enum` に付ける |
| `Args` | 引数・オプションをひとまとめにする。構造体に付ける |
| `ValueEnum` | 選択肢を `enum` で表す |
| `CommandFactory` | 定義から `Command`(builder側の型)を取り出す。ヘルプの手動表示やテストで使う |

### フィールドの型と挙動

フィールドの**型**によって、引数の扱いが自動で決まる。

| 型 | 挙動 | 例 |
| --- | --- | --- |
| `String` / `u16` など | 必須(渡さないとエラー) | `--name Alice` |
| `Option<T>` | 任意(渡さなければ `None`) | `--output out.txt` |
| `bool` | フラグ(渡さなければ `false`) | `--force` |
| `Vec<T>` | 複数回の指定をまとめて受け取る | `--include a --include b` |
| 整数 + `ArgAction::Count` | 指定された回数を数える | `-vvv` |
| `default_value` 付き | 省略可能(デフォルト値が入る) | `--port` を省略すると `8080` |

### `#[command(...)]` と `#[arg(...)]` の違い

- `#[command(...)]` → CLI全体・サブコマンドの設定(名前、バージョン、説明など)
- `#[arg(...)]` → 個々の引数・オプションの設定

---

## 実装 <a id="implement" data-name="実装"></a>

### 基本構成

```rust
use clap::Parser;

/// アプリケーションの説明 `///` ドキュメントコメントがヘルプの文章になる
#[derive(Parser, Debug)]
#[command(name = "my-app", version, about, long_about = None)]
struct Args {
    // フィールドをここに定義
}

fn main() {
    let args = Args::parse();
    println!("{:?}", args);
}
```

### 説明文

`#[arg(help = "...")]` で指定するか、フィールドの直前に `///` コメントを書く。

```rust
#[arg(help = "説明")]
name: String,
```

```rust
/// 説明
#[arg(long)]
name: String,
```

どちらでも同じ結果になる。普段は `///` コメントで書くほうが、コードのドキュメントとヘルプを兼ねられて楽。

### 引数の取得

```rust
let args = Args::parse();
```

### Command(ルート)

CLI全体の入り口。`#[command(...)]` でアプリ名やバージョン、説明を指定する。

```rust
use clap::Parser;

#[derive(Parser, Debug)]
#[command(name = "my-app", version, about, long_about = None)]
struct Args {
    // フィールドをここに定義
}
```

<pre><code class="tips">version や about を引数なしで指定すると、Cargo.toml の version や description が自動適用される</code></pre>

主な `#[command(...)]` の指定

| 指定 | 意味 |
| --- | --- |
| `name = "..."` | コマンド名(省略するとパッケージ名) |
| `version` / `version = "..."` | バージョン表示。引数なしなら `Cargo.toml` から取得 |
| `about` / `about = "..."` | 短い説明。引数なしならドキュメントコメントの1行目 |
| `long_about = None` | `--help` で長い説明を出さない(`-h` と同じ表示にする) |
| `author` | 作者名の表示(`Cargo.toml` の authors から取得) |
| `after_help = "..."` | ヘルプの末尾に文章を追加する(使用例の記載などに便利) |
| `arg_required_else_help = true` | 引数なしで実行されたらヘルプを表示する |

---

## サブコマンド <a id="subcommand" data-name="サブコマンド"></a>

`#[command(subcommand)]` を付けたフィールドに、 `enum` で定義したサブコマンド一覧を紐付ける。


```rust
#[derive(Parser)]
struct Args {
    #[command(subcommand)]
    command: Commands,
}

#[derive(clap::Subcommand)]
enum Commands {
    Add,
    Remove,
}
```

`enum` なので `match` で分岐でき、コマンドごとに処理を整理しやすい。

```rust
match args.command {
    Commands::Add => println!("追加処理"),
    Commands::Remove => println!("削除処理"),
}
```

### サブコマンド名のルール

バリアント名は自動で **kebab-case**(ハイフン区切りの小文字)に変換される。

```rust
#[derive(clap::Subcommand)]
enum Commands {
    /// ユーザーを追加する(ドキュメントコメントがヘルプになる)
    AddUser,      // myapp add-user

    #[command(name = "rm", alias = "remove")]
    DeleteUser,   // myapp rm / myapp remove
}
```

- 名前を変えたい → `#[command(name = "...")]`
- 別名を付けたい → `#[command(alias = "...")]`(ヘルプには表示されない)、`visible_alias` ならヘルプにも表示される

### サブコマンドを必須にする

`command` フィールドが `Option` ではなく `Commands` 型そのものなら、**サブコマンドは自動で必須**になる。省略するとエラーになる。

```rust
#[derive(Parser)]
struct Args {
    #[command(subcommand)]
    command: Commands,
}
```

`Option<Commands>` にした場合は任意になるが、`subcommand_required = true` を付ければ「型は `Option` だが必須」にできる。

```rust
#[derive(Parser)]
#[command(subcommand_required = true)]
struct Args {
    #[command(subcommand)]
    command: Option<Commands>,
}
```

引数なしで実行されたときに、エラーではなく**ヘルプを表示したい**場合は `arg_required_else_help = true` を使う。

```rust
#[derive(Parser)]
#[command(arg_required_else_help = true)]
struct Args {
    #[command(subcommand)]
    command: Option<Commands>,
}
```

### サブコマンドごとの引数

`enum` の各バリアントに直接フィールドを持たせる。

```rust
#[derive(clap::Subcommand)]
enum Commands {
    Add {
        #[arg(long)]
        name: String,
    },
}
```

`match` では、フィールドをそのまま取り出せる。

```rust
match args.command {
    Commands::Add { name } => println!("追加: {name}"),
}
```

### サブコマンドの引数を構造体に切り出す

引数が増えてきたら、バリアントに構造体を1つ持たせて、引数はそちらにまとめる。`#[derive(clap::Args)]` を付けた構造体は、そのままサブコマンドの引数になる。

```rust
use clap::{Args, Parser, Subcommand};

#[derive(Parser, Debug)]
struct Cli {
    #[command(subcommand)]
    command: Commands,
}

#[derive(Subcommand, Debug)]
enum Commands {
    Add(AddArgs),
    Remove(RemoveArgs),
    List(ListArgs),
}

#[derive(Args, Debug)]
struct AddArgs {
    #[arg(long)]
    name: String,
}

#[derive(Args, Debug)]
struct RemoveArgs {
    #[arg(long)]
    id: u32,
}

#[derive(Args, Debug)]
struct ListArgs {
    #[arg(long)]
    all: bool,
}

fn main() {
    let cli = Cli::parse();

    match cli.command {
        Commands::Add(args) => println!("追加: {}", args.name),
        Commands::Remove(args) => println!("削除: {}", args.id),
        Commands::List(args) => println!("すべて表示: {}", args.all),
    }
}
```

呼び出し方は `myapp add --name Alice` / `myapp remove --id 10` / `myapp list --all` のようになる。

<pre><code class="tips">use clap::Args をするとルートの構造体名 Args と衝突するので、この書き方のときはルートを Cli などにしておくと楽。Args は clap の必須の型名ではなく、あくまで構造体に付ける名前(マクロは #[derive(Args)])</code></pre>

### どちらの書き方を選ぶか

| 書き方 | 向いているケース |
| --- | --- |
| バリアントに直接フィールド (`Add { name: String }`) | 引数が1〜2個で少ないとき |
| 構造体に切り出す (`Add(AddArgs)`) | 引数が多い・処理を別関数に渡したいとき |

構造体に切り出しておくと、`fn run_add(args: AddArgs)` のように**サブコマンドごとに関数を分けやすい**。

### サブコマンドを入れ子にする

`app config get` のように、あるサブコマンドの下にさらにサブコマンドを持たせたい場合は、バリアント側にも `#[command(subcommand)]` フィールドを持たせて別の `enum` にネストする。

```rust
#[derive(clap::Subcommand)]
enum Commands {
    Config {
        #[command(subcommand)]
        action: ConfigAction,
    },
}

#[derive(clap::Subcommand)]
enum ConfigAction {
    Get {
        key: String,
    },
    Set {
        key: String,
        value: String,
    },
}
```

呼び出し方は `app config get <key>` / `app config set <key> <value>` のようになり、階層が深くなるほど `enum` を分けて積み重ねていけばいい。

```rust
match args.command {
    Commands::Config { action } => match action {
        ConfigAction::Get { key } => println!("get: {key}"),
        ConfigAction::Set { key, value } => println!("set: {key} = {value}"),
    },
}
```

### サブコマンド or 引数(同じ階層で両方を許す)

「サブコマンドを省略したら通常の引数として動く」「特定のサブコマンドが来たときだけ別の挙動にする」といったパターンは、サブコマンドを `Option` にして分岐する。

```rust
#[derive(Parser)]
struct Args {
    #[command(subcommand)]
    command: Option<Commands>,

    // サブコマンドが無いときに使う引数
    #[arg(long)]
    name: Option<String>,
}

#[derive(clap::Subcommand)]
enum Commands {
    Add {
        #[arg(long)]
        name: String,
    },
}
```

```rust
match args.command {
    Some(Commands::Add { name }) => { /* サブコマンドあり */ }
    None => { /* サブコマンド無し、args.name を見る */ }
}
```

<pre><code class="tips">サブコマンドを指定したときに親の引数を同時に使わせたくない場合は、#[command(args_conflicts_with_subcommands = true)] を付けると、サブコマンドと親の引数の併用をエラーにできる</code></pre>

### 共通オプションを持たせる

サブコマンド同士を共通の親でまとめつつ、共通オプションを親側に持たせたい場合は `#[command(flatten)]` で構造体を埋め込む方法もある。

```rust
#[derive(clap::Args)]
struct CommonOpts {
    #[arg(long)]
    verbose: bool,
}

#[derive(clap::Subcommand)]
enum Commands {
    Add {
        #[command(flatten)]
        common: CommonOpts,

        #[arg(long)]
        name: String,
    },
}
```

`flatten` は、構造体のフィールドを**その場に展開する**指定。`CommonOpts` を複数のサブコマンドで使い回せる。

CLI全体で共通のオプションは、親の構造体にフィールドとして置く方法もある。

```rust
#[derive(Parser)]
struct Cli {
    #[arg(long)]
    verbose: bool,

    #[command(subcommand)]
    command: Commands,
}
```

```bash
myapp --verbose add --name Alice
```

<pre><code class="tips">親に置いたオプションは、デフォルトではサブコマンドより前に書く必要がある。サブコマンドの後ろ (myapp add --verbose) でも受け付けたい場合は #[arg(long, global = true)] を付ける</code></pre>

---

## 引数 <a id="argument" data-name="引数"></a>

### 位置引数

オプションフラグ指定 (- や --)なしで受け取る引数。

```rust
// 必須の位置引数
file_path: String,

// 任意の位置引数
output_path: Option<String>,
```

`myapp input.txt output.txt` のように、フィールドの定義順で受け取る。

`#[arg(...)]` を付けずに書いたフィールドは位置引数になる。逆に `#[arg(short)]` や `#[arg(long)]` を付けると、オプションになる。

### オプション

`-n` や `--name` のような名前付き引数。

構造体に `#[arg(short, long)]` を付けてフィールドとして書くだけで、名前がそのままオプション名になる。

```rust
#[derive(Parser)]
struct Args {
    #[arg(short, long)]
    name: String,
}
```

`-n`(short)、`--name`(long)の両方で渡せるようになる。フィールド名にアンダースコアが含まれる場合は、ハイフンに変換される (`log_level` → `--log-level`)。

`short` は**フィールド名の頭文字**が使われる。頭文字が他の引数と被るとエラーになるので、その場合は文字を指定する。

```rust
#[arg(short = 'N', long)]
name: String,

#[arg(long = "user-name")]
name: String,
```

任意のオプションは `Option` にする。

```rust
#[arg(short, long)]
output: Option<String>,
```

### 型による自動変換

`String` 以外の型を書くと、clapが文字列をその型に変換し、変換できなければエラーにしてくれる。`FromStr` を実装している型ならそのまま使える。

```rust
use std::path::PathBuf;

#[arg(short, long)]
port: u16,          // "abc" や "99999" はエラー

#[arg(short, long)]
input: PathBuf,     // ファイルパス
```

```bash
$ myapp --port abc
error: invalid value 'abc' for '--port <PORT>': invalid digit found in string
```

### フラグ(bool)

`bool` 型のフィールドは自動でフラグ扱いになり、渡さなければ `false`となる。

```rust
#[arg(long)]
force: bool,
```

`bool` には `action = ArgAction::SetTrue` が自動で設定されるため、通常は明示する必要はない。

### 回数を数える

`-v` `-vv` `-vvv` のように、指定された回数で挙動を変えたいときは `ArgAction::Count` を使う。型は `u8` など整数にする。

```rust
#[arg(short, long, action = clap::ArgAction::Count)]
verbose: u8,
```

```bash
myapp -vv   # verbose は 2
```

ログレベルの切り替えなどでよく使う。

```rust
match args.verbose {
    0 => println!("通常"),
    1 => println!("詳細"),
    _ => println!("デバッグ"),
}
```

### デフォルト値

```rust
#[arg(default_value = "foo")]
name: String,
```

```rust
#[arg(short, long, default_value = "8080", help = "ポート番号")]
port: u16,
```

`default_value` を指定したフィールドは省略可能になるので、`required = true` と併用することは基本的にない。

数値などの場合は、文字列ではなく**値そのもの**を書ける `default_value_t` が使える。型チェックが効くので、こちらのほうが安全。

```rust
#[arg(short, long, default_value_t = 8080)]
port: u16,
```

| 指定 | 書き方 | 備考 |
| --- | --- | --- |
| `default_value` | 文字列で書く (`"8080"`) | 型変換はclapが行う |
| `default_value_t` | 値で書く (`8080`) | `Display` の実装が必要。ヘルプにも表示される |

### 複数の値を受け取る

`Vec` にすると、複数回の指定をまとめて受け取れる。

```rust
#[arg(short, long)]
include: Vec<String>,
```

```bash
myapp --include src --include tests
```

一度の指定で決まった個数の値を受け取りたい場合は `num_args` を使う。

```rust
#[arg(long, num_args = 2)]
coordinates: Vec<i32>,
```

```bash
myapp --coordinates 10 20
```

カンマ区切りで受け取りたい場合は `value_delimiter` を使う。

```rust
#[arg(long, value_delimiter = ',')]
tags: Vec<String>,
```

```bash
myapp --tags a,b,c    # ["a", "b", "c"]
```

位置引数でも `Vec` を使える。ファイルを何個でも受け取るコマンド(`cat a.txt b.txt` のようなもの)に便利。

```rust
files: Vec<PathBuf>,
```

### 値を制限する

```rust
#[arg(value_parser = ["a", "b"])]
mode: String,
```

またはValueEnum を利用すると安全。

```rust
use clap::{Parser, ValueEnum};

#[derive(ValueEnum, Clone, Debug)]
enum Mode {
    Fast,
    Safe,
}

#[derive(Parser)]
struct Args {
    #[arg(value_enum, default_value_t = Mode::Safe)]
    mode: Mode,
}
```

許可されていない値を渡すと、clapが自動でエラーにしてくれる。

```bash
$ myapp --mode slow
error: invalid value 'slow' for '--mode <MODE>'
  [possible values: fast, safe]
```

`ValueEnum` のバリアント名も kebab-case に変換される(`Fast` → `fast`、`VerySafe` → `very-safe`)。また、`Clone` の実装が必要。

### 数値の範囲を制限する

`value_parser!` を使うと、範囲チェックができる。

```rust
use clap::value_parser;

#[arg(long, default_value_t = 8080, value_parser = value_parser!(u16).range(1024..))]
port: u16,
```

範囲外の値はエラーになる。

### 独自のパーサーを使う

`value_parser` に関数を渡すと、好きな形式で解析できる。`Result<T, E>`(`E` は `Into<Box<dyn Error + Send + Sync>>` を満たす型。`String` でよい)を返す関数にする。

```rust
fn parse_key_val(s: &str) -> Result<(String, String), String> {
    let (key, value) = s
        .split_once('=')
        .ok_or_else(|| format!("`{s}` は KEY=VALUE の形式で指定してください"))?;
    Ok((key.to_string(), value.to_string()))
}

#[derive(Parser)]
struct Args {
    #[arg(short = 'D', value_parser = parse_key_val)]
    define: Vec<(String, String)>,
}
```

```bash
myapp -D name=Alice -D age=20
```

### 他のオプションを必須にする

```rust
/// keyword が指定されている場合のみ使用可能なオプション
#[arg(short, long, requires = "keyword")]
verbose: bool,
```

引数の指定には、**フィールド名**(`keyword`)を使う。

### 他のオプションが無いときだけ必須にする

`required_unless_present` は、「**指定した引数が渡されていない場合に限り、この引数を必須にする**」という指定。`requires` が「自分を指定したら相手も必須」なのに対し、こちらは「相手が無いなら自分が必須」という逆向きの関係。

```rust
use std::path::PathBuf;

/// 入力ファイル
#[arg(long)]
file: Option<PathBuf>,

/// 入力URL(--file が無いときは必須)
#[arg(long, required_unless_present = "file")]
url: Option<String>,
```

```bash
myapp --file a.txt          # OK(--url は不要)
myapp --url https://x.com   # OK
myapp                       # エラー(どちらも無い)
myapp --file a.txt --url https://x.com   # OK(両方指定してもエラーにはならない)
```

「どちらか一方は必ず指定してほしい」ときに使う。

<pre><code class="tips">フィールドは Option にしておく。String のままだと clap は常に必須として扱うため、「無いときだけ必須」という意図とずれる。両方同時に指定されるのも防ぎたい場合は conflicts_with や group と組み合わせる</code></pre>

複数の引数を条件にしたい場合は、配列で渡す次の2つがある。

| 指定 | 意味 |
| --- | --- |
| `required_unless_present_any = ["a", "b"]` | `a` か `b` の**どれか1つでも**指定されていれば、必須ではなくなる |
| `required_unless_present_all = ["a", "b"]` | `a` と `b` の**両方**が指定されたときだけ、必須ではなくなる |

```rust
/// --file か --stdin のどちらも無いときは必須
#[arg(long, required_unless_present_any = ["file", "stdin"])]
url: Option<String>,
```

### 同時指定を禁止する

`conflicts_with` で、別の引数との同時指定をエラーにできる。

```rust
#[arg(long, conflicts_with = "yaml")]
json: bool,

#[arg(long)]
yaml: bool,
```

```bash
myapp --json --yaml   # エラー
```

### グループにまとめる

「`--json` か `--yaml` のどちらか1つだけ」「少なくとも1つは必須」のように、複数の引数をまとめて制御したいときは `group` を使う。

```rust
#[derive(Parser)]
struct Args {
    /// JSON形式で出力
    #[arg(long, group = "format")]
    json: bool,

    /// YAML形式で出力
    #[arg(long, group = "format")]
    yaml: bool,
}
```

同じグループの引数は、**同時に指定できない**(排他的)。「どれか1つは必須にしたい」場合は、`#[command(group(ArgGroup::new("format").required(true)))]` のように構造体側で `ArgGroup` を指定する。

### 環境変数連携

```rust
// 環境変数からの取得 (features = ["env"] が必要)
#[arg(long, env = "DATABASE_URL")]
db_url: String,
```

優先順位は **コマンドライン引数 > 環境変数 > デフォルト値**。コマンドラインで指定すれば環境変数を上書きできる。

### ヘルプの見た目を整える

```rust
#[arg(short, long, value_name = "FILE", help = "入力ファイル")]
input: PathBuf,

#[arg(long, hide = true)]
internal_flag: bool,   // --help には表示されない
```

- `value_name` → `--input <FILE>` のように、ヘルプに表示される値の名前
- `hide = true` → ヘルプ一覧から隠す(内部用・非推奨のオプションなど)

### `#[arg(...)]` 属性まとめ

数が多いので、まずは優先度の高いものから覚える。

| 指定 | 意味 | 優先度 |
| --- | --- | --- |
| `long` | 長いオプションを作る (`--input`) | ★★★ |
| `short` | 短いオプションを作る (`-i`) | ★★★ |
| `default_value = "..."` | デフォルト値 | ★★★ |
| `default_value_t = ...` | デフォルト値(値そのもので指定) | ★★★ |
| `help = "..."` | ヘルプの説明文 | ★★★ |
| `value_parser = ...` | 入力値の解析・制限 | ★★ |
| `value_enum` | `ValueEnum` の `enum` を使う | ★★ |
| `required = true` | 必須にする | ★★ |
| `env = "..."` | 環境変数から受け取る | ★★ |
| `action = ...` | フラグ・回数・複数回指定の制御 | ★★ |
| `conflicts_with = "..."` | 同時指定の禁止 | ★★ |
| `requires = "..."` | 別の引数の指定を要求 | ★★ |
| `required_unless_present = "..."` | 指定した引数が無いときだけ必須にする | ★ |
| `num_args = N` | 一度に受け取る値の個数 | ★ |
| `value_delimiter = ','` | 区切り文字で複数の値に分割する | ★ |
| `value_name = "..."` | ヘルプに表示する値の名前 | ★ |
| `hide = true` | ヘルプ一覧から隠す | ★ |
| `global = true` | サブコマンドにもオプションを適用する | ★ |
| `index = N` | 位置引数の位置を指定する | ★ |
| `trailing_var_arg = true` | 残りの引数をまとめて受け取る | ★ |
| `group = "..."` | 引数をグループ化する | ★ |

公式ドキュメント

- [Derive Tutorial](https://docs.rs/clap/latest/clap/_derive/_tutorial/index.html)
- [Derive Reference](https://docs.rs/clap/latest/clap/_derive/index.html)
- [Arg](https://docs.rs/clap/latest/clap/struct.Arg.html)

---

## ヘルプとエラー <a id="help-error" data-name="ヘルプとエラー"></a>

### ヘルプの表示例

次のような定義から、

```rust
use clap::Parser;

/// ファイルを処理するツール
#[derive(Parser)]
#[command(name = "myapp", version, about)]
struct Cli {
    /// 入力ファイル
    input: String,

    /// ポート番号
    #[arg(short, long, default_value_t = 8080)]
    port: u16,
}
```

ヘルプが自動で作られる。

```bash
$ myapp --help
ファイルを処理するツール

Usage: myapp [OPTIONS] <INPUT>

Arguments:
  <INPUT>  入力ファイル

Options:
  -p, --port <PORT>  ポート番号 [default: 8080]
  -h, --help         Print help
  -V, --version      Print version
```

<pre><code class="tips">ヘルプは、/// の1行目が短い説明、2行目以降(空行を挟む)が長い説明になる。-h では短い説明、--help では長い説明が表示される。表示を揃えたいときは long_about = None を付ける</code></pre>

### エラーを自分で扱う

`parse()` はエラー時にそのまま終了するが、結果を自分で扱いたい場合は `try_parse()` を使う。

```rust
use clap::Parser;

fn main() {
    let cli = match Cli::try_parse() {
        Ok(cli) => cli,
        Err(e) => {
            // ヘルプ表示の場合は終了コード 0、エラーなら 2 で終了
            e.exit();
        }
    };

    println!("input: {}", cli.input);
}
```

`e.kind()` で、エラーの種類(`ErrorKind::MissingRequiredArgument` など)も判別できる。

### 終了コード

| 状況 | 終了コード |
| --- | --- |
| `--help` / `--version` の表示 | `0` |
| 引数の間違い(不足・不正な値など) | `2` |

---

## テスト <a id="test" data-name="テスト"></a>

### 定義が正しいかを検証する

`debug_assert()` を呼ぶと、引数の定義の矛盾(`short` の重複、存在しない引数への `requires` など)を検出できる。`cargo test` で確認しておくと安心。

```rust
#[test]
fn verify_cli() {
    use clap::CommandFactory;
    Cli::command().debug_assert();
}
```

### 引数の解析をテストする

`try_parse_from()` に引数を配列で渡すと、コマンドラインを使わずにテストできる。**最初の要素はコマンド名**になる点に注意。

```rust
#[test]
fn parse_add() {
    let cli = Cli::try_parse_from(["myapp", "add", "--name", "Alice"]).unwrap();

    match cli.command {
        Commands::Add(args) => assert_eq!(args.name, "Alice"),
        _ => panic!("add ではない"),
    }
}

#[test]
fn missing_name_is_error() {
    assert!(Cli::try_parse_from(["myapp", "add"]).is_err());
}
```

---

## サンプル <a id="sample" data-name="サンプル"></a>

```rust
use clap::{Parser, Subcommand};

#[derive(Parser)]
#[command(name = "app", version = "1.0", about = "説明")]
struct Args {
    #[command(subcommand)]
    command: Commands,
}

#[derive(Subcommand)]
enum Commands {
    Add {
        #[arg(long)]
        name: String,

        #[arg(long)]
        force: bool,
    },
}

fn main() {
    let args = Args::parse();

    match args.command {
        Commands::Add { name, force } => {
            println!("name: {name}, force: {force}");
        }
    }
}
```

```bash
$ app add --name Alice --force
name: Alice, force: true
```

### 実践的な構成例

ここまでの内容を組み合わせた、少し実践的な例。共通オプション・サブコマンド・構造体への切り出し・値の制限を使っている。

```rust
use clap::{Args, Parser, Subcommand, ValueEnum};
use std::path::PathBuf;

/// タスク管理ツール
#[derive(Parser, Debug)]
#[command(name = "todo", version, about, arg_required_else_help = true)]
struct Cli {
    /// 詳細ログを表示(-v, -vv)
    #[arg(short, long, action = clap::ArgAction::Count, global = true)]
    verbose: u8,

    /// データファイルのパス
    #[arg(long, env = "TODO_FILE", default_value = "todo.json", global = true)]
    file: PathBuf,

    #[command(subcommand)]
    command: Commands,
}

#[derive(Subcommand, Debug)]
enum Commands {
    /// タスクを追加する
    Add(AddArgs),
    /// タスクを削除する
    #[command(visible_alias = "rm")]
    Remove(RemoveArgs),
    /// タスクを一覧表示する
    List(ListArgs),
}

#[derive(Args, Debug)]
struct AddArgs {
    /// タスクの内容
    title: String,

    /// 優先度
    #[arg(short, long, value_enum, default_value_t = Priority::Normal)]
    priority: Priority,
}

#[derive(Args, Debug)]
struct RemoveArgs {
    /// 削除するタスクのID
    id: u32,
}

#[derive(Args, Debug)]
struct ListArgs {
    /// 完了済みも表示する
    #[arg(short, long)]
    all: bool,
}

#[derive(ValueEnum, Clone, Debug)]
enum Priority {
    Low,
    Normal,
    High,
}

fn main() {
    let cli = Cli::parse();

    if cli.verbose > 0 {
        eprintln!("file: {}", cli.file.display());
    }

    match cli.command {
        Commands::Add(args) => println!("追加: {} ({:?})", args.title, args.priority),
        Commands::Remove(args) => println!("削除: {}", args.id),
        Commands::List(args) => println!("一覧(すべて: {})", args.all),
    }
}
```

```bash
todo add "牛乳を買う" --priority high
todo rm 3 -v
todo --file work.json list --all
```

### help / version のメッセージを上書きする

```rust
use clap::{ArgAction, CommandFactory, Parser, Subcommand};

#[derive(Parser)]
#[command(
    name = "my_app",
    version = "1.0",
    about = "アプリの説明",
    disable_help_flag = true,
    // help は、デフォルトでサブコマンド(my_app help)としても使えるので無効化
    disable_help_subcommand = true,
    disable_version_flag = true
)]
struct Args {
    #[command(subcommand)]
    /// サブコマンド
    command: Option<Commands>,

    /// ヘルプを表示
    #[arg(short, long, action=ArgAction::SetTrue)]
    help: bool,

    /// バージョンを表示
    #[arg(short, long, action=ArgAction::SetTrue)]
    version: bool,
}

#[derive(Subcommand)]
enum Commands {
    /// サブコマンド
    Command,
}

fn main() {
    let args = Args::parse();

    match args {
        // ヘルプのオプション
        Args { help: true, .. } => {
            Args::command().print_help().unwrap();
            println!();
        }

        // バージョンのオプション
        Args { version: true, .. } => {
            let version_text = Args::command().render_version();
            println!("{version_text}");
        }

        // コマンドが渡された
        Args {
            command: Some(cmd), ..
        } => {
            match cmd {
                Commands::Command => {
                    // サブコマンドの処理
                }
            }
        }

        // 何も渡されなかった
        Args { command: None, .. } => {
            Args::command().print_help().unwrap();
            println!();
        }
    }
}
```

<pre><code class="tips">help や version の文言(Print help など)だけを日本語にしたいなら、このように自前のフラグを作るか、#[command(help_template = "...")] でテンプレートごと差し替える方法がある</code></pre>

---

## シェル補完 <a id="completion" data-name="シェル補完"></a>

`clap_complete` を使うと、bash / zsh / fish / PowerShell 向けの補完スクリプトを生成できる。

```bash
cargo add clap_complete
```

```rust
use clap::{CommandFactory, Parser, Subcommand};
use clap_complete::{generate, Shell};

#[derive(Parser)]
struct Cli {
    #[command(subcommand)]
    command: Commands,
}

#[derive(Subcommand)]
enum Commands {
    /// シェル補完スクリプトを出力する
    Completions {
        #[arg(value_enum)]
        shell: Shell,
    },
}

fn main() {
    let cli = Cli::parse();

    match cli.command {
        Commands::Completions { shell } => {
            generate(shell, &mut Cli::command(), "myapp", &mut std::io::stdout());
        }
    }
}
```

```bash
myapp completions bash > ~/.local/share/bash-completion/completions/myapp
```

---

## よくあるつまずき <a id="troubleshooting" data-name="よくあるつまずき"></a>

| 症状 | 原因と対処 |
| --- | --- |
| `parse` が見つからない | `use clap::Parser;` が無い。トレイトをインポートする必要がある |
| `#[derive(Parser)]` が使えない | `features = ["derive"]` を付け忘れている |
| `#[arg(env = ...)]` でエラー | `features` に `env` が無い |
| `Args` が重複定義のエラー | `use clap::Args` とルートの構造体名が衝突している。ルートを `Cli` などにする |
| `short` が重複して実行時に panic する | 頭文字が同じ引数が複数ある。`short = 'x'` で文字を明示する |
| `default_value` を付けたのに必須になる | `required = true` が付いていないか確認する |
| 親のオプションがサブコマンドの後ろで効かない | `global = true` を付ける |
| 値が `true` / `false` の2択で `--flag false` と書きたい | `bool` はフラグ扱い。`#[arg(long, action = ArgAction::Set)]` にすると値を受け取れる |

---

## 参考: builder方式 <a id="builder" data-name="builder方式"></a>

derive では対応しづらい、動的にコマンドを組み立てるようなケース向けの方式。普段はほぼ使わないが、対応関係だけ載せておく。

| 意味 | derive | builder |
| --- | --- | --- |
| コマンド | `struct` | `Command` |
| サブコマンド | `enum` | `subcommand` |
| 引数 | フィールド | `Arg` |
| 必須オプション | `Option`かどうか | `required(true)` |
| 入力の取得 | `parse()` | `get_matches()` |

```rust
Command::new("app")
    .subcommand(
        Command::new("add")
            .arg(Arg::new("name").long("name").required(true))
            .arg(Arg::new("force").long("force").action(ArgAction::SetTrue))
    )
```

`get_matches()` の結果(`ArgMatches`)から、値を文字列キーで取り出す。derive と違って**型がコンパイル時に保証されない**ので、キーの打ち間違いなどは実行時に発覚する。

```rust
use clap::{Arg, ArgAction, Command};

fn main() {
    let matches = Command::new("app")
        .arg(Arg::new("name").long("name").required(true))
        .arg(Arg::new("force").long("force").action(ArgAction::SetTrue))
        .get_matches();

    let name = matches.get_one::<String>("name").unwrap();
    let force = matches.get_flag("force");
    println!("name: {name}, force: {force}");
}
```

<pre><code class="tips">builder で作ったコマンドを derive の型に変換する (Cli::from_arg_matches) こともできる。普段は derive だけで十分</code></pre>
