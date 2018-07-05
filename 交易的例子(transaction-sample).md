一開始我們先用一個基礎的例子介紹在一筆最簡單的交易中可能會需要的code<br/><br/>

首先我們先建一個contract，有點像是在java裡面使用class的感覺，也是可以藉由其他class去呼叫它<br/>
```
pragma solidity ^0.4.24; <font color="red">//定義了solidity的版本</font>

contract transaction{ //一個名為transaction的合約
    
}
```
<br/>
在contract裡面我們可以新增像是像是一般class有的物件，至於哪些物件可以看solidity官方的 [變數介紹](http://solidity.readthedocs.io/en/v0.4.24/types.html#) ，這方面有空再詳談<br/>

看完介紹或我們就直接來實作contract裡面的內容吧！<br/>
既然說要做一筆交易的動作，我們最先想到的就是需要一個function來實作<br/>
先假設我們有A和B兩個帳號，要做的事情就是把A帳號裡的10塊錢給
```

```
