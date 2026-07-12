# data-platform-study

データ基盤の学習のため、複数のリポジトリをサブモジュールとして統括するリポジトリです。

## サブモジュール構成

- [`dbt-study`](https://github.com/eiryplus/dbt-study) : Python 3.13 + Poetry + PostgreSQL を Docker 上で動かす dbt 学習用環境
- [`airflow-study`](https://github.com/eiryplus/airflow-study) : Airflow 学習用環境

## セットアップ

サブモジュールを含めてクローンする場合:

```sh
git clone --recurse-submodules git@github.com:eiryplus/data-platform-study.git
```

既にクローン済みの場合はサブモジュールを取得:

```sh
git submodule update --init --recursive
```
