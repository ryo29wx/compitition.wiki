# アルゴリズム
## 1. 全探索
これが参考になりました([全探索](https://qiita.com/e869120/items/25cb52ba47be0fd418d6#2-%E3%81%99%E3%81%B9%E3%81%A6%E3%81%AE%E5%9F%BA%E6%9C%AC%E5%85%A8%E6%8E%A2%E7%B4%A2))

Go
```
for i:=0; i<N; i++ {
    //なんか処理
}
```
```
var slice []int
for _, v := range slice {
    // vに対してなんか処理
}
```

## 2. 二分探索

## 3. DFS(深さ優先探索)
再帰関数を使って探索する。木構造で考えると、まず最初に一番深いところまで潜ってから一番深いnodeに対して探索をする。
### 3.1. グラフの典型的な入力
```
var (
	N       int
	x       int
	Seen    [200000]bool
	Counter [200000]int
	G       [200000][]int //vector<vector<int>>
)

func main() {
	sc.Split(bufio.ScanWords)
	N = nextInt()
	Q := nextInt()
	for i := 1; i <= N-1; i++ {
		a := nextInt()
		b := nextInt()
		G[a] = append(G[a], b) //隣接nodeの情報を持つ
		// G[b] = append(G[b], a) // 今回は子ノードしか探索できない有向グラフ
	}
```

### 3.2. DFS
探索したかどうかをメモするSeen[]を作成しておく
```
func dfs(v int) {
	Seen[v] = true
	Counter[v] = Counter[v] + x
	for _, nextV := range G[v] {
		fmt.Printf("nextV is %v\n", nextV)
		if Seen[nextV] == true {
			continue
		}
		dfs(nextV)
	}
}
```

### 3.3. 条件付きの数列を作る
オーダーを送る
```
func dfs(v int, order ) {
	Seen[v] = true
	Counter[v] = Counter[v] + x
	for _, nextV := range G[v] {
		fmt.Printf("nextV is %v\n", nextV)
		if Seen[nextV] == true {
			continue
		}
		dfs(nextV)
	}
}
```

### 3.4. トポロジカルソート
```
var (
	N  int
	seen [10]bool
	order []int
	G  [10][]int
)

func main() {
	sc.Split(bufio.ScanWords)
	N = nextInt()
	M := nextInt()
	for i := 1; i <= M; i++ {
		a := nextInt()
		b := nextInt()
		G[a] = append(G[a], b) //隣接nodeの情報を持つ
		// G[b] = append(G[b], a) // 今回は子ノードしか探索できない有向グラフ
	}

	for v:=0;v<N;v++ {
		if seen[v] {
			continue
		}
		rec(v)
	}

	fmt.Println(order)

}

func rec(v int ) {
	seen[v] = true
	for _, next := range G[v] {
	        if seen[next] {
			continue
		}
		rec(next)
	}
	order = append(order, v)
	
}
```

#### 参考
- [再帰関数を用いた全探索](https://qiita.com/e869120/items/25cb52ba47be0fd418d6#3-3-%E5%86%8D%E5%B8%B0%E9%96%A2%E6%95%B0%E3%82%92%E7%94%A8%E3%81%84%E3%81%9F%E5%85%A8%E6%8E%A2%E7%B4%A2) 
- 条件つき数列を作る時

## 4. BFS(幅優先探索)
キューを使用します
- https://qiita.com/drken/items/996d80bcae64649a6580
- https://qiita.com/drken/items/6a95b57d2e374a3d3292#4-2-%E3%82%B0%E3%83%A9%E3%83%95%E4%B8%8A%E3%81%AE%E6%8E%A2%E7%B4%A2
- キューに入れた時点で訪問予定を表す
```
func getdist(start int) {
	//BFS
	for i := 1; i <= N; i++ {
		Dist[i] = Inf
	}

	var q []int
	q = append(q, start)
	Dist[start] = 0

	for len(q) != 0 {
		pos := q[0]
		q = q[1:]
		for _, to := range G[pos] {
			if Dist[to] == Inf {
				Dist[to] = Dist[pos] + 1
				q = append(q, to)
			}
		}
	}
}
```
### 4.2. 使える問題
- 最短経路を調べる問題
上記
- 連結成分の個数
- 二部グラフ判定
- トポロジカルソート

## 5. ダイクストラ法
グラフの辺に重みがある場合の最短経路探索。
BFSと同じ発想でpriorityQueueに積みます。
- https://qiita.com/ageprocpp/items/cdf67e828e1b09316f6e#%E3%83%80%E3%82%A4%E3%82%AF%E3%82%B9%E3%83%88%E3%83%A9%E6%B3%95

## 6. 動的計画法
DP配列を更新していく。 DP配列(テーブル)の決め方が大事
```
for i := 1; i < N; i++ {
	chmin(&dp[i], dp[i-1]+int(math.Abs(float64(H[i]-H[i-1]))))
	if i > 1 {
		chmin(&dp[i], dp[i-2]+int(math.Abs(float64(H[i]-H[i-2]))))
	}
}
```
### 6.1. ナップザック問題

## 7. ワーシャルフロイド法
グラフの最短経路探索の手法の１つ。 ダイクストラが単一頂点からの探索なのに対して、全頂点からの探索を行う。

## 8. クラスカル法
最小全域木の問題で有効な手法。  やってること自体は貪欲法です。

## 12. 累積和
予め数列の和を計算しておいて、区間計算を早くする。
```
func main() {
        n := nextInt()
        var slice []int
        var c []int

        c = append(c, 0)
	for i := 1; i <= n; i++ {
		tmp := nextInt()
		slice = append(slice, tmp)
		c = append(c, c[i-1]+tmp)

	}
```
    


