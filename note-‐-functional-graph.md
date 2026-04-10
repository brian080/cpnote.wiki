out-degree = 1 的圖 = 多個「環 + 入樹」的結構，每個點最終都會掉進某個環

## 核心結構：
對於每個連通塊：一定是「一個環 + 多棵樹往環匯入」

特性：
* 每個點沿著邊一直走
* 一定會進入一個 cycle（環）
* 其他點都是樹狀往這個環流
* 一定有環
* 每個點屬於「某個環」或「通往某個環」
* 每個連通塊只有 一個 cycle
* 邊數 = 點數

常見操作技巧：

(1) 找 cycle 
用 visited + 狀態（0/1/2） 或 Floyd cycle detection

(2) 倍增（binary lifting） 
因為每點唯一 successor
很適合做 k-th successor

(3) DP（從環往外） 
先處理 cycle
再往樹反推

//  This note will be deleted in a few days.