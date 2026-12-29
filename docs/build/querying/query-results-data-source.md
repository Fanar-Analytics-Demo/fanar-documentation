---
title: "Querying Existing Query Results"
sidebar_position: 2
---

The **Query Results Data Source** (QRDS) lets you run queries against results from your other Data Sources. Use it to join data from multiple databases or perform post-processing. These queries run in [DuckDB](https://duckdb.org), an analytical database built into Fanar, so there is nothing to install.

DuckDB reads only the columns a query needs, so aggregating millions of rows is fast. Returning millions of rows is not: they all have to fit in Fanar's memory, so filter or aggregate large results.

### Setup

You can enable **Query Results** under the `Data Source` tab of the settings menu. Setup is easy: just provide a name for the source.

![](/img/docs/gitbook/query-results-setup.png)

This is the name that will appear in the source dropdown on the left of the query editor. The data source is called **Query Results** in the below screenshot.

![](/img/docs/gitbook/query-results-example.png)

:::info
Most organizations only require **one** Query Results data source.
:::


### Querying

The QRDS accepts [DuckDB SQL](https://duckdb.org/docs/stable/sql/introduction):

```
SELECT
	a.name,
	b.count
FROM query_123 AS a
JOIN query_456 AS b
  		ON a.id = b.id
```

Your other queries are like "tables" to the QRDS. Each one is aliased as `query_` followed by its `query_id` which you can see in the URL bar of your browser from the query editor. For example, a query at `/queries/49588` has the alias `query_49588`.

:::warning
The query alias like `query_49588` _must_ appear on the same line as its associated `FROM` or `JOIN` keyword.
:::


A query can only read the results of your other queries. DuckDB features that read files, attach databases or load extensions are turned off.

### Column Names

Some column names change so that you can use them in SQL:

- Spaces, dots, colons and double quotes become underscores: `order date` becomes `order_date`.
- DuckDB ignores upper and lower case. If two columns end up with the same name, the second gets a number: `id` and `ID` become `id` and `ID_1`.

### Column Types

DuckDB detects each column's type from all of its values, with two exceptions:

- A column your data source reports as a date or datetime stays one.
- A column that mixes numbers and text becomes text.

Text in which every value looks like a date, such as `2024-01-15`, becomes a date. To choose the type yourself, convert the column with `::`:

```sql
SELECT
	created_at::date AS day,
	try_cast(amount AS double) AS amount
FROM query_123
WHERE created_at::text LIKE '2024%'
```

`try_cast` returns `NULL` for values it can't convert, where `::` fails the query.

Nested values keep their structure. If `address` holds `{"city": "Berlin"}` and `tags` holds a list, use `address.city` and `tags[1]`. Lists start at 1.

### Updating Queries Written for SQLite

Fanar used SQLite for these queries before it moved to DuckDB. DuckDB is stricter, so some older queries need a change:

| SQLite | DuckDB |
|---|---|
| `date('now')` | `current_date` |
| `datetime('now')` | `now()` |
| `julianday(b) - julianday(a)` | `date_diff('day', a, b)` |
| `WHERE name = "Ada"` | `WHERE name = 'Ada'` |
| `substr(created_at, 1, 7)` on a date | `strftime(created_at, '%Y-%m')` |
| `created_at LIKE '2024%'` on a date | `year(created_at) = 2024` |
| `sum(amount)` on numbers mixed with text | `sum(try_cast(amount AS double))` |

Every selected column must also be in `GROUP BY` or inside an aggregate such as `max()`.

:::warning
Dividing whole numbers now keeps the decimals: `5 / 2` returns `2.5`, where SQLite returned `2`. These queries still run, so check any that divide. Use `5 // 2` for whole-number division.
:::

### Cached Query Results

When you query the **Query Results Data Source**, Fanar executes the underlying queries first. This guarantees recent results in case you [schedule a QRDS query](/build/querying/scheduling-a-query). You can speed up QRDS queries by using `cached_query_` for your query aliases instead of `query_`. This tells Fanar to use the cached results from the most recent execution of a given query. This improves performance by using older data. You can mix both syntaxes in the same query too:

```
SELECT
	a.name,
	b.count
FROM cached_query_123 AS a
JOIN query_456 AS b
  		ON a.id = b.id
```

### Query Results Permissions

Access to the **Query Results Data Source** is governed by the groups it's associated with [like any other Data Source](/administer/users/permissions-groups). But Fanar will also check if a user has permission to execute queries on the Data Sources the original queries use.

As an example, a user with access to the QRDS cannot execute `SELECT * FROM query_123` if query `123` uses a data source to which that user does not have access. They will see the most recently cached QRDS query result from the query screen in Fanar. But they will not be able to execute the query again.

### Using Query Parameters

You can now use query parameters with the Query Results Data Source.  
Use the following syntax to reference a parameterized query:  
`param_query_<query_id>_{<URL ENCODED KEY=VALUE PARAMETER STRING>}`  

For example, suppose the original query (ID: 123) is:  
```
SELECT
	name
FROM users
WHERE id = {{id}}
```  

You can pass parameters in your Query Results query like this:  
```
SELECT
	a.name
FROM param_query_123_{id=1} AS a
```
