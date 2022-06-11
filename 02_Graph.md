# DFS

AtCoderによくある入力
```
N = nextInt()
var G [][]int
for i := 1; i <= N-1; i++ {
	a := nextInt()
	b := nextInt()
	G[a] = append(G[a], b) //隣接nodeの情報を持つ
	G[b] = append(G[b], a) // 無向グラフ.有向グラフの時はこの行をコメントアウト
}
```