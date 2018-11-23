# 第 6 章 - 亂數產生法 Random

## 亂數產生

方法 1

```js
var seed = 371
const SEED_MAX = 9999997

function random() {
    seed = (seed+37 ) % SEED_MAX
    var x = Math.sin(seed) * 93177
    return x - Math.floor(x);
}

module.exports = random
```

方法 2

```js
// 來源：https://stackoverflow.com/questions/521295/seeding-the-random-number-generator-in-javascript
var m_w = 123456789;
var m_z = 987654321;
var mask = 0xffffffff;

// Takes any integer
function seed(i) {
    m_w = i;
    m_z = 987654321;
}

// Returns number between 0 (inclusive) and 1.0 (exclusive),
// just like Math.random().
function random()
{
    m_z = (36969 * (m_z & 65535) + (m_z >> 16)) & mask;
    m_w = (18000 * (m_w & 65535) + (m_w >> 16)) & mask;
    var result = ((m_z << 16) + m_w) & mask;
    result /= 4294967296;
    return result + 0.5;
}

module.exports = { random, seed }
```

方法 3

```js
Math.seed = function(s) {
  return function() {
      s = Math.sin(s) * 10000; return s - Math.floor(s);
  };
};

// usage:
var random1 = Math.seed(42);
var random2 = Math.seed(random1());
Math.random = Math.seed(random2());
```

## 非均等分佈之亂數產生 -- 逆變換法

定理： 對任一連續分佈 F, 隨機變量 $X = F^{-1}(U)$ 的分佈為 F

參考： https://zh.wikipedia.org/wiki/%E9%80%86%E5%8F%98%E6%8D%A2%E9%87%87%E6%A0%B7

範例： 指數分佈的密度函數為 $f(x) = \lambda e^{-\lambda x}$ 

其累積密度函數為 $F(x) = 1-e^{-\lambda} x$ ， 

Ｆ的逆變換為 $F^{-1} = \frac{-1}{\lambda} log(1-U)$

因此我們可以用 $F^{-1}$ 來產生該分佈的樣本。


```js
/*

定理： 對任一連續分佈 F, 隨機變量 $X = F^{-1}(U)$ 的分佈為 F

參考： https://zh.wikipedia.org/wiki/%E9%80%86%E5%8F%98%E6%8D%A2%E9%87%87%E6%A0%B7

範例： 指數分佈的密度函數為 $f(x) = \lambda e^{-lambda x}$ 

其累積密度函數為 ＄F(x) = 1-e^{-\lambda} x$ ， 

Ｆ的逆變換為 $invF = -1/{\lambda} log(1-U)$

因此我們可以用 invF 來產生該分佈的樣本。

*/

function rexp(lambda) {
  return (-1/lambda) * Math.log(1-Math.random())
}

for (let i=0; i<100; i++) {
  console.log('rexp(2)=', rexp(2))
}

```

