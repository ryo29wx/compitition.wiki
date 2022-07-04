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
本質的にはstackを使用しますが、再帰関数で実装します。
探索ずみの頂点を表現する[]visitedも使用します。
<details>
<summary>DFS</summary>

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
</details>

#### 行きがけ順・帰りがけ順　
- dfs()がコールされたタイミングでカウントするのが行きがけ順
- dfs()の処理が終了するタイミングでカウントするのが帰りがけ順
<details>
<summary>行きがけ順</summary>

```
func main() {
    // graphを作成
    visited初期化
    lastOrder := make([]int, n)
　　　　　　　　dfs(G, visited, 0, &lastOrder, &lastV) //0から探索
}

func dfs(G *[][]int, visited *[]int, v int, lastOrder *[]int, lastV *int) {
    visited[v] = true; // v を訪問済にする

    // v から行ける各頂点 next_v について
    for _, nextV := range G[v] { 
        if visited[nextV] {
             continue // nextV が探索済だったらスルー
        }
        dfs(G, visited, nextV); // 再帰的に探索
    }

    (*lastOrder)[v] = (*lastV)++ //dfsでの探索を終了する前にカウントを足す
}
```
</details>

#### タイムスタンプ
行きがけ順・帰りがけ順の概念を統一します。 <br>
firstOrder[v] = ptr++ <br>
lastOrder[v] = ptr++

#### 強連結成分分解
1. DFSして<strong>帰りがけ順</strong>にタイムスタンプを更新する
2. グラフの辺を反転させるグラフを作る
3. タイムスタンプが大きい順番にまたDFSし、そのDFSで探索できた範囲が1つのグループ

#### トポロジカルソート
1. DFSして<strong>帰りがけ順</strong>にタイムスタンプを更新し、帰りがけ順にノードをマークしていく
2. 1でマークしたノードを反転させる
3. 先頭から出力する

#### 二部グラフ
#### 木DP
#### 木の直径


## BFS
中身はキューと探索までのノードまでどれくらいで到達できるかを表す[]distで実装します。
<details>
<summary>BFS</summary>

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
</details>

## 単一頂点最短経路
#### ダイクストラ法
PriorityQueue(優先度付きキュー)を使用して解きます。<br>
PriorityQueueはヒープを用いて実現するのでこちら参照。

## 全頂点探索
#### ワーシャルフロイド法
DPを使って解きます。

## 最小全域木
#### クラスカル法
𝑂(|𝐸|log|𝑉|) <br>
貪欲法+閉路の検出で解きます。流れは以下です。
1. 辺情報を格納したグラフを作る(隣接リスト形式ではない)
2. コストが低い順にソートする
3. 閉路ができないように、コストが低い順に辺を取り出す。

この閉路ができてるかどうかの判定にUnionFindを使います。
1. 辺がもつ頂点i,jがあったとき、すでにiとjがUnionFindで同じ集合(木)に属していたらi,jはすでに辺で結ばれています。
2. なので、i,jを頂点にもつ辺をここに追加すると閉路ができます。
3. つまり、辺を追加した後にunite()をし、辺の追加前にi,jに対してsame()を実行すればよいです。


