---
title: "AIによる数値解析やログ分析には、DuckDBが汎用的に使えて便利（Athenaも添えて）"
emoji: "🦆"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["ai", "duckdb"]
publication_name: "globis"
published: true
---

この記事は [GLOBIS Advent Calendar 2026](https://qiita.com/advent-calendar/2026/globis) 2日目の記事です。

SREやマネージャーの業務のなかで、なんらかのデータやメトリクスを解析、調査、分析する機会は多くありますが、こういった作業も近年ではClaude Codeに任せてしまえば、だいぶ良い感じにやってくれるようになりました。

ただ、何も考えずに分析を依頼するとAIが直接データを読みに行ったり、一度アドホックな分析をするためだけに数千文字にわたるような長大なPythonを書いてきたりします。そんなものは到底読めないですし、Pythonとなると実行できることの幅も広いので、迂闊に承認できずに困ることがあります。かと言ってシェルスクリプトのワンライナーなどにされても、実行が遅くてやきもきしますし、あまり良い解決ではありません。

この手の集計、分析用途では [DuckDB](https://duckdb.org/) をよく使っています。

## DuckDBとは

https://duckdb.org/

ご存知の方も多いと思いますが、DuckDBはインプロセス型のカラムナデータベースです。データをいったんDBに取り込んでからクエリする、一般的なデータベースと異なり、特に設定などの前準備をすることなく、各種データファイルを直接クエリできるという特徴があります。対応しているデータ形式も非常に多いです。

* 標準対応
  * CSV
  * JSON
  * Apache Parquet
* 拡張機能で対応
  * Excel
  * Apache Iceberg
  * SQLite
  * 他

このような取り回しのしやすさから、Claude Codeからの分析処理については、大半をDuckDBに担わせています。

## Sample 1: CSVファイルからの数値集計処理

いくつか例を示します。例えばAWSのCost ExplorerからダウンロードしたCSVより、EC2、Saving Plans、EKSの月別経費を抜き出したいときがあり、当初はPythonで処理を書いていました。


```python
import csv

with open('cost_Service_Monthly_2025-09-01_2026-08-31.csv', newline='') as f:
    reader = csv.reader(f)
    rows = list(reader)

header = rows[0]
month_rows = rows[2:14]
services = header[1:-1]

ec2_idx = services.index('Amazon Elastic Compute Cloud($)') + 1
sp_idx = services.index('Savings Plans for AWS Compute usage($)') + 1
eks_idx = services.index('Amazon Elastic Container Service for Kubernetes($)') + 1

print(f"{'month':12s} {'EC2':>10s} {'SavingsPlan':>12s} {'EC2+SP':>10s} {'EKS':>8s}")
for row in month_rows:
    ec2 = float(row[ec2_idx])
    sp = float(row[sp_idx])
    eks = float(row[eks_idx])
    print(f"{row[0]:12s} {ec2:10,.0f} {sp:12,.0f} {ec2+sp:10,.0f} {eks:8,.0f}")
```

これをDuckDBのクエリに書き換えると以下のようになります。

```sql
SELECT "サービス" AS month,
       "Amazon Elastic Compute Cloud($)" AS ec2,
       "Savings Plans for AWS Compute usage($)" AS savings_plan,
       ec2 + savings_plan AS ec2_sp,
       "Amazon Elastic Container Service for Kubernetes($)" AS eks
FROM 'cost.csv'
WHERE month LIKE '20%'
ORDER BY month
```

文字数としては半分以下になりました。また、処理を頭から追っていくよりも、SQLの1文のほうが個人的には読みやすく、Claude Codeに実行許可を求められたときに、承認もしやすく感じます。

## Sample 2: S3に保存したCloudFrontログを解析する

解析対象のファイルは、必ずしもローカルに置く必要はありません。Amazon S3上のファイルに対して直接クエリをかけることもできます。

```sql
-- 認証設定を定義
INSTALL httpfs; LOAD httpfs;
INSTALL aws; LOAD aws;

CREATE OR REPLACE SECRET s (
  TYPE s3,
  PROVIDER credential_chain,
  CHAIN 'sso',
  PROFILE 'xxx',
  REGION 'ap-northeast-1'
);

-- 3日分のログからテーブル作成
CREATE TEMP TABLE logs AS
SELECT *,
  to_timestamp(request_timestamp) AT TIME ZONE 'Asia/Tokyo' AS ts_jst
FROM read_csv(
  ['s3://xxx/cloudfront/webapp/2026/06/08/*/*.gz',
   's3://xxx/cloudfront/webapp/2026/06/09/*/*.gz',
   's3://xxx/cloudfront/webapp/2026/06/10/*/*.gz'],
  delim='\t', header=false,
  columns={
    'request_timestamp':'DOUBLE','c_ip':'VARCHAR','time_to_first_byte':'DOUBLE','sc_status':'INTEGER',
    'sc_bytes':'BIGINT','cs_method':'VARCHAR','cs_protocol':'VARCHAR','cs_host':'VARCHAR','cs_uri_stem':'VARCHAR',
    'cs_bytes':'BIGINT','time_taken':'DOUBLE','cs_protocol_version':'VARCHAR','c_ip_version':'VARCHAR',
    'cs_user_agent':'VARCHAR','cs_referer':'VARCHAR','cs_cookie':'VARCHAR','x_edge_result_type':'VARCHAR',
    'x_edge_response_result_type':'VARCHAR','x_edge_detailed_result_type':'VARCHAR'
  }
);

-- 時間帯別の件数・エラー・応答時間
SELECT date_trunc('hour', ts_jst) AS hour_jst,
       count(*) AS requests,
       count(*) FILTER (WHERE sc_status BETWEEN 400 AND 499) AS c4xx,
       count(*) FILTER (WHERE sc_status >= 500) AS c5xx,
       round(quantile_cont(time_taken, 0.95), 3) AS p95_sec,
       count(DISTINCT c_ip) AS unique_ips
FROM logs GROUP BY ALL ORDER BY hour_jst;

-- ステータス別
SELECT sc_status, count(*) AS cnt FROM logs GROUP BY ALL ORDER BY cnt DESC;

-- エッジの結果別
SELECT x_edge_result_type, count(*) AS cnt FROM logs GROUP BY ALL ORDER BY cnt DESC;
```

ここではS3に保存されたCloudFrontのリアルタイムログに対してクエリを掛けています。gzipで保存されていても、適宜自動的に展開しながら解析してくれるので便利です。

ちなみに、S3上のログを検索する目的であれば、Amazon Athenaという手段も存在します。DuckDBの場合はS3からローカルへ一度データを取得、展開する時間がかかるため、単発から数回程度のクエリなどであればAthenaのほうが速いかもしれません。

一方、一度ローカルへのロードさえ済めば、その後のクエリはDuckDBでも速くなります。ロードしたデータに対して何度もクエリを仕掛けながら調査をしたい際は、クエリ回数に応じて課金も発生するAthenaと比べてDuckDBのほうが気軽かもしれません。このあたりはユースケースや好みにもよると思いますが、AIエージェントは探索的にクエリを実行する傾向もあるので、DuckDBとの相性が良い場面も多いのではないかと思います。

:::message
この記事を公開する数時間前になって、Amazon Athena powerd by DuckDBが登場しました。これについては最後に触れます。
:::

また、Claude Codeを通すことにより、下図のようなビジュアライズを行うなど、その後の処理ににもそのまま繋げやすいというメリットもあります。

![](/images/duckdb_cf_claude_artifact.png)

## Sample 3: Claude Codeのセッションログを解析する

Claude Codeのセッションログは、 `~/.claude/projects/<workspace name>/<session ID>.jsonl` としてローカルに保存されていますが、これを解析するというのも面白い使い方の1つです。

ログには入出力のプロンプトだけではなく、質問やplanの却下、各種のエラー、どこから起動されたかといった様々なデータが記録されているので、使いようによってはプロンプトやハーネスの改善に活かすことができます。

![](/images/duckdb_cc_analysis.png)

## Claude CodeとDuckDBを活用するにあたって

以上のように、かなり多くの場面でDuckDBが活用できます。集計や解析処理にアドホックなスクリプトを使わせず、DuckDBを使わせることには以下の利点があると考えています。

* スクリプトの処理を頭から通してチェックするより、SQL文のほうが短く収まる傾向も強く、レビューしやすい
* ツールが集約されているので、データ形式によって手段を使い分ける必要がない
* ワンバイナリで実行でき、依存するものが最小限で済む

Claude CodeにDuckDBを使わせる方法ですが、ローカルにインストールした上で「DuckDBを使って集計して」と言えば、だいたいは上手いことやってくれます。私は使ったことがないのですが、公式のskillを使うのも手かもしれません。

https://github.com/duckdb/duckdb-skills

::::message
なお、汎用言語ではないため油断しそうになりますが、DuckDBでもクリティカルな処理は可能です。

* `duckdb -c ".shell cat .env"` といった書式でのシェルコマンド実行
* 機微情報を記述したファイルが読まれてしまうケース
* `COPY` コマンドなどでのファイル上書きやS3へのアップロード処理

利用にあたってはAuto modeを避けるか、Auto modeを使うにしてもPreToolUseでガード処理を挟んだり、Auto modeのチューニングをしたりすると安全性が高まります。

:::details PreToolUseスクリプトのサンプル（あくまでサンプルです）
```python
#!/usr/bin/env python3
"""PreToolUse(Bash): duckdb の使い方を「-c にSQLを1つ渡す」形だけに絞る。

止める(deny): ドットコマンド / -c 以外でのSQLの渡し方 / 許可していない拡張機能 /
              認証情報ファイル・環境変数の読み取り
確認する(ask): 書き出し(COPY TO 等) / 外部への接続設定(CREATE SECRET, ATTACH) / 解釈できない形
"""
import json
import os
import re
import shlex
import sys

FLAGS = {
    "-no-agent", "-agent", "-csv", "-json", "-jsonlines", "-markdown", "-box", "-table",
    "-line", "-list", "-column", "-ascii", "-html", "-quote", "-header", "-noheader",
    "-readonly", "-bail", "-batch", "-echo", "-no-init", "-no-stdin", "-safe",
    "-dark-mode", "-light-mode",
}
FLAGS_WITH_VALUE = {"-nullvalue", "-separator", "-newline"}
INFO_ONLY = {"-version", "-help", "-h"}
SQL_OPTS = {"-c", "-s"}
ALLOWED_EXTENSIONS = {"httpfs", "aws", "json", "parquet", "icu", "excel", "iceberg", "sqlite"}

DENY_SQL = [
    (r"\binstall\b[^;]*\bfrom\b", "拡張機能の入手元の指定（FROM community など）"),
    (r"\bset\s+(?:global\s+|session\s+)?(?:allow_community_extensions|allow_unsigned_extensions|"
     r"custom_extension_repository|autoinstall_extension_repository|extension_directory)\b",
     "拡張機能の制限を変える設定"),
    (r"\bgetenv\s*\(", "環境変数の読み取り（getenv）"),
    (r"\.aws\b|\.ssh\b|\.gnupg\b|\.netrc\b|id_rsa|id_ed25519|stored_secrets", "認証情報の置き場所へのアクセス"),
    (r"\.env(?:\.[\w-]+)?['\"]|\.(?:pem|key)['\"]", "鍵・環境変数ファイルの読み取り"),
]
ASK_SQL = [
    (r"\$\(|\$\{|\$[a-z_]\w*(?!\w|\$)|`", "SQLに変数やコマンド置換が含まれていて、中身を検査できません"),
    (r"\bcopy\b[^;]*\bto\b", "ファイルや外部への書き出し（COPY ... TO）"),
    (r"\bexport\s+database\b", "データベースの書き出し（EXPORT DATABASE）"),
    (r"\battach\b", "別のデータベースへの接続（ATTACH）"),
    (r"\bcreate\s+(?:or\s+replace\s+)?(?:persistent\s+|temporary\s+)?secret\b", "外部への認証設定（CREATE SECRET）"),
]
WRAPPERS = {"time", "env", "command", "exec", "nohup", "xargs", "sudo"}
SHELLS = {"sh", "bash", "zsh", "eval", "xargs"}


def deny(reason):
    print(f"duckdb-guard: {reason}。duckdb は `duckdb [出力形式] -c \"SQL\"` の形で使ってください。", file=sys.stderr)
    sys.exit(2)


def ask(reason):
    print(json.dumps({"hookSpecificOutput": {
        "hookEventName": "PreToolUse",
        "permissionDecision": "ask",
        "permissionDecisionReason": f"duckdb-guard: {reason}",
    }}, ensure_ascii=False))
    sys.exit(0)


def check_sql(sql, asks):
    if sql.lstrip().startswith("."):
        deny("ドットコマンド（.shell など）は使えません")
    low = sql.lower()
    for pat, why in DENY_SQL:
        if re.search(pat, low):
            deny(f"{why}は使えません")
    for m in re.finditer(r"\b(?:install|load)\s+['\"]?([\w./:-]+)", low):
        if m.group(1) not in ALLOWED_EXTENSIONS:
            deny(f"拡張機能 {m.group(1)} は許可していません")
    for pat, why in ASK_SQL:
        if re.search(pat, low):
            asks.append(why)


def check_invocation(args, asks):
    sqls, positionals, info = [], [], False
    i = 0
    while i < len(args):
        a = args[i]
        if a in SQL_OPTS:
            if i + 1 >= len(args):
                deny(f"{a} の後ろにSQLがありません")
            sqls.append(args[i + 1])
            i += 2
        elif a in FLAGS_WITH_VALUE:
            i += 2
        elif a in FLAGS:
            i += 1
        elif a in INFO_ONLY:
            info = True
            i += 1
        elif a.startswith("-"):
            deny(f"オプション {a} は許可していません")
        else:
            positionals.append(a)
            i += 1
    if len(positionals) > 1:
        deny("SQLは -c で渡してください（位置引数では渡せません）")
    if not sqls and not info:
        deny("-c がありません（標準入力やファイルからのSQLは実行できません）")
    for s in sqls:
        check_sql(s, asks)


def main():
    try:
        cmd = json.load(sys.stdin).get("tool_input", {}).get("command", "")
    except Exception:
        sys.exit(0)
    if not re.search(r"(?<![\w.-])duckdb(?![\w.-])", cmd):
        sys.exit(0)

    try:
        lex = shlex.shlex(cmd.replace("$'", "'"), posix=True, punctuation_chars=True)
        lex.whitespace_split = True
        tokens = list(lex)
    except ValueError:
        ask("コマンドを解釈できませんでした")

    segments, cur = [], []
    for t in tokens:
        if t and all(c in "();<>|&" for c in t):
            if t in ("<", "<<", "<<<") and cur and os.path.basename(cur[0]) == "duckdb":
                deny("標準入力からのSQLは実行できません")
            if t.startswith(">") or t.startswith("<"):
                cur.append(t)
                continue
            segments.append(cur)
            cur = []
        else:
            cur.append(t)
    segments.append(cur)

    asks = []
    for seg in segments:
        words, skip = [], False
        for t in seg:
            if skip:
                skip = False
            elif t and all(c in "<>&" for c in t):
                skip = True
            else:
                words.append(t)
        while words and (re.fullmatch(r"[A-Za-z_]\w*=.*", words[0]) or words[0] in WRAPPERS):
            if words[0] in SHELLS:
                break
            words = words[1:]
        if not words:
            continue
        head = os.path.basename(words[0])
        if head == "duckdb":
            check_invocation(words[1:], asks)
        elif head in SHELLS and any(re.search(r"(?<![\w.-])duckdb(?![\w.-])", w) for w in words[1:]):
            ask("シェル経由の duckdb 実行は中身を検査できません")
        elif any(re.search(r"\$\([^)]*duckdb|`[^`]*duckdb", w) for w in words):
            ask("コマンド置換の中の duckdb 実行は検査できません")

    if asks:
        ask("、".join(dict.fromkeys(asks)))
    sys.exit(0)


if __name__ == "__main__":
    main()
```
:::
::::


## Appendix: Amazon Athena powered by DuckDBを試す

……という記事を書き終えて12/1の夜は眠りについたのですが、朝起きてre:Inventの新着情報を見ているとAmazon Athena powered by DuckDBが登場していました。。。

https://aws.amazon.com/jp/about-aws/whats-new/2026/12/amazon-athena-now-powered-by-duckdb/

クエリエンジンとしてDuckDBが組み込まれ、クエリの記法としてもDuckDB SQLが使えるようになり、従来より高速かつ安価になったとされています。このほかRedshiftなどでもDuckDBが採用予定とのことで、DuckDBの開発元であるDuck LabsがAWSに買収されたことを契機に、AWSへの組み込みが進み始めたようです。

せっかくなので少しだけ試してみたのですが、今回の記事に登場したような「小さなgzipが大量にバケット内にあるケース」では、速度面の効果は見られませんでした。約4万ファイル、約20万行に対するクエリで検証しています。

| ツール | 1回目 | 2回目 |
| --- | --- | --- |
| Athena engine version 3 | 約4.2秒 | 約4.2秒 |
| Athena powered by DuckDB | 約124秒 | 約85秒 |
| ローカルDuckDB | 約162秒 | 約0.04秒 |

記事のなかで触れたように、ローカルDuckDBの場合は、一度データのロードさえ終えれば2回目以降のクエリは高速に実行されるため、2回目においてはローカルDuckDBがAthena envine version 3よりも非常に速くなっています。

一方でAthena powered by DuckDBでは、同様の高速化は見られませんでした。AthenaのDuckDBでは、個々のクエリごとに実行環境が独立しており、2回目の実行時に再度S3からファイルを読み直しているためと考えられます。ただ、ある程度は2回目のほうが速くなってはいるので、何かしらキャッシュのような仕組みがあるのかもしれません。

発表によれば、大きなデータセットにおいてはDuckDB版Athenaが従来比で最大2倍高速化するとされており、今回のように小さなファイルが多量にあるケースにはマッチしなかったと思われます。逆に大きなデータセットの場合にはローカルへの展開が大変になるので、DuckDB版Athenaが有力な選択肢にもなりそうです。

なお、DuckDB版Athenaは従来版Athenaと比べていくつか差異もあるため、利用には注意も必要です。

* 料金はスキャン対象の容量ではなく、DPU数×実行時間になりました
* パーティション射影が使えないなど、一部従来のAthenaの機能に対応していない部分があります



