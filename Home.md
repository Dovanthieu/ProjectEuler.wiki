Welcome to the ProjectEuler wiki!
# Solution ProjectEuler

1. **ProjectEuler_1** : Result = 234168
2. **ProjectEuler_2** : Result = 4613732
 
*** 
> Với vấn đề 2 của ProjectEuler ta nhận thấy quy luật của các số chẵn trong dãy Fibonacci 1,1,2,3,5,8,13,21,34......
là F(n) với n là bội số của 3

>Ta có thể xây dựng một dãy con chỉ toàn số chẵn của dãy Fibonacci đó là Fib(i) với n =3*i

>Với giá trị Fib(0) = 0 . Fib(1)=F(3) =2 . Fib(2) =F(6) =8

>Với một giá trị bất kì ta có : Fib(n) = F(3*n) = F(3n-1) + F(3n-2) = 2 * F(3n-2) + F(3n-3) =3* F(3n-3) + 2* F(3n-4) = 4* F(3n-3)-F(3n-3) + 2* F(3n-4) = 4* F(3n-3) +F(3n-4) - F(3n-5)= 4* F(3n-3) + F(3n-6) = 4* Fib(n-1) + Fib(n-2)

>Vậy dãy con mới sẽ có quy luật :  **Fib(n) = 4*Fib(n-1) + Fib(n-2)**

>Đến đây bài toán đã được giải quyết.

***
3. **ProjectEuler_3** : Result = 6857

> 

> 

***
4. **ProjectEuler_4** : Result = 906609

> Phương thức Reverse(number) đảo chiều trật tự của number

> Phương thức max(a,b) tìm số Palindromic trong đoạn [a,b]

***
5. **ProjectEuler_5** : Result = 232792560

> n là số nhỏ nhất chia hết cho mọi số trong tập {l1,l2,...,ln} còn gọi là bội chung nhỏ nhất  (LCM) của tập hợp số

> LCM của hai số tự nhiên x và y được cho bởi LCM (x, y) = x * y / GCD (x, y).

>  Khi LCM được áp dụng cho một tập hợp các số theo tính chất giao hoán và kếp hợp thì : LCM (l1, l2, ..., ln) = LCM (... (LCM (LCM (l1, l2), l3) ...), ln).

6. **ProjectEuler_6** : Result = 25164150

> S = (n(n+1))/2 là tổng của n số tự nhiên liên tiếp

> S' = (n(n+1)(2n+1))/6 là tổng của bình phương n số tự nhiên liên tiếp

> S^2 - S' = n^4 / 4 + n^3 /6 - n^2/4 - n/6
