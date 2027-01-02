# 算法：0/1 背包，动态规划经典题

```python
def knapsack(weights, values, capacity):
    dp = [0] * (capacity + 1)
    for w, v in zip(weights, values):
        for c in range(capacity, w - 1, -1):  # 倒序遍历容量
            dp[c] = max(dp[c], dp[c - w] + v)
    return dp[capacity]

print(knapsack([2, 3, 4], [3, 4, 5], 5))  # 7，选前两件
```

- dp[c] = 容量 c 时的最大价值；每件物品选或不选。
- 一维数组必须倒序遍历容量，否则同一件物品会被重复选（那就成了完全背包）。
- 完全背包（每件无限件）则正序遍历。
