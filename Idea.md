The idea behind QuerySniper comes from a simple fact, considering two tables, _user_ and _company_:

```sql
SELECT * FROM company WHERE id IN (SELECT company_id FROM user WHERE id = 1)
```

gives the same result as:

```sql
SELECT company.* FROM company, user WHERE user.id = 1 AND company.id = user.company_id
```

Of course, _inside_ the SQL system, things are different, but the resulting data is the same (same row, same content). I wanted to have a tool able to "split" the first version, and store partials results while walking in the request. Then show them with their relations in a cool graphic.

On the other hand, most of times, when dealing with database manager (phpmyadmin to name the most famous), they're not so great when you need to spy inside relationship to find the problem as they show everything "per table" most of times. This can be a good additional tool for that.