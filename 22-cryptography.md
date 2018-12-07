# 第 22 章 - 密碼學算法 Cryptography

## 對稱性加解密

對稱性加解密的方法有很多，像是DES、3DES、AES、Blowfish、IDEA、RC5、RC6 等等。

所謂的『對稱性』是指加解密所用的金鑰 key 是相同的，因此只要雙方都擁有該組金鑰，就可以成功的完成『加密後解密』的動作。

在此我們以 node.js 的 crypto 模組來展示 AES 加解密算法的過程。

檔案： aes.js

```js
var crypto = require('crypto')
var algorithm = 'aes-256-ctr'
var password = 'd6F3Efeq'

function encrypt(text) {
  var cipher = crypto.createCipher(algorithm, password)
  var crypted = cipher.update(text,'utf8','hex')
  crypted += cipher.final('hex');
  return crypted;
}
 
function decrypt(text) {
  var decipher = crypto.createDecipher(algorithm, password)
  var dec = decipher.update(text,'hex','utf8')
  dec += decipher.final('utf8');
  return dec;
}
 
var plainText  = "hello world"
var cipherText = encrypt(plainText)
var decryptText = decrypt(cipherText)
console.log('plainText  =', plainText)
console.log('cipherText =', cipherText)
console.log('decryptText=', decryptText)
``` 

執行結果：

```
$ node aes
plainText  = hello world
cipherText = 0c8bd89c2e316f7f2245e0
decryptText= hello world
```

## 非對稱性加解密





## 參考

* [Node.js加密算法库Crypto](http://blog.fens.me/nodejs-crypto/)
* [AES-JS：JavaScript 的AES 對稱式資料加密工具- G. T. Wang](https://blog.gtwang.org/programming/javascript-aes-symmetric-encryption-tutorial/)