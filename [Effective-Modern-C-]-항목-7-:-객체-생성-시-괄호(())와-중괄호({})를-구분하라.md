# 내용

## 1. 중괄호 초기화(braced initialization : {})는 암묵적 좁히기 변환(narrowing conversion)을 방지한다.

-. 중괄호 사용시 축소변환(narrowing conversion)이 발생할 경우 컴파일 에러 발생

```
void Test()
{
   double x, y, z;
	
   // 컴파일 오류
   // error C2397: 'double'에서 'int'(으)로의 변환에는 축소 변환이 필요합니다.
   int sum { x + y + z };
}
```
