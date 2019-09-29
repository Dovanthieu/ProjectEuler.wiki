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

> Theo định lý cơ bản của số học, mọi số nguyên n> 1 có một thừa số duy nhất là tích của các số nguyên tố.

> Nói cách khác, định lý nói rằng n = p_0 * p_1 * ... * p_ {m-1}, trong đó mỗi p_i> 1 là số nguyên tố nhưng không nhất thiết phải là duy nhất.

> Bây giờ nếu chúng ta lấy số n và liên tục chia ra thừa số nhỏ nhất của nó là p (cũng phải là số nguyên tố).Sau đó lặp lại quá trình này với n1 = n/ p chia cho p1 là thừa số nguyên tố nhỏ nhất của (n/p) cho đến khi p >=n không thể chia được nữa. Thì n_k(k là số lần lặp ) chính là thừa số nguyên tố lớn nhất của số n.Ví dụ: n = 600851485143 ta có p = 71 . Lặp lại với n1= 600851485143/71 =  839 * 1471 * 6857 = 8462696833 ta có p1 = 839 . Tiếp tục vòng lặp cho đến p3 >= n3 là thừa số nguyên tố lớn nhất p3 = 6857

> Để tìm thừa số nguyên tố nhỏ nhất của số n .Ta giả sử n  =p1*p2 tối giản nhất là tích của 2 thừa số nguyên tố p1, p2 .

> Và ta thấy p1 * p2 = √n * √n . Vậy nếu p1 > √n  và p2 > √n thì có nghĩa là p1 * p2 > √n * √n = n có nghĩa là thừa số nguyên tố nhỏ nhất phải nằm trong đoạn √n + 1 . Nếu n không phải là số bình phương ta phải lấy phần nguyên của √n hay chính là FloorSqrt(n) .

> SmallPrimeFactor(long n) tìm thừa số nguyên tố nhỏ nhất của n . Dùng vòng lặp for lấy n chia lần cho i trong đoạn [2,FloorSqrt(n)+1] .Nếu  n chia hết cho số nào đó i . i là số nguyên tố nhỏ nhất.Nếu n không chia hết cho số nào đó thì có nghĩa là p1 < √n không tồn tại.Hay p1 >√n và n nếu là tích 2 số nguyên tố p1* p2 giả sử √n < p1< p2  nghĩa là p1* p2 > √n *  √n = n là vô lý do đó n chỉ có ước chính nó.Hay n là số nguyên tố 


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
