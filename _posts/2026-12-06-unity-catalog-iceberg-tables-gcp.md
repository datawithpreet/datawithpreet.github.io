---
layout: daily-post
title: "Your Unity Catalog tables are not locked to Databricks"
description: "Plain open source Spark on Dataproc reads and writes a Unity Catalog Iceberg table through the Iceberg REST API, with no Databricks jars on the cluster."
date: 2026-12-06
categories: [daily, databricks]
source_url: "https://www.databricks.com/blog/how-read-unity-catalog-iceberg-tables-gcp"
source_title: "How to read Unity Catalog Iceberg tables on GCP"
---

Your Unity Catalog tables are not locked to Databricks.

Databricks showed open source Spark on Google Cloud Dataproc reading and writing a Unity Catalog Iceberg table. No Databricks jar on the cluster.

The reason it works is simple. The table is standard Apache Iceberg metadata plus Parquet files, sitting in your own GCS bucket.

Unity Catalog exposes it through the Iceberg REST Catalog spec. Spark connects with stock Iceberg artifacts. Unity Catalog vends a GCS credential per table load, so Dataproc needs no keys for the bucket.

There is a second path, and it comes with a warning.

You can register the metadata.json into a Hive metastore. But it pins one metadata file, so it goes stale after any Databricks write. Write through it and the two catalogs diverge. Treat it as a read-only demo. Writes go through the REST API.

I run into this in healthcare constantly. Data lands in one platform, another team needs it elsewhere, and suddenly you are copying tables. One table every engine sees the same way is worth more than another connector.

One limit: external engines cannot run table maintenance like snapshot expiry through the REST path. That stays a Databricks-side job.

Have you ever had to move a table off a platform just to use it somewhere else? What broke first?
