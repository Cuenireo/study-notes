# SQL：EXISTS，判断"有没有"

```sql
-- 有订单的用户
SELECT * FROM users u
WHERE EXISTS (SELECT 1 FROM orders o WHERE o.user_id = u.id);

-- 从没下过单的用户
SELECT * FROM users u
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.user_id = u.id);
```

- EXISTS 找到一行就停，不关心子查询返回什么，所以惯例写 SELECT 1。
- 和 IN 的区别：IN 要把子查询结果集全部算出来，EXISTS 逐行短路。
- NOT EXISTS 没有 NOT IN 遇到 NULL 全军覆没的坑，更安全。
