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
### 行きがけ順・帰りがけ順　
dfs()がコールされたタイミングでカウントするのが行きがけ順
dfs()の処理が終了するタイミングでカウントするのが帰りがけ順
### 強連結成分分解
1. DFSして<strong>帰りがけ順<strong>にタイムスタンプを更新する
2. グラフの辺を反転させるグラフを作る
3. タイムスタンプが大きい順番にまたDFSし、そのDFSで探索できた範囲が1つのグループ

### トポロジカルソート


## BFS
```
    dist := make([]int, n)
    var que []int

    // 初期条件 (頂点 0 を初期ノードとする)
    dist[0] = 0;
    que = append(que, 0) // 0 を橙色頂点にする

    // BFS 開始 (キューが空になるまで探索を行う)
    for len(que) == 0 {
        v := que[0] 
        que = que[1:] // キューから先頭頂点を取り出す

        // v から辿れる頂点をすべて調べる
        for _, nv := range G[v] {
            if dist[nv] != -1 {
                 continue // すでに発見済みの頂点は探索しない
            }

            // 新たな白色頂点 nv について距離情報を更新してキューに追加する
            dist[nv] = dist[v] + 1
            que = append(que, nv)
        }
    }
```