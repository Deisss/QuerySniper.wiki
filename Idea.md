The idea behind QuerySniper comes from a simple fact, considering two tables, user and company:

```sql
SELECT * FROM company WHERE id IN (SELECT company_id FROM user WHERE id = 1)
```

gives the same result as:

```sql
SELECT company.* FROM company, user WHERE user.id = 1 AND company.id = user.company_id
```

Of course, "inside" the SQL system, things are different, but the result are the same. The idea was to get a tool able to "split" the first version, and store partials results. Then we simply show them to use.

On the other hand, most of times, when dealing with database manager (phpmyadmin to name the most famous), they're not so great when you need to spy inside relationship to find the problem. This can be a good additional tool for that.