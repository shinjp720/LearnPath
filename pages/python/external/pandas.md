---
title: pandas
layout: default
---

# pandas <a id="top" data-name="TOP"></a>

pandas は、Python で表形式のデータを扱うためのライブラリ。CSV や Excel、データベースからデータを読み込み、抽出、加工、集計、結合、出力までを行える。

最大の特徴は、行と列にラベルを持つ `DataFrame`。列の名前でデータを指定でき、計算は、ラベルを揃えて、列全体にまとめて適用される。

| データ構造 | 次元 | 内容 |
| --- | --- | --- |
| `Series` | 1 次元 | ラベル付きの配列。`DataFrame` の 1 列にあたる |
| `DataFrame` | 2 次元 | 行と列を持つ表。列ごとに型が違ってよい |
| `Index` | 1 次元 | 行や列のラベル |

---

## 概要 <a id="overview" data-name="概要"></a>

### 特徴

| 特徴 | 内容 |
| --- | --- |
| 多様な入出力 | CSV、Excel、JSON、Parquet、SQL などを読み書きできる |
| ラベルによる整列 | 演算の際に、インデックスと列名が自動で揃う |
| 欠損値の扱い | 欠損の検出、除去、補完のメソッドがある |
| 集計 | `groupby`、ピボット、移動平均などを備える |
| 時系列 | 日付の生成、期間の集約、タイムゾーンの変換ができる |

### 他の選択肢との比較

| 観点 | pandas | NumPy | 標準の `csv` | Polars |
| --- | --- | --- | --- | --- |
| 主な対象 | 表形式のデータ | 数値の多次元配列 | CSV の読み書き | 表形式のデータ |
| 列ごとの型 | ○ | ✕ (基本は単一の型) | ✕ (文字列) | ○ |
| 行のラベル | ○ | ✕ | ✕ | ✕ |
| 遅延評価 | ✕ | ✕ | ✕ | ○ |

### 向き不向き

| 場面 | 向き |
| --- | --- |
| メモリに収まる表データの分析、前処理 | ○ |
| Excel の定型作業の自動化 | ○ |
| メモリを大きく超えるデータ | ✕ (分割読み込みや、別の仕組みを検討する) |
| 大量の 1 行ずつの更新 | ✕ (データベースが適している) |

<pre><code class="caution">このドキュメントは、pandas 3.1 (2026年12月時点の最新は 3.1.2) を前提にしている。
pandas 3.0 で、Copy-on-Write と文字列型 str が標準になった。2.x 向けの古い記事のコードは、そのままでは意図どおりに動かないことがある。</code></pre>

---

## 導入 <a id="introduction" data-name="導入"></a>

### インストール

pandas 3.x には、Python 3.11 以降が必要になる。

```bash
python -m venv .venv
source .venv/bin/activate   # Windows は .venv\Scripts\activate
pip install pandas
```

uv を使う場合は、次のコマンドで追加する。

```bash
uv add pandas
```

### 追加のライブラリ

入出力の形式によっては、追加のライブラリが必要になる。

| ライブラリ | 用途 |
| --- | --- |
| `pyarrow` | Parquet の読み書き、文字列型の高速化 |
| `openpyxl` | `.xlsx` の読み書き |
| `sqlalchemy` | SQLite 以外のデータベースとの接続 |
| `matplotlib` | グラフの描画 |

```bash
pip install pyarrow openpyxl matplotlib
```

### インポートと確認

`pd` という別名でインポートするのが慣例。

```python
import pandas as pd

print(pd.__version__)
```

---

## 基本 <a id="basic" data-name="基本"></a>

### 最小の例

辞書のキーが列名、値が列のデータになる。

```python
import pandas as pd

df = pd.DataFrame(
    {
        "name": ["佐藤", "鈴木", "高橋", "田中"],
        "dept": ["営業", "開発", "開発", "営業"],
        "age": [28, 35, 42, 31],
        "salary": [320, 450, 520, 360],
    }
)
print(df)
```

```text
  name dept  age  salary
0   佐藤   営業   28     320
1   鈴木   開発   35     450
2   高橋   開発   42     520
3   田中   営業   31     360
```

### データの確認

| メソッド / 属性 | 内容 |
| --- | --- |
| `df.head(n)` | 先頭の n 行 (既定は 5) |
| `df.tail(n)` | 末尾の n 行 |
| `df.sample(n)` | 無作為に n 行 |
| `df.shape` | (行数, 列数) |
| `df.columns` | 列名 |
| `df.dtypes` | 列ごとの型 |
| `df.info()` | 型、欠損していない件数、メモリ使用量 |
| `df.describe()` | 数値列の件数、平均、標準偏差、四分位数 |

```python
print(df.shape)     # (行数, 列数)
print(df.dtypes)    # 列ごとの型
df.info()
print(df.describe())
```

<pre><code class="tips">データを読み込んだら、最初に head、info、describe を確認すると、型の誤りや欠損に気づきやすい。</code></pre>

### Series

`DataFrame` から 1 列を取り出すと、`Series` になる。

```python
ages = df["age"]
print(type(ages).__name__)   # Series
print(ages.mean())           # 平均
print(ages.max())            # 最大

s = pd.Series([10, 20, 30], index=["a", "b", "c"], name="score")
print(s["b"])                # ラベルで取り出す
```

---

## データ型 <a id="dtype" data-name="データ型"></a>

### 主な型

| 型 | 内容 |
| --- | --- |
| `int64` | 整数 |
| `float64` | 浮動小数点数 |
| `bool` | 真偽値 |
| `str` | 文字列 (3.0 以降の標準) |
| `datetime64` | 日時 |
| `timedelta64` | 時間の差 |
| `category` | 取りうる値が限られるデータ |
| `object` | 任意の Python オブジェクト |
| `Int64`、`boolean` | 欠損値を持てる整数、真偽値 (先頭が大文字) |

### 型の変換

```python
raw = pd.DataFrame({"id": ["1", "2", "3"], "price": ["100", "abc", "300"]})

raw["id"] = raw["id"].astype("int64")
raw["price"] = pd.to_numeric(raw["price"], errors="coerce")  # 変換できない値は欠損
print(raw)
print(raw.dtypes)
```

### 文字列型 str

pandas 3.0 以降、文字列の列は `object` ではなく `str` と推論される。`str` の列には、文字列と欠損値だけを入れられる。

```python
names = pd.Series(["a", "b", None])
print(names.dtype)   # str
```

<pre><code class="caution">dtype == "object" で文字列の列を判定する古いコードは、3.0 以降では一致しない。pd.api.types.is_string_dtype() などを使う。</code></pre>

### カテゴリ型

同じ値が繰り返し現れる列は、`category` にすると、メモリを節約できる。順序を付けると、大小の比較や並べ替えに使える。

```python
size_type = pd.CategoricalDtype(["S", "M", "L"], ordered=True)
sizes = pd.Series(["M", "L", "S", "M"]).astype(size_type)
print(sizes.sort_values().tolist())   # ['S', 'M', 'M', 'L']
print((sizes > "S").tolist())
```

---

## 入出力 <a id="io" data-name="入出力"></a>

### 対応する関数

| 形式 | 読み込み | 書き出し |
| --- | --- | --- |
| CSV | `pd.read_csv` | `df.to_csv` |
| Excel | `pd.read_excel` | `df.to_excel` |
| JSON | `pd.read_json` | `df.to_json` |
| Parquet | `pd.read_parquet` | `df.to_parquet` |
| SQL | `pd.read_sql` | `df.to_sql` |

### CSV

```python
df.to_csv("members.csv", index=False, encoding="utf-8")
loaded = pd.read_csv("members.csv")
print(loaded.head())
```

`read_csv` の主な引数は、次のとおり。

| 引数 | 内容 |
| --- | --- |
| `sep` | 区切り文字 (TSV は `"\t"`) |
| `encoding` | 文字コード (`"utf-8"`、`"cp932"` など) |
| `usecols` | 読み込む列 |
| `dtype` | 列の型の指定 |
| `parse_dates` | 日時として解釈する列 |
| `na_values` | 欠損とみなす値 |
| `nrows` | 読み込む行数 |
| `chunksize` | 分割して読み込む行数 |

```python
loaded = pd.read_csv(
    "members.csv",
    usecols=["name", "age"],
    dtype={"name": "str", "age": "int64"},
)
print(loaded)
```

<pre><code class="tips">郵便番号や社員番号のように、先頭の 0 に意味がある列は、dtype で str を指定する。
Excel で開く CSV は、encoding="utf-8-sig" で書き出すと、文字化けを防ぎやすい。</code></pre>

3.1 からは、条件を満たす大きな CSV は、複数のスレッドで並列に読み込まれる。スレッド数は、`mode.max_threads` で指定できる。

```python
with pd.option_context("mode.max_threads", 1):   # 直列で読み込む
    loaded = pd.read_csv("members.csv")
```

### Excel

`openpyxl` が必要になる。複数のシートを書き出すときは、`ExcelWriter` を使う。

```python
with pd.ExcelWriter("members.xlsx", engine="openpyxl") as writer:
    df.to_excel(writer, sheet_name="社員", index=False)
    df.describe().to_excel(writer, sheet_name="統計")

sheet = pd.read_excel("members.xlsx", sheet_name="社員", engine="openpyxl")
print(sheet)
```

### JSON と Parquet

Parquet は、型を保ったまま、列単位で圧縮して保存する形式。`pyarrow` が必要になる。

```python
df.to_json("members.json", orient="records", force_ascii=False)
print(pd.read_json("members.json"))

df.to_parquet("members.parquet")
print(pd.read_parquet("members.parquet", columns=["name", "salary"]))
```

### SQL

SQLite は、標準の `sqlite3` の接続を、そのまま渡せる。

```python
import sqlite3

con = sqlite3.connect(":memory:")
df.to_sql("members", con, index=False)

result = pd.read_sql(
    "SELECT name, salary FROM members WHERE salary >= ?",
    con,
    params=(400,),
)
print(result)
con.close()
```

<pre><code class="caution">SQL の条件の値を、f-string で文字列に埋め込んではいけない。SQL インジェクションを防ぐため、params で渡す。</code></pre>

---

## 抽出 <a id="selection" data-name="抽出"></a>

### 列の選択

```python
print(df["name"])              # 1 列 (Series)
print(df[["name", "salary"]])  # 複数の列 (DataFrame)
```

### loc と iloc

| 書き方 | 指定の方法 | スライスの終端 |
| --- | --- | --- |
| `df.loc[行, 列]` | ラベル、または条件 | 含む |
| `df.iloc[行, 列]` | 位置 (0 始まりの整数) | 含まない |
| `df.at[行, 列]` | ラベルで 1 つの値 | なし |
| `df.iat[行, 列]` | 位置で 1 つの値 | なし |

```python
print(df.loc[0:2, ["name", "age"]])   # ラベル 0〜2 の 3 行
print(df.iloc[0:2, 0:2])              # 位置 0〜1 の 2 行、2 列
print(df.at[1, "name"])               # 鈴木
```

### 条件で絞り込む

複数の条件は、`&` (かつ)、`|` (または)、`~` (否定) で組み合わせる。各条件は、括弧で囲む。

```python
print(df[df["age"] >= 30])
print(df[(df["dept"] == "開発") & (df["salary"] > 500)])
print(df[df["dept"].isin(["営業", "総務"])])
print(df[df["age"].between(30, 40)])
print(df.query("age >= 30 and dept == '営業'"))
```

<pre><code class="caution">条件の結合に、and、or、not を使うと、エラーになる。&amp;、|、~ を使い、各条件を括弧で囲む。</code></pre>

### pd.col を使う書き方

pandas 3.0 以降は、`pd.col()` で列を表す式を書ける。メソッドチェーンの中で、`lambda` の代わりになる。

```python
print(df.loc[pd.col("age") >= 30, ["name", "age"]])
```

3.1 では、`DataFrame.select` が追加され、`filter` も条件を受け取れるようになった。

```python
picked = (
    df.filter(pd.col("age") >= 30)                        # 行の絞り込み
      .select("name", "dept", monthly=pd.col("salary") / 12)  # 列の選択と計算
)
print(picked)
```

---

## 加工 <a id="transform" data-name="加工"></a>

### 列の追加と変更

```python
work = df.copy()
work["bonus"] = work["salary"] * 0.2

work = work.assign(
    total=pd.col("salary") + pd.col("bonus"),
    senior=pd.col("age") >= 35,
)
print(work)
```

### 条件に応じた値の更新

```python
work.loc[work["dept"] == "開発", "bonus"] += 10
work["grade"] = pd.cut(work["salary"], bins=[0, 350, 500, 1000], labels=["C", "B", "A"])
print(work)
```

### よく使う操作

| メソッド | 内容 |
| --- | --- |
| `rename(columns=...)` | 列名の変更 |
| `drop(columns=...)` | 列の削除 |
| `sort_values(by)` | 値で並べ替え |
| `sort_index()` | インデックスで並べ替え |
| `set_index(col)` | 列をインデックスにする |
| `reset_index()` | インデックスを列に戻す |
| `drop_duplicates()` | 重複した行の削除 |
| `value_counts()` | 値ごとの件数 |

```python
sorted_df = (
    df.rename(columns={"salary": "annual"})
      .sort_values(["dept", "annual"], ascending=[True, False])
      .reset_index(drop=True)
)
print(sorted_df)
print(df["dept"].value_counts())
```

<pre><code class="caution">3.1 で、sort_values、drop、rename、reset_index などの inplace 引数は非推奨になった。
戻り値を変数に代入する (df = df.sort_values("age"))。</code></pre>

### 関数の適用

| メソッド | 適用の単位 |
| --- | --- |
| `Series.map` | 値ごと |
| `DataFrame.map` | 全ての値ごと |
| `DataFrame.apply` | 列ごと (`axis=1` で行ごと) |
| `pipe` | `DataFrame` 全体 |

```python
codes = df["dept"].map({"営業": "S", "開発": "D"})
print(codes.tolist())

spread = df[["age", "salary"]].apply(lambda col: col.max() - col.min())
print(spread)
```

<pre><code class="tips">apply は Python の関数を繰り返し呼ぶため、遅くなりやすい。列どうしの演算や、str、dt アクセサで書ける場合は、そちらを使う。</code></pre>

---

## Copy-on-Write <a id="copy-on-write" data-name="Copy-on-Write"></a>

pandas 3.0 以降は、Copy-on-Write が常に有効になる。抽出で得たオブジェクトは、元のデータとは独立したもののように振る舞う。実際のコピーは、変更が必要になるまで遅らされる。

```python
base = pd.DataFrame({"x": [1, 2, 3]})
part = base[base["x"] > 1]
part.loc[:, "x"] = 0          # part だけが変わる

print(base["x"].tolist())     # [1, 2, 3]
print(part["x"].tolist())     # [0, 0]
```

### 連鎖代入

`[]` を 2 回重ねた代入は、元の `DataFrame` を更新しない。`loc` で 1 回で指定する。

```python
# ❌ 元の base は変わらない (警告が出る)
# base[base["x"] > 1]["x"] = 0

# ✅ 行と列を 1 回で指定する
base.loc[base["x"] > 1, "x"] = 0
print(base["x"].tolist())     # [1, 0, 0]
```

| 目的 | 書き方 |
| --- | --- |
| 元のデータを更新する | `df.loc[条件, 列] = 値` |
| 抽出した結果だけを更新する | 変数に代入してから、変更する |

<pre><code class="tips">3.0 以降は、SettingWithCopyWarning を避けるためだけの .copy() は、必要ない。</code></pre>

---

## 欠損値 <a id="missing" data-name="欠損値"></a>

欠損値は、型に応じて `NaN`、`NaT`、`pd.NA` などで表される。判定には、`isna()` を使う。

| メソッド | 内容 |
| --- | --- |
| `isna()` / `notna()` | 欠損の判定 |
| `dropna()` | 欠損を含む行 (または列) の削除 |
| `fillna(値)` | 欠損の補完 |
| `ffill()` / `bfill()` | 直前、直後の値で補完 |
| `interpolate()` | 前後の値から補間 |

```python
m = pd.DataFrame({"temp": [20.0, None, 24.0, None], "city": ["大阪", "京都", None, "神戸"]})

print(m.isna().sum())                        # 列ごとの欠損の件数
print(m.dropna(subset=["temp"]))             # temp が欠損の行を削除
print(m.fillna({"temp": m["temp"].mean(), "city": "不明"}))
print(m["temp"].ffill())
print(m["temp"].interpolate())
```

<pre><code class="caution">NaN は、自分自身とも等しくならない。== では欠損を判定できないため、isna() を使う。</code></pre>

---

## 文字列 <a id="string" data-name="文字列"></a>

文字列の列は、`str` アクセサで、まとめて処理できる。

| メソッド | 内容 |
| --- | --- |
| `str.strip()` | 前後の空白の除去 |
| `str.lower()` / `str.upper()` | 小文字、大文字への変換 |
| `str.contains()` | 部分一致 (既定は正規表現) |
| `str.startswith()` | 先頭の一致 |
| `str.replace()` | 置換 (正規表現は `regex=True`) |
| `str.split()` | 分割 (`expand=True` で列に展開) |
| `str.extract()` | 正規表現のグループを列に抽出 |

```python
mail = pd.Series(["  Taro@example.com ", "hanako@test.jp", None])

clean = mail.str.strip().str.lower()
print(clean)
print(clean.str.contains("example", na=False))
print(clean.str.split("@", expand=True))
print(clean.str.extract(r"^(?P<user>[^@]+)@(?P<domain>.+)$"))
```

<pre><code class="tips">記号をそのまま検索するときは、str.contains(".", regex=False) のように、正規表現を無効にする。
正規表現の書き方は、「正規表現」や「Python の re」のドキュメントを参照。</code></pre>

---

## 日時 <a id="datetime" data-name="日時"></a>

### 文字列からの変換

```python
dates = pd.to_datetime(pd.Series(["2026-01-05", "2026-02-10"]), format="%Y-%m-%d")

print(dates.dt.year.tolist())
print(dates.dt.month.tolist())
print(dates.dt.day_name().tolist())
print(dates.dt.strftime("%Y/%m/%d").tolist())
print(dates + pd.Timedelta(days=7))
```

### dt アクセサ

| 属性 / メソッド | 内容 |
| --- | --- |
| `dt.year`、`dt.month`、`dt.day` | 年、月、日 |
| `dt.day_of_week` | 曜日 (月曜が 0) |
| `dt.quarter` | 四半期 |
| `dt.to_period("M")` | 月などの期間に変換 |
| `dt.tz_localize()` | タイムゾーンを付与 |
| `dt.tz_convert()` | タイムゾーンを変換 |

```python
utc = dates.dt.tz_localize("UTC")
print(utc.dt.tz_convert("Asia/Tokyo"))
```

### 期間の生成と再集約

日時をインデックスにすると、`resample` で期間ごとに集計できる。

```python
idx = pd.date_range("2026-01-01", periods=90, freq="D")
sales = pd.Series(range(90), index=idx)

print(sales.resample("ME").sum())     # 月末基準の月次合計
print(sales.resample("W").mean().head())
print(sales.rolling(window=7).mean().tail())   # 7 日の移動平均
print(sales.loc["2026-02"].head())    # 月を指定して抽出
```

| 頻度 | 内容 |
| --- | --- |
| `D` | 日 |
| `W` | 週 |
| `ME` / `MS` | 月末 / 月初 |
| `QE` / `QS` | 四半期末 / 四半期初 |
| `YE` / `YS` | 年末 / 年初 |
| `h`、`min`、`s` | 時、分、秒 |

<pre><code class="caution">古い記事の M、H、T は、現在の版では使えない。ME、h、min を使う。
3.0 以降、日時の分解能は、ナノ秒とは限らない。整数に変換して計算するコードは、単位を確認する。</code></pre>

---

## 集計 <a id="groupby" data-name="集計"></a>

`groupby` は、データを分割し、各グループに処理を適用して、結果をまとめる。

```text
分割 (split) ──▶ 適用 (apply) ──▶ 結合 (combine)
```

### 基本の集計

```python
print(df.groupby("dept")["salary"].mean())
print(df.groupby("dept")[["age", "salary"]].max())
```

### 複数の集計

`agg` に、「結果の列名=(元の列, 関数)」の形で指定する。

```python
summary = df.groupby("dept", as_index=False).agg(
    count=("name", "size"),
    avg_age=("age", "mean"),
    total_salary=("salary", "sum"),
)
print(summary)
```

### agg、transform、filter

| メソッド | 結果の形 | 用途 |
| --- | --- | --- |
| `agg` | グループごとに 1 行 | 集計 |
| `transform` | 元と同じ行数 | グループの値を各行に付与 |
| `filter` | 元の行の一部 | 条件を満たすグループを残す |
| `apply` | 関数しだい | 上の 3 つで書けない処理 |

```python
g = df.groupby("dept")["salary"]
print(df.assign(diff=df["salary"] - g.transform("mean")))   # 部署平均との差
print(df.groupby("dept").filter(lambda x: x["salary"].sum() > 800))
```

<pre><code class="tips">欠損値をキーとするグループは、既定では除外される。残すときは、dropna=False を指定する。</code></pre>

---

## 結合 <a id="merge" data-name="結合"></a>

### merge

`merge` は、SQL の JOIN にあたる。

| `how` | 残る行 |
| --- | --- |
| `inner` | 両方にあるキー (既定) |
| `left` | 左の全ての行 |
| `right` | 右の全ての行 |
| `outer` | 両方の全ての行 |
| `cross` | 全ての組み合わせ |
| `left_anti` | 左にだけある行 (3.0 以降) |
| `right_anti` | 右にだけある行 (3.0 以降) |

```python
members = pd.DataFrame({"name": ["佐藤", "鈴木", "伊藤"], "dept_id": [1, 2, 3]})
depts = pd.DataFrame({"dept_id": [1, 2], "dept_name": ["営業", "開発"]})

print(members.merge(depts, on="dept_id", how="left", validate="many_to_one"))
print(members.merge(depts, on="dept_id", how="outer", indicator=True))
print(members.merge(depts, on="dept_id", how="left_anti"))
```

<pre><code class="tips">validate を指定すると、キーの重複で行が増える事故を検出できる。
indicator=True で、各行がどちらのデータに由来するかを確認できる。</code></pre>

### concat

`concat` は、複数のデータを、縦または横につなげる。

```python
a = pd.DataFrame({"id": [1, 2], "v": [10, 20]})
b = pd.DataFrame({"id": [3], "v": [30]})

print(pd.concat([a, b], ignore_index=True))   # 縦に連結
print(pd.concat([a, b], axis=1))              # 横に連結 (インデックスで整列)
```

<pre><code class="caution">ループの中で concat を繰り返すと、毎回コピーが起きて遅くなる。リストに集めて、最後に 1 回だけ連結する。</code></pre>

---

## 形の変換 <a id="reshape" data-name="形の変換"></a>

### 縦持ちと横持ち

```python
long = pd.DataFrame(
    {
        "month": ["1月", "1月", "2月", "2月"],
        "item": ["りんご", "みかん", "りんご", "みかん"],
        "qty": [10, 20, 15, 25],
    }
)

wide = long.pivot(index="month", columns="item", values="qty")
print(wide)

back = wide.reset_index().melt(id_vars="month", var_name="item", value_name="qty")
print(back)
```

### pivot_table とクロス集計

| 関数 | 内容 |
| --- | --- |
| `pivot` | 並べ替えのみ。キーが重複するとエラー |
| `pivot_table` | 重複するキーを集計する |
| `melt` | 横持ちを縦持ちにする |
| `stack` / `unstack` | 列とインデックスの階層を移し替える |
| `explode` | リストの要素を行に展開する |
| `pd.crosstab` | 件数のクロス集計 |

```python
table = long.pivot_table(index="month", columns="item", values="qty", aggfunc="sum", margins=True)
print(table)

tags = pd.DataFrame({"id": [1, 2], "tag": [["a", "b"], ["c"]]})
print(tags.explode("tag"))
print(pd.crosstab(df["dept"], df["age"] >= 35))
```

---

## グラフ <a id="plot" data-name="グラフ"></a>

`plot` メソッドは、`matplotlib` を使ってグラフを描く。

| `kind` | グラフ |
| --- | --- |
| `line` | 折れ線 (既定) |
| `bar` / `barh` | 縦棒 / 横棒 |
| `hist` | ヒストグラム |
| `box` | 箱ひげ図 |
| `scatter` | 散布図 |

```python
import matplotlib

matplotlib.use("Agg")   # 画面のない環境向け
import matplotlib.pyplot as plt

ax = df.plot(kind="scatter", x="age", y="salary", title="age and salary")
ax.figure.savefig("scatter.png", dpi=150)
plt.close(ax.figure)
```

<pre><code class="tips">日本語のラベルが四角で表示されるときは、matplotlib に日本語のフォントを設定する。</code></pre>

---

## パフォーマンス <a id="performance" data-name="パフォーマンス"></a>

| 方法 | 内容 |
| --- | --- |
| ベクトル化 | 列全体の演算を使い、行のループを避ける |
| 型の指定 | `category` や、小さい数値型を使う |
| 列の限定 | `usecols`、`columns` で、必要な列だけを読む |
| 分割読み込み | `chunksize` で、少しずつ処理する |
| 形式の変更 | 繰り返し読むデータは、Parquet で保存する |

```python
# ❌ 1 行ずつ処理する (遅い)
total = 0
for _, row in df.iterrows():
    total += row["salary"]

# ✅ 列をまとめて計算する
total = df["salary"].sum()
print(total)
```

### 分割読み込み

```python
total = 0
with pd.read_csv("members.csv", chunksize=2) as reader:
    for chunk in reader:
        total += chunk["salary"].sum()
print(total)
```

### メモリ使用量の確認

```python
print(df.memory_usage(deep=True))
small = df.astype({"dept": "category", "age": "int8"})
print(small.memory_usage(deep=True))
```

<pre><code class="tips">行数が少ないと、category にしても、メモリが減らないことがある。変換の前後で確認する。</code></pre>

---

## 実践例 <a id="example" data-name="実践例"></a>

注文データと商品マスタを結合し、月ごと、分類ごとの売上を集計する。

```python
from io import StringIO

import pandas as pd

ORDERS = """order_id,date,product_id,qty
1,2026-10-03,P01,2
2,2026-10-15,P02,1
3,2026-11-02,P01,5
4,2026-11-20,P03,3
5,2026-11-20,P03,3
"""

PRODUCTS = """product_id,category,price
P01,文具,120
P02,家電,3500
P03,文具,300
"""


def monthly_sales(orders: pd.DataFrame, products: pd.DataFrame) -> pd.DataFrame:
    """月と分類ごとの売上を、横持ちの表で返す。"""
    return (
        orders.drop_duplicates(subset=["date", "product_id", "qty"])  # 二重登録の除去
        .merge(products, on="product_id", how="left", validate="many_to_one")
        .assign(
            amount=pd.col("qty") * pd.col("price"),
            month=pd.col("date").dt.strftime("%Y-%m"),
        )
        .pivot_table(index="month", columns="category", values="amount",
                     aggfunc="sum", fill_value=0)
    )


orders = pd.read_csv(StringIO(ORDERS), parse_dates=["date"])
products = pd.read_csv(StringIO(PRODUCTS))

report = monthly_sales(orders, products)
print(report)
report.to_csv("report.csv", encoding="utf-8-sig")
```

<pre><code class="caution">この例の重複の除去は、日付、商品、数量が同じ注文を二重登録とみなしている。実際のデータでは、何を重複とするかを、業務の定義に合わせる。</code></pre>

---

## テスト <a id="test" data-name="テスト"></a>

`DataFrame` の比較に `==` を使うと、要素ごとの結果になる。テストには、`pandas.testing` の関数を使う。

| 関数 | 比較の対象 |
| --- | --- |
| `assert_frame_equal` | `DataFrame` |
| `assert_series_equal` | `Series` |
| `assert_index_equal` | `Index` |

```python
import pandas as pd
from pandas.testing import assert_frame_equal


def add_tax(df: pd.DataFrame) -> pd.DataFrame:
    return df.assign(total=pd.col("price") * 110 // 100)


def test_add_tax() -> None:
    source = pd.DataFrame({"price": [100, 200]})
    expected = pd.DataFrame({"price": [100, 200], "total": [110, 220]})
    assert_frame_equal(add_tax(source), expected)
    assert "total" not in source.columns   # 元のデータは変わらない


test_add_tax()
```

<pre><code class="tips">浮動小数点数の誤差は、rtol や atol で許容できる。型の違いを無視するときは、check_dtype=False を指定する。</code></pre>

---

## バージョン間の変更 <a id="migration" data-name="バージョン間の変更"></a>

| 古い書き方、挙動 | 現在 | バージョン |
| --- | --- | --- |
| `df.append(row)` | `pd.concat([df, row_df])` | 2.0 で削除 |
| `applymap` | `DataFrame.map` | 2.1 で非推奨、3.0 で削除 |
| `freq="M"`、`"H"` | `"ME"`、`"h"` | 3.0 |
| 文字列は `object` 型 | `str` 型 | 3.0 |
| 連鎖代入が更新する場合がある | 元は更新されない | 3.0 |
| `inplace=True` (並べ替え、削除など) | 戻り値を代入する | 3.1 で非推奨 |
| `dt.weekday` | `dt.day_of_week` | 3.1 で非推奨 |
| `read_parquet(engine="fastparquet")` | `engine="pyarrow"` | 3.1 で非推奨 |
| `join(lsuffix=..., rsuffix=...)` | `suffixes=...` | 3.1 で非推奨 |

3.1 では、NumPy 2.0.2 以降が必須になった。

<pre><code class="tips">2.x から移行するときは、先に 2.3 に上げて、警告がなくなるまで直してから、3.x に上げる。</code></pre>

---

## よくある落とし穴 <a id="pitfalls" data-name="よくある落とし穴"></a>

| 症状 | 原因 | 対処 |
| --- | --- | --- |
| `The truth value of a Series is ambiguous` | 条件を `and` や `or` で結合した | `&` や `<code>&#124;</code>` を使い、括弧で囲む |
| 代入したのに値が変わらない | 連鎖代入を使った | `loc` で 1 回で指定する |
| `ChainedAssignmentError` の警告が出る | 抽出結果への代入で、元を更新しようとした | `df.loc[条件, 列] = 値` と書く |
| `KeyError` | 列名の誤り、前後の空白 | `df.columns.tolist()` で確認する |
| `UnicodeDecodeError` | 文字コードの不一致 | `encoding="cp932"` などを指定する |
| 先頭の 0 が消える | 数値として読み込まれた | `dtype` で `str` を指定する |
| 整数の列が `float64` になる | 欠損値が含まれる | `Int64` 型を使う |
| `merge` の後に行が増える | 右側のキーが重複している | `validate` で検出し、重複を除く |
| 計算結果が `NaN` になる | インデックスが一致していない | `reset_index(drop=True)` などで揃える |
| 文字列の列の判定が効かない | 3.0 以降は `object` ではなく `str` | `pd.api.types.is_string_dtype()` を使う |
| 出力の CSV に余分な列がある | インデックスも書き出した | `index=False` を指定する |
| `str` の列に数値を代入できない | `str` 型は文字列と欠損値のみ | 先に `astype` で型を変える |

---

## 関連ライブラリ <a id="ecosystem" data-name="関連ライブラリ"></a>

| ライブラリ | 用途 |
| --- | --- |
| NumPy | 数値の配列計算 (pandas の基盤) |
| PyArrow | 列指向のデータ形式、Parquet |
| Matplotlib / seaborn | グラフの描画 |
| scikit-learn | 機械学習 |
| Polars | 別の DataFrame ライブラリ |
| DuckDB | `DataFrame` などに SQL を実行する |

公式のドキュメントは、[pandas documentation](https://pandas.pydata.org/docs/) を参照。
