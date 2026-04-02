# CSES 互動題

***

## Hidden Integer

題敘：有一個隱藏的整數 x，你的任務是猜出 x 的值。
judge 會回你太大或太小

裸二分搜題

## Hidden Permutation

題敘：問 $(i,j)$ ，judge會回答是否 $a_i < a_j$ ，找出 1 ~ n 的排列

我是用插入排序的概念實作 
1. 插入的位置 ? 二分搜找阿
2. 插入 ? O(n) 就好 反正 n < 1000


## K-th Highest Score

撰寫中 ...

## Permuted Binary Strings

題敘：存在著一種 $1$ 到 $n$ 的排列，你可以問 01 字串，judge會把這個字串案隱藏排列重排

要求 log(n) 次找出答案  ( $1 \le n \le 1000$ 然後訊問次數小於 10 )

ㄟ log ... 常常遇到他就是切一半再切一半再切一半再切一半....
所以就... 切一半再切一半再切一半再切一半....

<img width="426" height="172" alt="image" src="https://github.com/user-attachments/assets/aab916d3-96d7-450e-993b-cf9f072c0056" />

目標是節省詢問次數 那藍色的問玩了就知道藍色這組在哪 灰的也順便知道了 因為不是藍就是灰
假設問 : 11110000 -> 00111001 就知道 1234 會分布在 3458，而 6578 分布在 1267 的位置
ㄞˇ ㄧㄡˊ 不錯歐 
但你發現你還是問了 n-1 次 (n 是 2,4,8,16,32 .... 但其他數字也 O(n) 次) 因為每坨藍藍的都要問一遍

要思考的人先在這邊跳掉

好 重點就是 同一層的藍藍的一坨能一次解決  然後快樂 AC

構造詢問 + 建構解 (code)：
```cpp
for (int i=9;i>=0;i--){
    string s;
    for (int j=1;j<=n;j++){
        if (j & (1<<i)) s += '1';
        else s += '0';
    }
    cout<<"? "<<s<<endl;
    
    string inp; cin>>inp;
    for (int j=0;j<n;j++){
        if (inp[j] == '1') ans[j] |= (1<<i);
    }
}
```

## Colored Chairs
撰寫中 ...
## Inversion Sorting
撰寫中 ...