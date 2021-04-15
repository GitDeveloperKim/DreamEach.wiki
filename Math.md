## log2(x) 구하기 
- 트리의 배열 크기 잡을 때나 높이를 구할 때 유용함
<pre><code>
public static int my_log (int x) {
	return (int)Math.ceil(Math.log10(x)/Math.log10(2));
}
</code></pre>

## 유클리드 호제법 (최대 공약수 구하기)
* 두 자연수 A,B에 대하여 (A>B) A를 B로 나눈 나머지를 R이라고 하면 
* A와 B의 최대공약수는 B와 R의 최대 공약수와 같다
* GCD()
* 수도코드
<pre><code>
int gcd (a,b){
    if (a%b == 0)
        return b
    else 
        return gcd(b, a%b)
}
</code></pre>

## 정수론 

## 소수 구하기
* 소수란 1보다 큰 자연수 중에서 1과 자기 자신을 제외한 자연수로는 나누어 떨어지지 않는 자연수 
* 에라토스테네스의 체