======Read Disturb Errors in MLC NAND Flash Memory:Characterization, Mitigation, and Recovery======
論文原文 ： [[https://users.ece.cmu.edu/~omutlu/pub/flash-read-disturb-errors_dsn15.pdf|Click Here]]
\\ 
===== 大綱介紹 =====
  這篇論文主要是介紹 ： 藉由降低Vpass來減少read disturb對 NAND Flash cell的影響
  進而延長NAND Flash cell的壽命
  蛤 ！！！ 上面怎麼有些東西看不懂 ？！
  沒關係，我們慢慢看下去 ＾＿＾ 
\\ 

===== Background=====
\\ 
====NAND Flash 是利用threshold voltage來存取資料====
  那NAND flash的threshold voltage又是甚麼呢??  讓我們先看看下面的圖片
圖1{{:read_disturb_errors_in_mlc_nand_flash_memory:vth.jpg|}}
  沒錯，圖片裡的Va,Vb,Vc就是所謂的threshold voltage
  透過Vth  我們就能判斷這個cell裡存的值是甚麼
  因為在這裡我們用的是2-bits的MLC NAND Flash
  所以有3個threshold voltage (區分 00 01 10 11)
\\ 
====NAND Flash cell 是怎麼 read 的呢??====
  挖   下面的圖看起來有點恐怖 OAO
  沒關係我們慢慢來看
圖2{{:read_disturb_errors_in_mlc_nand_flash_memory:read_cell.jpg|}}
  主要的概念就只有2個，一個是referance voltage:Vref，另一個則是pass voltage:Vpass
  1. Vpass就是一個為了保證flash cell能夠導通的電壓
  2. Vref則是會apply在你想讀取的cell的那條wordline上
  
  所以當我們想要讀取一個cell時，我們在cell所處的bitline施加電壓
  然後把其他的wordline都施以Vpass，確保他們是通的
  想讀的cell的wordline就施以Vref(Va, Vb, Vc)
  然後去看從Amplifier出來的訊號是甚麼就可以得知cell裡的值了
  
  P.S. 這裡的意思是說(對照圖1) : 
    假設我先把Vb給Vref，如果出來的訊號是 1 那代表cell裡的值不是00就是01
    我再把Vc給Vref，只要判斷放大後的訊號就可以得知cell確切存的值了
  
  
  
  
====read disturb是什麼?? ==== 
可以先看看wiki的介紹[[https://en.wikipedia.org/wiki/Flash_memory#Read_disturb|read disturb]]
  簡單來說的話 當我們在read的時候，會對其他wordline施加Vpass對吧~~
  這時候因為Vpass會比cell裡存的電壓還高，由於cell的物理特性
  造成要讀取的cell附近的cell們裡的電壓上升，最終產生error !!!
  
\\ 
===== 特性分析 =====
\\ 
==== Read diaturb 對error rate的影響 ====
圖3{{:read_disturb_errors_in_mlc_nand_flash_memory:rber_since_disdurb.jpg|}}
  從圖中我們可以看出兩個會造成error rate上升的因素
  1. 當read disturb的次數越多時，error rate越高
  2. 當P/E cycle越高時，error rate也會越高
\\ 
==== Vpass 對 error rate造成的影響 ====  
  我們知道cell裡存的值會因為Vpass而產生error
  那他們之間的關係是甚麼呢?? 讓我們看下面的圖片
圖4{{:read_disturb_errors_in_mlc_nand_flash_memory:vpass_rber.jpg|}}
  從圖中我們可以發現 : 如果我們把Vpass調低一點
  就能夠承受越多的read disturb  也就是error rate會比較低
  那你或許會想說，那我把Vpass條越低不就越好嗎??
  我們接下來看看Vpass太低時會發生甚麼事
圖5{{:read_disturb_errors_in_mlc_nand_flash_memory:vpass_error1.jpg|}}
  發現了嗎 ??   當Vpass太低時   error發生了!!!!
  下面會用兩張圖讓大家能更清楚error會怎麼發生
  (只是為了讓大家更好懂，所以有通就用1，沒通就是0，而且只有1bit)
圖6{{:read_disturb_errors_in_mlc_nand_flash_memory:vpass_error2.jpg|}}
  首先，假設我們起始的Vpass是 5V
  cell裡的電壓如圖中所示
  我們可以讀到這個page的值是0 0 1 0
圖7{{:read_disturb_errors_in_mlc_nand_flash_memory:vpass_error3.jpg|}}
  如果我們把Vpass調降到 4.6V時，會因為其他page的某些cell沒有通
  導致最後讀到0 0 0 0

  那你可能會想說，我就把Vpass降到不會產生error就好，這樣當然OK ^_^
  但這篇論文的作者卻想到要去利用ECC(Error Correction Code) 使error更少
  
====如何利用ECC使Vpass能夠更低====
圖8{{:read_disturb_errors_in_mlc_nand_flash_memory:ecc_rber.jpg|}}
上圖是基於P/E cycle = 8000, read disturb free所做
  如圖中所示，因為有ECC的關係，假設ECC能夠correct的error rate上限是 0.1%
  那我們就留一點空間給他，不要逼的太緊嘛 ^_^
  從圖可以發現前幾天我們可以降低Vpass達 4%
  隨著retention age的增加，Vpass能減少的幅度就會變小
  但都是在ECC能夠handle的範圍
  畢竟ECC就放在那裡，放著不用也是浪費
  所以作者就利用它來降低read disturb的影響
  
\\ 
=====實際改善方法=====
\\ 
====Pass Through Voltage Tuning====
  這個方法主要是裡用ECC 的功能再加上降低Vpass的Idea來達成的
  一開始我們來看一張圖
圖9{{:read_disturb_errors_in_mlc_nand_flash_memory:method1.jpg|}}
圖中的黑線是為降低Vpass時的結果  紅線則是調降Vpass後
  這張圖主要是說 : 因為一開始沒有read disturb的問題，所以error rate很低
  但是當時間長了以後，read disturb的影響出來了(還有其他error)，所以需要固定去做refresh
  不過cell會因為其他因素造成refresh後的error rate會比最初還高
  所以如果我們能妥善調降Vpass，使peak不要衝太快，就能延長flash cell的壽命

  再來我們來看看他是怎麼Implement的 ^_^

  第一步就是要去找到ECC的Margin : M
  為了找margin，作者先去找有最高error rate的page(當作是worst case)
  接著作者就自己定義 "M = (1 - 0.2) * C - MEE"
  C 是ECC的capability，(1-0.2)中的0.2就是保留一塊空間給ECC
  MEE就是剛剛找到的maximum error (最多error的page的error數)
  然後作者每天都會去更新 M 的值

  第二步則是利用找到的Margin去尋找最低的Vpass
  這裡又分成三小步 : 
    1. 讓Vpass = Vpass - Δ (Δ是我們能改動的最小單位)
    2. 把新的Vpass apply到wordline上，如果
       <1> error number < M => 回到 1.
       <2> goto 3.
    3. Increase Vpass until error number <= M
\\ 
=====實驗結果=====
\\ 
  最後作者run跑分軟體得到下圖的結果
圖10{{:read_disturb_errors_in_mlc_nand_flash_memory:result.jpg|}}
上圖是基於每7天就refresh一次
  基本上當read次數不多時，兩者的差距不大，但是當read數達到15W後
  (usr之後)就有顯著的影響了 ^_^

如果有相關疑問，歡迎找小的討論喔～～  
 --- **[[abcefg9005@gmail.com|黃健皓]]** 2016/02/18 20:02
  
