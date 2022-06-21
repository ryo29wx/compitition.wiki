# Template
```
// 最大化問題
// 戻り値のboolは使わなくて良い
func chmax(a *int, b int) bool {
	if *a < b {
		*a = b
		return true
	}
	return false
}

// 最小化問題
func chmin(a *int, b int) bool {
　　　　　　　　　　　　　　　　　if *a > b {
		*a = b
		return true
	}
	return false

```

## Explanatory Article
- [動的計画法超入門](https://qiita.com/drken/items/dc53c683d6de8aeacf5a)
- 

## AtCoder 
- [Educational DP Contest](https://atcoder.jp/contests/dp/tasks)

## AOJ
- [ALDS_10](https://onlinejudge.u-aizu.ac.jp/courses/lesson/1/ALDS1/10)
- [DPL](https://onlinejudge.u-aizu.ac.jp/courses/library/7/DPL/1)