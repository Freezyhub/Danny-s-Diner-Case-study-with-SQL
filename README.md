# Danny's Diner: SQL case study

A small practice dataset for answering restaurant sales and loyalty questions using MySQL 8. This is a solution to a learning case study, not an analysis of a real client business.

## Questions and methods

- Customer spend and visits: aggregation, joins and distinct days.
- First and most popular purchases: common table expressions (CTEs) and `DENSE_RANK()`; multiple first-day items are preserved.
- Membership: before/after join date, total items and spending, and loyalty-point multipliers.

## Run safely

**Use a disposable MySQL instance.** The SQL script drops and recreates the `dannys_diner` database; don't run it against existing work.

```bash
mysql -u root -p < "dinny's diner case study.sql"
```

The script creates and loads its own sample tables. It uses MySQL 8 window functions.

The [original report](Dannys%20diner%20report.pdf) is included. It predates some query clean-ups; regenerate its results from the current script before quoting any changed figures.

## QA notes

Queries preserve full grouping keys for strict MySQL GROUP BY mode. Join-day purchases count as purchases on or after membership. Where multiple orders occur on one day, the dataset has no time or order identifier to establish which was first, so ties are returned rather than invented.

Part of my [portfolio](https://freezyhub.github.io/projects.html). For a larger original SQL project, see [FreezyStore](https://github.com/Freezyhub/Bookstore-database-using-Sql).
