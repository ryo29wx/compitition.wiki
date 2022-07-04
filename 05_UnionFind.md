# UnionFind Tree
UnionFindは互いに素な集合を管理するために木で実現したデータ構造です。
以下の操作を高速で行えます。
- 与えられた二つの値が同じ集合に属するか   (same())
- 与えられた二つの値が属する集合をまとめる  (unite())


### Goでの実装
```
type UnionFind struct {
　　　　　　　　　　　　　　　　// par[i]:データiが属する木の親の番号。i == par[i]のとき、データiは木の根ノードである
	par  []int
	rank []int
}

func NewUnionFind(n int) *UnionFind {
	unionFind := new(UnionFind)
	unionFind.par = make([]int, n)
	unionFind.rank = make([]int, n)

	for i := range unionFind.par {
                // とりあえずデータiはグループiに属するとして初期化。(全ての値が別の集合)
		unionFind.par[i] = i
		unionFind.rank[i] = 0
	}
	return unionFind
}

func (u UnionFind) findRoot(x int) int {
	if u.par[x] == x {
		return x // 根
	}
	u.par[x] = u.findRoot(u.par[x]) // 経路圧縮 - 再帰的に探索します
	return u.par[x]
}

// 木の併合
func (u UnionFind) unite(x, y int) bool {
	rx := u.findRoot(x)
	ry := u.findRoot(y)
	if rx == ry {
		return false
	}
	if u.rank[rx] > u.rank[ry] {
		u.par[ry] = rx
	} else {
		u.par[rx] = ry
		if u.rank[rx] == u.rank[ry] {
			u.rank[ry]++
		}
	}
	return true
}

// 同じグループに所属してるか判定
func (u UnionFind) same(x, y int) bool {
	return u.findRoot(x) == u.findRoot(y)
}
```

クラスカル法で使います
