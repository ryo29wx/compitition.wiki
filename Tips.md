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
### グラフの典型的な入力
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

### DFS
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

### 条件付きの数列を作る
```
var arr [1 << 10]int //適当にでかい配列を作っておく
var dfs func(start int)
dfs = func(start int) {
  if start >= n {
    return
  }
  for i:=0; i<n; i++{
    arr[start] = i
    dfs(start+1)
}
```
#### 参考
- [再帰関数を用いた全探索](https://qiita.com/e869120/items/25cb52ba47be0fd418d6#3-3-%E5%86%8D%E5%B8%B0%E9%96%A2%E6%95%B0%E3%82%92%E7%94%A8%E3%81%84%E3%81%9F%E5%85%A8%E6%8E%A2%E7%B4%A2) 
- 条件つき数列を作る時

## 4. BFS(幅優先探索)
キューを使用します
https://qiita.com/drken/items/996d80bcae64649a6580#%E8%BF%B7%E8%B7%AF%E3%81%AE%E6%9C%80%E7%9F%AD%E8%B7%AF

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

## 5. ダイクストラ法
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
    


