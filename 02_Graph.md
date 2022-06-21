# Template

## AtCoderによくある入力の処理
隣接リスト形式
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

## DFS
```
func main() {
    // graphを作成
    visited初期化
　　　　　　　　dfs(G, visited, 0) //0から探索
}

func dfs(G *[][]int, visited *[]int, v int) {
    visited[v] = true; // v を訪問済にする

    // v から行ける各頂点 next_v について
    for _, nextV := range G[v] { 
        if visited[nextV] {
             continue // nextV が探索済だったらスルー
        }
        dfs(G, visited, nextV); // 再帰的に探索
    }
}
```
