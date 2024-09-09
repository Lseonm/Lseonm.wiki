# 프로그래머스 문제 다른 방식의 풀이
## JAVA

### 배열이나 문자열을 하나씩 추출
* join 메소드 사용
> 사용법 : String.join("구분 기호", 요소)
```
class Solution {
    public String solution(String[] arr) {
        return String.join("", arr);
    }
}
```



### 문자열 반복
* repeat 메소드 사용
> 사용법 : repeat(반복 수)
```
class Solution {
    public String solution(String my_string, int k) {
        return my_string.repeat(k);
    }
}
```



