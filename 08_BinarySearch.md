# BinarySearch
二分探索です。Sortされているデータに対しての探索で有効です。

```
var S int

func binarySearch(key int) int {
	left := -1      // 「index = 0」が条件を満たすこともあるので、初期値は -1
	right := len(S) // 「index = len(S)-1」が条件を満たさないこともあるので、初期値は len(S)

	/* どんな二分探索でもここの書き方を変えずにできる！ */
	for right-left > 1 {
		mid := left + (right-left)/2

		if isOK(mid, key) {
			right = mid
		} else {
			left = mid
		}
	}

	/* left は条件を満たさない最大の値、right は条件を満たす最小の値になっている */
	return right
}

func isOK(index, key int) bool {
	if S[index] >= key {
		return true
	} else {
		return false
	}
}
```