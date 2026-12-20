### Hi there 👋 — I'm Steven Zhao

Independent developer & DevOps engineer focused on **data engineering**. I build and maintain open source tools that move data across RDBMS, NoSQL, and big data systems — most notably [**Addax**](https://github.com/wgzhao/Addax), a widely used ETL tool that started as a fork of Alibaba DataX, and [**hdfs**](https://github.com/wgzhao/hdfs), a native Go client for HDFS.

[![GitHub followers](https://img.shields.io/github/followers/wgzhao?style=social&label=Follow)](https://github.com/wgzhao)
[![X / Twitter](https://img.shields.io/badge/@01mlsx-000000?style=social&logo=x&logoColor=black&label=X)](https://x.com/01mlsx)

## 🔥 Featured Projects

**Addax** — a fast, versatile ETL tool connecting 30+ databases and data sources, engineered for reliable bulk data transfer and easy plugin extension.

[![Stars](https://img.shields.io/github/stars/wgzhao/Addax?style=flat-square&color=orange&label=stars)](https://github.com/wgzhao/Addax/stargazers)
[![Forks](https://img.shields.io/github/forks/wgzhao/Addax?style=flat-square&color=blue&label=forks)](https://github.com/wgzhao/Addax/forks)
[![Release](https://img.shields.io/github/v/release/wgzhao/Addax?style=flat-square&color=green&label=latest)](https://github.com/wgzhao/Addax/releases)
[![License](https://img.shields.io/github/license/wgzhao/Addax?style=flat-square&color=blue)](https://github.com/wgzhao/Addax/blob/master/LICENSE)

- Reader/Writer plugin architecture: add a new data source without touching the core engine
- Rich RDBMS support (MySQL, PostgreSQL, Oracle, SQL Server, ClickHouse, ...) plus NoSQL and big data sources (HBase, MongoDB, Kafka, HDFS, ...)
- Optimized for large-scale batch jobs: stable, observable, actively maintained

**hdfs** — a native Go client for HDFS. It talks to the NameNode directly over the protobuf RPC API, so you get HDFS access from a single static Go binary — in code or from the shell — with no JVM or Hadoop install.

[![Stars](https://img.shields.io/github/stars/wgzhao/hdfs?style=flat-square&color=orange&label=stars)](https://github.com/wgzhao/hdfs/stargazers)
[![Forks](https://img.shields.io/github/forks/wgzhao/hdfs?style=flat-square&color=blue&label=forks)](https://github.com/wgzhao/hdfs/forks)
[![Release](https://img.shields.io/github/v/release/wgzhao/hdfs?style=flat-square&color=green&label=latest)](https://github.com/wgzhao/hdfs/releases)
[![License](https://img.shields.io/github/license/wgzhao/hdfs?style=flat-square&color=blue)](https://github.com/wgzhao/hdfs/blob/master/LICENSE)

- Idiomatic Go API that mirrors the standard library's `os` package, implementing `os.FileInfo` and `os.PathError`
- Ships an `hdfs` CLI with familiar Unix verbs: `ls`, `cat`, `get`, `put`, `du`, `df`, `find`, `stat`, `chmod`, `setrep`, and more
- Originally created by [Colin Marc](https://github.com/colinmarc); the canonical repo now lives here, carrying ~1.4k stars and 360+ forks

## 🧰 What I Work With

Java, Python, and Go day-to-day, with Vue for the occasional web frontend, running on Kubernetes and friends.

<img src="https://skillicons.dev/icons?i=java,python,go,vue,js,spring,kubernetes,docker,mysql,postgres,kafka,hbase,linux,git" alt="tech stack icons"/>

## 📦 More Projects

- [**addax-admin**](https://github.com/wgzhao/addax-admin) — enterprise T+1 ODS console for Addax: collection definitions, scheduling, backfill, reconciliation, alerting and audit (Vue 3 + Spring Boot) ![](https://img.shields.io/github/stars/wgzhao/addax-admin?label=&style=social)
- [**hive-go**](https://github.com/wgzhao/hive-go) — pure-Go HiveServer2 client and CLI: query Apache Hive from a single static binary, no JVM, Hadoop client libraries or CGO ![](https://img.shields.io/github/stars/wgzhao/hive-go?label=&style=social)
- [**mongo-go**](https://github.com/wgzhao/mongo-go) — pure-Go, zero-CGO MongoDB shell: single-binary alternative to Node.js `mongosh`, with a built-in SQL-like query engine ![](https://img.shields.io/github/stars/wgzhao/mongo-go?label=&style=social)
- [**lingbox**](https://github.com/wgzhao/lingbox) — a Go CLI toolbox (玲珑盒) with 30+ everyday dev tools: encoding, QR codes, JWT/TOTP, JSON/YAML/CSV conversion, DBF reader, IP geolocation and more — installable via Homebrew ![](https://img.shields.io/github/stars/wgzhao/lingbox?label=&style=social)
- [**easybase**](https://github.com/wgzhao/easybase) — developer-friendly Python library for Apache HBase, with time-range scans and Pandas support ![](https://img.shields.io/github/stars/wgzhao/easybase?label=&style=social)
- [**trino-event-logger**](https://github.com/wgzhao/trino-event-logger) — Trino query audit plugin that persists every query statement and its metadata ![](https://img.shields.io/github/stars/wgzhao/trino-event-logger?label=&style=social)
- [**presto-clickhouse**](https://github.com/wgzhao/presto-clickhouse) — ClickHouse connector for both PrestoSQL and Trino (archived) ![](https://img.shields.io/github/stars/wgzhao/presto-clickhouse?label=&style=social)

## 📈 Stats

![wgzhao's GitHub stats](https://stats.justsong.cn/api/github?username=wgzhao)

## 📬 Let's Connect

I read every issue on my repos — if Addax or any tool here helps you (or breaks for you), open a GitHub issue or drop me a line on [X / Twitter](https://x.com/01mlsx). Collaboration on data engineering and ETL tooling is always welcome.
