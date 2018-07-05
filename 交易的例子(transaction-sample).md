[Remix編輯器](https://remix.ethereum.org/)<br/>
一開始我們先用一個基礎的例子介紹在一筆最簡單的交易中可能會需要的code<br/><br/>

### First step:
首先我們先建一個contract，有點像是在java裡面使用class的感覺，也是可以藉由其他class去呼叫它<br/>
```
pragma solidity ^0.4.24; <font color="red">//定義了solidity的版本</font>

contract transaction{ //一個名為transaction的合約
    
}
```
<br/>
在contract裡面我們可以新增像是像是一般class有的物件，至於哪些物件可以看solidity官方的<br/>
[變數型態介紹](https://github.com/ethereum/solidity/blob/v0.4.24/docs/types.rst/)<br/>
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
在function裡面我們代入了一個address變數型態的destination，代表我們要傳到的位置，也就是B帳號<br />
而payable代表著此function是作為交付虛擬貨幣的轉換，沒有此修飾函數的話在compiler會報錯<br /><br />

而使用send我們會傳入所要交付的金額是多少，msg就是代表著發布的消息<br />
而msg.value的值就是此消息中，A帳號說要給B帳號的虛擬貨幣有多少，這可以在Remix中Run的表單裡面的Value做調整<br /><br />

### Second step:
這就算是一個最簡單的交易式了，但還不夠嚴謹，為此我們必須在寄件者發出此msg之前檢查它是否有足夠的餘額可以寄出<br />
為此我們需要一個判斷式子，在solidity中有個很好用的方法require()<br />
require()的用法就是當()內的判斷式回傳true的時候，就會繼續做函式裡面的動作，反之則拋出Exception，並且停止交易<br />

```
function sendMoney(address destination) public payable{ 
    require(msg.sender.balance >= msg.value);
    destination.send(msg.value);
}
```
在require裡面msg.sender代表的就是寄件者(address型態)，代表者A帳號，msg.value在上面說過就是此msg說要傳的虛擬貨幣有多少<br />
假如不符合(msg.sender.balance >= msg.value)的條件，此合約就會報錯並跳出ERROR

### Third step:
在智能合約當中，做的交易我們最好去紀錄它的過程，這時候我們就需要event型態的紀錄檔，你可以把它當作一個儲存交易紀錄的陣列<br />
```
event sendEvent(address from , address to , uint sendValue);
```
在這個event當中，我們儲存了來源端、目的端、傳的數值，當然你可以自己加一些紀錄檔，像是時戳...等<br />

另一方面如果我們要存數值進到這個event 裡面就要使用emit的函式<br />
```
emit sendEvent(msg.sender , destination , msg.value);
```
如果想要看event裡面存了哪些數據，也可以使用event.watch()的方式去查看
最終的程式就放在github的[Repository](https://github.com/twilighthook/Solidity/blob/master/easyTran.sol)裡面，想練習操作的人可以試看看XD