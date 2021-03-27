## 유클리드 호제법 (최대 공약수 구하기)
* 두 자연수 A,B에 대하여 (A>B) A를 B로 나눈 나머지를 R이라고 하면 
* A와 B의 최대공약수는 B와 R의 최대 공약수와 같다
* GCD()
* 수도코드
<pre><code>
function gcd (a,b):
    if a%b == 0
        return b
    else 
        return gcd(b, a%b)
</code></pre>

## 정수론 

## 소수 구하기