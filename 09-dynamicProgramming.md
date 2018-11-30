# 第 9 章 - 動態規劃法 Dynamic Programming

動態規劃是透過表格的方式，逐步由前面的結果推算出後面結果的方法。

舉例而言，如果我們想算排列組合中的 C(n, k) 函數，我們可以直接套公式計算。

```js
function factorial(n) {
  var p = 1
  for (i=1; i<=n; i++) {
    p = p * i;
  }
  return p
}

function c(n, k) {
  return factorial(n) / (factorial(k)*factorial(n-k))
}

console.log("c(5,2)=", c(5,2))
console.log("c(7,3)=", c(7,3))
console.log("c(12,5)=", c(12,5))
console.log("c(60,30)=", c(60,30))
```

執行結果如下：

```
$ node .\Cnk
c(5,2)= 10
c(7,3)= 35
c(12,5)= 792
c(60,30)= 118264581564861470
```

其中前三個答案是對的，但是第四個 c(60, 30) 的答案很接近，但卻是錯的，因為計算過程中的 `factorial(60) = 60!` 太大，導致數值無法精確表示，於是原本應該 c(60, 30) = 118264581564861420 ，卻計算出了 c(60, 30) = 118264581564861470 了！

對於 c(n,k) 函數，我們還可以採用《帕斯卡公式》(Pascal's rule) 進行遞迴計算，其算式如下：

C(n,k) = C(n-1, k-1) + C(n-1,k)     for (1 <=k<=n)

於是我們可以寫出下列遞迴式：

```js
function c(n, k) {
  if (k < 0 || k > n) return 0
  if (k > n-k) k = n - k
  if (k==0 || n <= 1) return 1
  return c(n-1, k) + c(n-1, k-1)
}

console.log("c(5,2)=", c(5,2))
console.log("c(7,3)=", c(7,3))
console.log("c(12,5)=", c(12,5))
console.log("c(60,30)=", c(60,30))
```

但是這個遞迴重複計算了太多次，導致執行 c(60, 30) 時會很久出不來，感覺好像當掉了，以下是執行結果 ...

```
PS D:\ccc\book\algjs\code\09-dynamicProgramming\combinatorial> node .\CnkR
c(5,2)= 10
c(7,3)= 35
c(12,5)= 792   // 後面就很久出不來了 ....
```

如果我們採用《查表法》的方式加速遞迴式，那麼很快就能計算出來了，以下是加了查表法的遞迴程式

```js
var C = []

function c(n, k) {
  if (k < 0 || k > n) return 0
  if (k > n-k) k = n - k
  if (C[n] == null) C[n] = []
  if (C[n][k] != null) return C[n][k]
  if (k==0 || n <= 1)
    C[n][k] = 1
  else 
    C[n][k] = c(n-1,k) + c(n-1, k-1)
  return C[n][k]
}

console.log("c(5,2)=", c(5,2))
console.log("C=%j", C);
console.log("c(7,3)=", c(7,3))
console.log("c(12,5)=", c(12,5))
console.log("c(60,30)=", c(60,30))
```

執行結果:

```
PS D:\ccc\book\algjs\code\09-dynamicProgramming\combinatorial> node .\CnkRLookup
c(5,2)= 10
C=[null,[1],[1,2],[1,3],[null,4,6],[null,null,10]]
c(7,3)= 35
c(12,5)= 792
c(60,30)= 118264581564861420
```



 

