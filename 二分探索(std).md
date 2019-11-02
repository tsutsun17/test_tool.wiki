### binary_search
binary_search(a.begin(), a.end(), key) <br>
- ソートされた配列にkeyが存在するかどうかのboolを返す

(欠点)
1. keyが存在するかどうかだけ返すため、どこにkeyがあるかが分からない
2. 同じkeyが複数あった場合にどのkeyを指しているのかが分からない

### lower_bound
lower_bound(a.begin(), a.end(), key)
- ソートされた配列で、key <strong>以上</strong> の要素の内の一番左のイテレータを返す
- 存在しない場合は、配列のサイズ番目のindexのイテレータを返す

```
  vector<int>::iterator it = lower_bound(a.begin(), a.end(), key);

  cout << *it << endl;             // イテレータの最初の要素の値
  cout << it - a.begin() << endl;  // イテレータの最初の要素のindex, key未満の要素の個数
  cout << it - a.end() << endl;    // key以上の要素の個数
  
```

### upper_bound
upper_bound(a.begin(), a.end(), key)
- ソートされた配列で、key <strong>より大きい</strong> の要素の内の一番左のイテレータを返す
- 存在しない場合は、配列のサイズ番目のindexのイテレータを返す

```
  vector<int>::iterator it = upper_bound(a.begin(), a.end(), key);

  cout << *it << endl;             // イテレータの最初の要素の値
  cout << it - a.begin() << endl;  // イテレータの最初の要素のindex, key以下の要素の個数
  cout << it - a.end() << endl;    // keyより大きい要素の個数

```

### tips
```
  lower_bound(a.begin(), a.end(), key) - upper_bound(a.begin(), a.end(), key)  // 配列a内のkeyの個数
```