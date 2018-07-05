一開始我們先用一個基礎的例子介紹在一筆最簡單的交易中可能會需要的code<br/><br/>

首先我們先建一個contract，有點像是在java裡面使用class的感覺，也是可以藉由其他class去呼叫它<br/>
```
pragma solidity ^0.4.24; <font color="red">//定義了solidity的版本</font>

contract transaction{ //一個名為transaction的合約
    
}
```
<br/>
在contract裡面我們可以新增像是像是一般class有的物件，至於哪些物件可以看solidity官方的<br/>
[變數介紹](https://github.com/ethereum/solidity/blob/v0.4.24/docs/types.rst)<br/>
(不看應該也不會這篇教程的完整性)，變數介紹這方面有空再詳談<br/>
看完介紹或我們就直接來實作contract裡面的內容吧！<br/><br/>

既然說要做一筆交易的動作，我們最先想到的就是需要一個function來實作<br/>
先假設我們有A和B兩個帳號，要做的事情就是把A帳號裡的10塊錢給B的帳號<br/>
為此我們需要一個在合約中的function
```
    function sendMoney(address destination) public payable{ 
        destination.send(msg.value);
    }
```
在function裡面我們帶入了一個address變數型態的destination，代表我們要傳到的位置，也就是B帳號<br />
而payable代表著此function是作為交付虛擬貨幣的轉換，沒有此修飾函數的話在compiler會報錯<br /><br />

而使用send我們會傳入所要交付的金額是多少，msg就是代表著寄件者，也就是A帳號<br />
而msg.value的值就是A帳號要給B帳號的虛擬貨幣有多少，這可以在Remix中Run的表單裡面的Value做調整<br /><br />

這就算是一個最簡單的交易式了，但還不夠嚴謹，為此我們必須在寄件者發出此msg之前
