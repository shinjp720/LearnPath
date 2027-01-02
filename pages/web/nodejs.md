---
title: Node.js
layout: default
---

# Node.js <a id="top" data-name="TOP"></a>

Node.js は、JavaScript をブラウザの外で実行するためのランタイム (runtime)。Web サーバー、コマンドラインツール、ビルドツールなどに使う。

最大の特徴は、イベントループ (event loop) による非ブロッキング I/O。1つのスレッドで、多数の通信やファイル操作を、同時に進められる。

| 用途 | 内容 |
| --- | --- |
| Web サーバー | HTTP API、リアルタイム通信 |
| コマンドライン | 自動化のスクリプト、CLI ツール |
| 開発基盤 | バンドラー、テスト、静的解析などのツールの実行環境 |

---

## 概要 <a id="overview" data-name="概要"></a>

### 構成要素

| 要素 | 役割 |
| --- | --- |
| V8 | JavaScript を実行するエンジン |
| libuv | イベントループと、非同期 I/O を提供するライブラリ |
| 標準モジュール | `node:fs`、`node:http` などの組み込み機能 |
| npm | パッケージマネージャー |

### ブラウザとの違い

| 観点 | ブラウザ | Node.js |
| --- | --- | --- |
| 主な対象 | 画面と操作 | サーバー、OS の機能 |
| グローバル | `window`、`document` | `process`、`globalThis` |
| ファイル操作 | 制限がある | `node:fs` で自由に扱える |
| モジュール | ES モジュール | ES モジュール、CommonJS |

### 向き不向き

| 向いている処理 | 向いていない処理 |
| --- | --- |
| I/O が中心の API サーバー | 長時間の重い計算を、メインスレッドで行う処理 |
| リアルタイム通信 | メモリの配置を、細かく制御したい処理 |
| フロントエンドと言語を揃えた開発 | OS に近い低レベルの開発 |

### リリースと LTS

本番環境では、LTS (Long Term Support) の版を使う。2027年1月時点の状況は、次のとおり。

| 版 | 状態 | サポート終了 |
| --- | --- | --- |
| 26 | Active LTS | 2029年4月 |
| 24 | Maintenance LTS | 2028年4月 |
| 22 | Maintenance LTS | 2027年4月 |

Node.js 27 からは、リリースの方式が変わる予定。

| 項目 | 26 まで | 27 から |
| --- | --- | --- |
| メジャー版の公開 | 年2回 | 年1回 (4月) |
| LTS になる版 | 偶数版のみ | すべての版 (10月) |
| 版の番号 | 順番 | 公開した西暦に対応 (27 は 2027年) |

<pre><code class="caution">このドキュメントは、Node.js 26 (2027年1月時点) を前提にしている。
22 は 2027年4月にサポートが終わるため、新規の開発には使わない。</code></pre>

---

## 導入 <a id="introduction" data-name="導入"></a>

### インストールの方法

| 方法 | 内容 |
| --- | --- |
| 公式インストーラー | [nodejs.org](https://nodejs.org/) から入手する |
| バージョン管理ツール | `nvm`、`fnm`、`Volta` などで、複数の版を切り替える |
| コンテナ | 公式の Docker イメージ `node` を使う |

```bash
# バージョンの確認
node --version
npm --version
```

<pre><code class="tips">プロジェクトごとに版が違う場合は、バージョン管理ツールが便利。
.nvmrc などのファイルに版を書き、チームで揃える。</code></pre>

### 最初のプログラム

```javascript
// hello.mjs
const name = process.argv[2] ?? 'Node.js';
console.log(`Hello, ${name}`);
```

```bash
node hello.mjs しん
```

```text
Hello, しん
```

### よく使う起動オプション

| オプション | 内容 |
| --- | --- |
| `--watch` | ファイルの変更を検知して、再起動する |
| `--env-file=.env` | ファイルから環境変数を読み込む |
| `--test` | テストを実行する |
| `--inspect` | デバッガーの接続を受け付ける |
| `--run <name>` | `package.json` のスクリプトを実行する |
| `--permission` | 権限モデルを有効にする |

---

## モジュール <a id="modules" data-name="モジュール"></a>

モジュールの形式は、ES モジュール (ESM) と CommonJS (CJS) の2つ。新しいコードでは、ESM を使う。

| 観点 | ESM | CommonJS |
| --- | --- | --- |
| 読み込み | `import` | `require()` |
| 公開 | `export` | `module.exports` |
| 拡張子 | `.mjs` | `.cjs` |
| 現在のファイルの場所 | `import.meta.dirname` | `__dirname` |
| トップレベルの `await` | ○ | ✕ |

`.js` の形式は、`package.json` の `type` で決まる。

```json
{
  "type": "module"
}
```

### ESM の例

```javascript
// math.mjs
export function add(a, b) {
  return a + b;
}

export default function square(x) {
  return x * x;
}
```

```javascript
// main.mjs
import square, { add } from './math.mjs';

console.log(add(1, 2), square(3));
```

### CommonJS の例

```javascript
// greet.cjs
module.exports = function greet(name) {
  return `Hello, ${name}`;
};
```

```javascript
// main.cjs
const greet = require('./greet.cjs');

console.log(greet('CJS'));
```

<pre><code class="tips">標準モジュールは、node:fs のように node: を付けて読み込む。
同じ名前の npm パッケージと、区別できる。</code></pre>

<pre><code class="caution">ESM の相対パスの読み込みでは、拡張子を省略しない。
新しい版では require() で ESM を読み込めるが、トップレベルの await を含むモジュールは読み込めない。</code></pre>

---

## npm とパッケージ管理 <a id="npm" data-name="npm"></a>

### 主なコマンド

| コマンド | 内容 |
| --- | --- |
| `npm init -y` | `package.json` を作る |
| `npm install <pkg>` | 依存を追加する |
| `npm install -D <pkg>` | 開発用の依存を追加する |
| `npm ci` | ロックファイルのとおりに、入れ直す |
| `npm run <name>` | スクリプトを実行する |
| `npm outdated` | 古い依存を調べる |
| `npm audit` | 既知の脆弱性を調べる |
| `npx <pkg>` | パッケージのコマンドを実行する |

### package.json

```json
{
  "name": "my-app",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "engines": {
    "node": ">=24"
  },
  "scripts": {
    "dev": "node --watch --env-file=.env src/main.js",
    "test": "node --test"
  }
}
```

| 項目 | 内容 |
| --- | --- |
| `private` | 誤って公開することを防ぐ |
| `type` | `.js` のモジュール形式を指定する |
| `engines` | 対応する Node.js の版を示す |
| `scripts` | よく使うコマンドに名前を付ける |
| `dependencies` | 実行に必要な依存 |
| `devDependencies` | 開発だけで使う依存 |

### バージョンの指定

| 書き方 | 許可する範囲 |
| --- | --- |
| `1.2.3` | その版のみ |
| `~1.2.3` | `1.2.x` の範囲 (パッチの更新) |
| `^1.2.3` | `1.x.x` の範囲 (マイナーの更新) |

<pre><code class="caution">package-lock.json は、リポジトリに含める。CI では npm install ではなく npm ci を使う。
依存の追加は、インストール時にスクリプトが実行される可能性があるため、名前と配布元を確認する。</code></pre>

---

## イベントループ <a id="event-loop" data-name="イベントループ"></a>

Node.js は、JavaScript を1つのメインスレッドで実行する。I/O の待ち時間は OS や libuv に任せ、完了したらコールバックを実行する。

### 主なフェーズ

| フェーズ | 処理する内容 |
| --- | --- |
| timers | `setTimeout`、`setInterval` |
| poll | I/O のコールバック |
| check | `setImmediate` |
| close callbacks | `close` イベント |

### 実行の順序

`process.nextTick` と Promise のコールバック (マイクロタスク) は、次のフェーズに進む前に実行される。

```javascript
// order.cjs
setTimeout(() => console.log('timeout'), 0);
Promise.resolve().then(() => console.log('promise'));
process.nextTick(() => console.log('nextTick'));
console.log('sync');
```

```text
sync
nextTick
promise
timeout
```

<pre><code class="caution">この順序は CommonJS の場合。ESM のトップレベルでは、promise が nextTick より先に実行される。
順序に依存するコードは書かない。</code></pre>

### ブロッキング

重い同期処理は、他のすべての処理を止める。

```javascript
import { readFileSync } from 'node:fs';
import { readFile } from 'node:fs/promises';

// ❌ 読み込みが終わるまで、全体が止まる
const a = readFileSync(import.meta.filename, 'utf8');

// ✅ 待っている間に、他の処理が進む
const b = await readFile(import.meta.filename, 'utf8');

console.log(a.length === b.length);
```

<pre><code class="tips">起動時に1回だけ設定を読むような処理は、同期版でもよい。
リクエストを処理する経路では、非同期版を使う。</code></pre>

---

## 非同期処理 <a id="async" data-name="非同期処理"></a>

### 書き方の比較

| 書き方 | 特徴 | 現在の位置付け |
| --- | --- | --- |
| コールバック | 第1引数がエラー | 古い API で使う |
| Promise | `then` でつなぐ | 基礎となる仕組み |
| `async` / `await` | 同期処理のように書ける | 推奨 |

### 直列と並列

```javascript
import { setTimeout as sleep } from 'node:timers/promises';

async function task(name) {
  await sleep(100);
  return name;
}

// 直列: 約 200 ms
const first = await task('a');
const second = await task('b');

// 並列: 約 100 ms
const results = await Promise.all([task('c'), task('d')]);

console.log(first, second, results);
```

### Promise の集約

| メソッド | 完了の条件 |
| --- | --- |
| `Promise.all` | すべて成功。1つ失敗すると、失敗になる |
| `Promise.allSettled` | すべて終了。成否を個別に返す |
| `Promise.race` | 最初に終了したもの |
| `Promise.any` | 最初に成功したもの |

### 中断とタイムアウト

`AbortSignal` で、処理を中断する。

```javascript
import { setTimeout as sleep } from 'node:timers/promises';

try {
  await sleep(5000, null, { signal: AbortSignal.timeout(100) });
} catch (error) {
  console.log(error.name); // AbortError
}
```

---

## エラー処理 <a id="error" data-name="エラー処理"></a>

### 種類と対処

| 種類 | 対処 |
| --- | --- |
| 想定内の失敗 (ファイルがない、入力が不正) | 捕まえて、処理を分ける |
| プログラムのバグ | ログに残して終了し、再起動する |
| `await` した Promise の失敗 | `try` / `catch` |
| `EventEmitter` のエラー | `error` イベントを購読する |

```javascript
import { readFile } from 'node:fs/promises';

class ConfigError extends Error {
  name = 'ConfigError';
}

async function loadConfig(path) {
  try {
    return JSON.parse(await readFile(path, 'utf8'));
  } catch (error) {
    // 原因を cause に残す
    throw new ConfigError(`設定を読めない: ${path}`, { cause: error });
  }
}

try {
  await loadConfig('missing.json');
} catch (error) {
  console.log(error.message, error.cause.code);
}
```

```text
設定を読めない: missing.json ENOENT
```

<pre><code class="caution">捕まえていない例外や、拒否された Promise は、既定でプロセスを終了させる。
uncaughtException で捕まえて、そのまま処理を続けない。状態が壊れている可能性がある。</code></pre>

---

## ファイル操作 <a id="file-system" data-name="ファイル操作"></a>

`node:fs/promises` と `node:path` を使う。

| 関数 | 内容 |
| --- | --- |
| `readFile` | 読み込む |
| `writeFile` | 書き込む (上書き) |
| `appendFile` | 末尾に追記する |
| `mkdir` | ディレクトリを作る |
| `readdir` | 一覧を取得する |
| `rm` | 削除する |
| `stat` | 情報を取得する |

```javascript
import { mkdir, readdir, readFile, writeFile } from 'node:fs/promises';
import { join } from 'node:path';

const dir = join(import.meta.dirname, 'data');

await mkdir(dir, { recursive: true });
await writeFile(join(dir, 'memo.txt'), 'こんにちは\n', 'utf8');

console.log(await readdir(dir));
console.log(await readFile(join(dir, 'memo.txt'), 'utf8'));
```

<pre><code class="caution">利用者の入力を、そのままパスに使わない。../ を使って、想定外の場所を読まれる (パストラバーサル)。
解決したパスが、許可したディレクトリの中にあることを確認する。</code></pre>

---

## ストリーム <a id="stream" data-name="ストリーム"></a>

ストリーム (stream) は、データを少しずつ処理する仕組み。大きなファイルを、全部メモリに載せずに扱える。

| 種類 | 内容 | 例 |
| --- | --- | --- |
| Readable | 読み出す | ファイルの読み込み |
| Writable | 書き込む | ファイルの書き込み |
| Duplex | 読み書きの両方 | TCP ソケット |
| Transform | 変換して流す | 圧縮 |

### pipeline

`pipeline` は、エラーの伝播と後始末を、まとめて行う。

```javascript
import { createReadStream, createWriteStream } from 'node:fs';
import { pipeline } from 'node:stream/promises';
import { createGzip } from 'node:zlib';

await pipeline(
  createReadStream(import.meta.filename),
  createGzip(),
  createWriteStream(`${import.meta.filename}.gz`),
);
console.log('圧縮が完了');
```

### 1行ずつ読む

```javascript
import { createReadStream } from 'node:fs';
import { createInterface } from 'node:readline';

const lines = createInterface({
  input: createReadStream(import.meta.filename),
  crlfDelay: Infinity,
});

let count = 0;
for await (const line of lines) {
  count += 1;
}
console.log(count);
```

<pre><code class="tips">書き込みが追いつかないときに、読み込みを抑える仕組みを、バックプレッシャー (backpressure) と呼ぶ。
pipeline を使うと、自動で調整される。</code></pre>

---

## Buffer とイベント <a id="buffer-events" data-name="Bufferとイベント"></a>

### Buffer

`Buffer` は、バイト列を扱う型。`Uint8Array` のサブクラス。

```javascript
const buf = Buffer.from('あい', 'utf8');

console.log(buf.length);             // 6 (バイト数)
console.log(buf.toString('base64'));
console.log(buf.toString('utf8'));   // あい
```

### EventEmitter

```javascript
import { EventEmitter, once } from 'node:events';

const job = new EventEmitter();

job.on('progress', (percent) => console.log(`${percent}%`));

const done = once(job, 'done');
job.emit('progress', 50);
job.emit('done', 'ok');

console.log(await done); // [ 'ok' ]
```

| メソッド | 内容 |
| --- | --- |
| `on` | 購読する |
| `once` | 1回だけ購読する |
| `off` | 購読を解除する |
| `emit` | イベントを発行する (リスナーは同期で実行される) |

---

## HTTP サーバー <a id="http" data-name="HTTPサーバー"></a>

標準の `node:http` だけで、サーバーを作れる。

```javascript
import { createServer } from 'node:http';

const server = createServer((req, res) => {
  const { pathname } = new URL(req.url, 'http://localhost');

  if (req.method === 'GET' && pathname === '/health') {
    res.writeHead(200, { 'content-type': 'application/json' });
    res.end(JSON.stringify({ status: 'ok' }));
    return;
  }

  res.writeHead(404, { 'content-type': 'text/plain; charset=utf-8' });
  res.end('見つからない');
});

server.listen(3000, () => console.log('http://localhost:3000'));
```

```bash
curl http://localhost:3000/health
```

### fetch

HTTP クライアントとして、グローバルの `fetch` を使える。

```javascript
const res = await fetch('https://nodejs.org/dist/index.json', {
  signal: AbortSignal.timeout(5000),
});

if (!res.ok) {
  throw new Error(`HTTP ${res.status}`);
}

const releases = await res.json();
console.log(releases[0].version);
```

<pre><code class="caution">fetch は、404 や 500 でも例外にならない。res.ok を必ず確認する。</code></pre>

### フレームワーク

| 名前 | 特徴 |
| --- | --- |
| Express | 利用例が多い、小さな構成 |
| Fastify | 性能と、スキーマによる検証を重視 |
| Hono | Web 標準の API を基にし、複数のランタイムで動く |
| NestJS | 大規模向けの、構造化された設計 |

---

## プロセスと環境変数 <a id="process" data-name="プロセスと環境変数"></a>

| API | 内容 |
| --- | --- |
| `process.argv` | コマンドライン引数 |
| `process.env` | 環境変数 (値はすべて文字列) |
| `process.cwd()` | 作業ディレクトリ |
| `process.exitCode` | 終了コードを指定する |
| `process.on('SIGTERM', ...)` | 終了の合図を受け取る |

### 引数の解析

```javascript
import { parseArgs } from 'node:util';

const { values, positionals } = parseArgs({
  options: {
    verbose: { type: 'boolean', short: 'v' },
    out: { type: 'string', short: 'o', default: 'dist' },
  },
  allowPositionals: true,
});

console.log(values.verbose ?? false, values.out, positionals);
```

### 安全な終了 (graceful shutdown)

```javascript
import { createServer } from 'node:http';

const server = createServer((req, res) => res.end('ok'));
server.listen(3000);

process.on('SIGTERM', () => {
  // 新しい接続を止め、処理中のリクエストを待つ
  server.close(() => console.log('終了'));
});
```

<pre><code class="caution">.env ファイルには秘密の値が入るため、リポジトリに含めない。
process.env.DEBUG が "false" でも、文字列なので真になる。</code></pre>

---

## 並列処理 <a id="parallel" data-name="並列処理"></a>

| 仕組み | 単位 | 向いている用途 |
| --- | --- | --- |
| `worker_threads` | スレッド | CPU を使う計算 |
| `child_process` | 別プロセス | 外部コマンドの実行 |
| `cluster` | 複数プロセス | サーバーで複数の CPU を使う |

### worker_threads

```javascript
import { Worker, isMainThread, parentPort, workerData } from 'node:worker_threads';

function fib(n) {
  return n < 2 ? n : fib(n - 1) + fib(n - 2);
}

if (isMainThread) {
  const worker = new Worker(new URL(import.meta.url), { workerData: 30 });
  worker.on('message', (value) => console.log(value));
  worker.on('error', (error) => console.error(error));
} else {
  parentPort.postMessage(fib(workerData));
}
```

```text
832040
```

### child_process

```javascript
import { execFile } from 'node:child_process';
import { promisify } from 'node:util';

const run = promisify(execFile);
const { stdout } = await run('node', ['--version']);
console.log(stdout.trim());
```

<pre><code class="caution">exec はシェルを通すため、利用者の入力を含めると、コマンドインジェクションが起きる。
引数を配列で渡す execFile や spawn を使う。</code></pre>

---

## 日時 (Temporal) <a id="temporal" data-name="日時"></a>

`Temporal` は、`Date` の問題点を解消する、日時の API。Node.js 26 では、読み込みなしで使える。

| 型 | 表すもの |
| --- | --- |
| `Temporal.Instant` | 時間軸上の1点 |
| `Temporal.ZonedDateTime` | タイムゾーン付きの日時 |
| `Temporal.PlainDate` | 日付のみ |
| `Temporal.PlainTime` | 時刻のみ |
| `Temporal.PlainDateTime` | タイムゾーンのない日時 |
| `Temporal.Duration` | 期間 |

### Date との違い

| 観点 | `Date` | `Temporal` |
| --- | --- | --- |
| 値の変更 | 可能 (可変) | 不可 (不変) |
| 月の番号 | `0〜11` | `1〜12` |
| タイムゾーン | UTC とローカルが中心 | 名前で指定できる |
| 精度 | ミリ秒 | ナノ秒 |

### 日付の計算

```javascript
const start = Temporal.PlainDate.from('2027-01-31');
const next = start.add({ months: 1 });

console.log(next.toString());   // 2027-02-28
console.log(start.toString());  // 2027-01-31 (元の値は変わらない)

const end = Temporal.PlainDate.from('2027-04-30');
console.log(start.until(end).days); // 89
```

### タイムゾーンの変換

```javascript
const tokyo = Temporal.ZonedDateTime.from('2027-01-02T09:00:00[Asia/Tokyo]');
const london = tokyo.withTimeZone('Europe/London');

console.log(london.toString()); // 2027-01-02T00:00:00+00:00[Europe/London]
```

### 現在の日時と比較

```javascript
const today = Temporal.Now.plainDateISO('Asia/Tokyo');
const deadline = Temporal.PlainDate.from('2027-04-30');

// 負の値は today が前、0 は同じ日、正の値は後
console.log(Temporal.PlainDate.compare(today, deadline));
```

<pre><code class="caution">Temporal の値は、&lt; や &gt; で比較できない (TypeError になる)。compare や equals を使う。
Node.js 24 以前では、既定で使えない。</code></pre>

---

## SQLite (node:sqlite) <a id="sqlite" data-name="SQLite"></a>

`node:sqlite` は、SQLite を扱う標準モジュール。追加のパッケージなしで、データベースを使える。

| API | 内容 |
| --- | --- |
| `new DatabaseSync(path)` | データベースを開く (`':memory:'` はメモリ上) |
| `db.exec(sql)` | 結果を返さない SQL を実行する |
| `db.prepare(sql)` | プリペアドステートメントを作る |
| `stmt.run(...)` | 実行して、変更の情報を返す |
| `stmt.get(...)` | 1行を取得する |
| `stmt.all(...)` | すべての行を配列で取得する |
| `db.close()` | 閉じる |

<pre><code class="caution">node:sqlite は、2027年1月時点で、リリース候補 (release candidate) の段階。安定版ではない。
26.15.1 には Database という名前もあるが、24 などでも動くように、ここでは DatabaseSync を使う。</code></pre>

### 基本の操作

```javascript
import { DatabaseSync } from 'node:sqlite';

const db = new DatabaseSync(':memory:');

db.exec(`
  CREATE TABLE users (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL
  ) STRICT
`);

const insert = db.prepare('INSERT INTO users (name) VALUES (?)');
insert.run('しん');
insert.run('はな');

const find = db.prepare('SELECT id, name FROM users WHERE id = ?');
console.log({ ...find.get(1) });
console.log(db.prepare('SELECT * FROM users').all().length);

db.close();
```

```text
{ id: 1, name: 'しん' }
2
```

### トランザクション

```javascript
import { DatabaseSync } from 'node:sqlite';

const db = new DatabaseSync(':memory:');
db.exec('CREATE TABLE items (name TEXT NOT NULL UNIQUE) STRICT');
const insert = db.prepare('INSERT INTO items (name) VALUES (?)');

db.exec('BEGIN');
try {
  insert.run('a');
  insert.run('a'); // 重複のため失敗する
  db.exec('COMMIT');
} catch (error) {
  db.exec('ROLLBACK');
  console.log('取り消し');
}

console.log(db.prepare('SELECT * FROM items').all().length); // 0
```

<pre><code class="caution">利用者の入力を、SQL の文字列に連結しない。? などのプレースホルダーで渡す。
実行は同期のため、重い問い合わせはイベントループを止める。</code></pre>

SQL の書き方は「SQL」のドキュメントを参照。

---

## TypeScript <a id="typescript" data-name="TypeScript"></a>

新しい版の Node.js は、型注釈を取り除いて、`.ts` ファイルを直接実行できる (type stripping)。Node.js 26 では、安定版の機能。

```ts
// user.ts
interface User {
  name: string;
}

const user: User = { name: 'しん' };
console.log(user.name);
```

```bash
node user.ts
```

| 構文 | 直接の実行 |
| --- | --- |
| 型注釈、`interface`、`type` | ○ |
| `enum` | ✕ |
| コンストラクターのパラメータープロパティ | ✕ |
| デコレーター | ✕ |

```bash
# 型の検査は、別に実行する
npm install -D typescript @types/node
npx tsc --noEmit
```

<pre><code class="caution">Node.js は型を検査しない。型の誤りがあっても実行される。
型だけの読み込みは import type と書く。--experimental-transform-types は 26 で削除された。</code></pre>

---

## テスト <a id="test" data-name="テスト"></a>

標準の `node:test` と `node:assert` で、テストを書ける。

```javascript
// sum.test.mjs
import assert from 'node:assert/strict';
import { describe, it } from 'node:test';

const sum = (values) => values.reduce((a, b) => a + b, 0);

describe('sum', () => {
  it('合計を返す', () => {
    assert.equal(sum([1, 2, 3]), 6);
  });

  it('空の配列は 0', () => {
    assert.equal(sum([]), 0);
  });
});
```

```bash
node --test
node --test --watch
```

| 機能 | 内容 |
| --- | --- |
| `assert.equal` | 値の一致 |
| `assert.deepEqual` | 構造の一致 |
| `assert.rejects` | Promise の失敗を確認する |
| `mock.fn()` | 呼び出しを記録する関数 |

<pre><code class="tips">外部のツールとしては、Vitest や Jest がよく使われる。
依存を増やしたくない場合は、標準の機能で始める。</code></pre>

---

## デバッグと性能 <a id="debug" data-name="デバッグと性能"></a>

```bash
# 最初の行で停止して、デバッガーを待つ
node --inspect-brk app.js

# CPU プロファイルを取得する
node --cpu-prof app.js
```

| 目的 | 方法 |
| --- | --- |
| ブレークポイント | `--inspect` と、Chrome DevTools やエディター |
| CPU の調査 | `--cpu-prof` |
| メモリの調査 | ヒープスナップショット |
| 時間の計測 | `console.time`、`node:perf_hooks` |
| イベントループの遅延 | `monitorEventLoopDelay` |

<pre><code class="caution">デバッガーの接続先を、外部に公開しない。接続できると、任意のコードを実行できる。</code></pre>

---

## セキュリティ <a id="security" data-name="セキュリティ"></a>

| 脅威 | 対策 |
| --- | --- |
| 依存パッケージの脆弱性や改ざん | ロックファイル、`npm audit`、依存の削減 |
| インジェクション | 入力の検証、プレースホルダー、`execFile` |
| 秘密の漏えい | 環境変数や秘密管理の仕組みを使う |
| 大きすぎる入力 | サイズの上限と、タイムアウト |
| 古い版の利用 | サポート中の LTS に更新する |

### 権限モデル

`--permission` を付けると、ファイルの操作などが、既定で禁止される。

```bash
node --permission --allow-fs-read=/app app.js
```

<pre><code class="caution">権限モデルは、信頼できるコードの誤操作を防ぐためのもの。
悪意のあるコードを隔離する仕組み (サンドボックス) ではない。</code></pre>

---

## 古いコードからの変更 <a id="migration" data-name="古いコードからの変更"></a>

| 古い書き方 | 現在の書き方 |
| --- | --- |
| `require('fs')` | `import fs from 'node:fs'` |
| コールバックの `fs.readFile` | `node:fs/promises` |
| `Date` による日時の計算 | <a href="#temporal">Temporal</a> |
| `new Buffer()` | `Buffer.from()`、`Buffer.alloc()` |
| `url.parse()` | `new URL()` |
| `request` パッケージ | `fetch` |
| `nodemon` | `node --watch` |
| `dotenv` (単純な読み込み) | `node --env-file` |
| `ts-node` (型を消すだけの用途) | `node file.ts` |
| `res.writeHeader()` | `res.writeHead()` |

---

## よくある落とし穴 <a id="pitfalls" data-name="よくある落とし穴"></a>

| 症状 | 原因 | 対処 |
| --- | --- | --- |
| `Cannot use import statement outside a module` | CommonJS として扱われている | `type` を `module` にするか、`.mjs` を使う |
| `require is not defined` | ESM で `require` を使っている | `import` を使う |
| `__dirname is not defined` | ESM には存在しない | `import.meta.dirname` を使う |
| `ERR_MODULE_NOT_FOUND` | 拡張子の省略、依存の未導入 | パスと `npm install` を確認する |
| `EADDRINUSE` | ポートが使用中 | 別のポートにするか、使用中の処理を止める |
| `ENOENT` | パスが作業ディレクトリ基準になっている | `import.meta.dirname` から組み立てる |
| 全体の応答が遅い | 同期処理や重い計算 | 非同期版や Worker を使う |
| `forEach` の中の `await` が待たれない | `forEach` は Promise を待たない | `for...of` か `Promise.all` を使う |
| `heap out of memory` | 大量のデータを一度に読む | ストリームを使う |
| メモリが増え続ける | リスナーやキャッシュの解放漏れ | `off` と、上限のあるキャッシュを使う |

---

## 関連 <a id="ecosystem" data-name="関連"></a>

| 名前 | 内容 |
| --- | --- |
| Deno | 権限の制御と TypeScript を重視したランタイム |
| Bun | ランタイム、パッケージ管理、テストを一体にしたツール |
| pnpm | ディスクの使用量を抑えるパッケージマネージャー |
| Yarn | 別のパッケージマネージャー |
| Vite | フロントエンドの開発サーバーとビルドツール |

JavaScript の言語の基本は「JavaScript」、型の書き方は「TypeScript」のドキュメントを参照。
