# Go のstringに関するtips

## 型変換
### string -> int
```
import("strconv")
s := "123"
i, _ := strconv.Atoi(s)
fmt.Println(i)
```

### int -> string
```
import("strconv")
i := 123
s = strconv.Itoa(i)
fmt.Println(s)
```

## runeへの変換
```
s := "hoge"
sRune := []rune(s)

// stringへの変換
ss := string(sRune[:2])
```

