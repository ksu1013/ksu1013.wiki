# 1. 최대 공약수 (Greatest Common Divisor)
## 두 정수의 공통된 약수 중 가장 큰 값을 의미

 24의 약수: {1, 2, 3, 4, 6, 8, 12, 24}
 36의 약수: {1, 2, 3, 4, 6, 9, 12, 18, 36}
 공통 약수: {1, 2, 3, 4, 6, 12}
 최대공약수(GCD) = 12

private static int gcd(int a, int b) {
    while (b != 0) {
        int temp = b;
        b = a % b;
        a = temp;
    }
    return a;
}

원리 
 GCD(a,b) = GCD(b,a%b) 규칙을 사용하여 반복적으로 나눔
 b==0 이 되면 a가 GCD 가 됨

# 2. 최소공배수 (Least Common Multiple)
## 두 정수의 공통된 배수 중 가장 작은 값을 의미

4의 배수: {4, 8, 12, 16, 20, ...}
6의 배수: {6, 12, 18, 24, ...}
공통 배수 중 최소값 = 12

LCM(a,b)= a×b / GCD(a,b)

private static int lcm(int a, int b) {
    return a * (b / gcd(a, b));  // a * b 하면 오버플로우 가능성 있음
}

왜 a * (b / gcd(a, b)); 하는것은 a*b가 너무 커져서 오버플로우가 발생 할 수 있음


​




