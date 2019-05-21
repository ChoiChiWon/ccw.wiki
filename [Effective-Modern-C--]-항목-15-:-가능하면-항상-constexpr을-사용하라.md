# 내용

## 1. constexpr

- constexpr는 변수, 함수, 클래스를 컴파일 타임에 정수로 사용할 수 있도록 해준다.  
- constexpr이 적용된 객체(줄여서 constexpr 객체)는 실제로 const이며, 그 값은 실제로 컴파일 시점에서 알려진다.  
- 컴파일 시점 상수를 요구하는 문맥에 constexpr 함수를 사용할 수 있다.  
- 그런 문맥에서, 만일 constexpr 함수에 넘겨주는 인수의 값이 컴파일 시점에서 알려진다면, 함수의 결과는 컴파일 도중에 계산된다.  
- 인수의 값이 컴파일 시점에서 알려지지 않는다면, 코드의 컴파일이 거부된다.  
- 컴파일 시점에서 알려지지 않는 하나 이상의 값들로 constexpr 함수를 호출하면 함수는 보통의 함수처럼 작동한다.  
- 즉, 그 결과는 실행시점에서 계산된다.  



## 2. 컴파일 시점 상수

- const가 constexpr에서와 동일한 보장을 제공하지는 않는다.  
- const 객체가 반드시 컴파일 시점에서 알려지는 값으로 초기화되지는 않기 때문이다.  
- 상수이자 컴파일 시점에서 알려진 정수 값을 c++에서 정수 상수 표현식(integral constant expression)이 요구되는 문맥에서 사용할 수 있다.  
- 배열 크기나 정수 템플릿 인수(이를테면 std::array 객체의 길이), 열거자 값, 정합(alignment) 지정자를 지정하는 등의 여러 문맥이 그런 문맥에 해당한다.  
- 그런 것들을 변수를 이용해서 지정하고 싶다면 그 변수를 constexpr로 선언하는 것이 바람직하다.  
- 그러면 컴파일러는 그것이 컴파일 시점 상수임을 보장해 준다.   


```
void Test()
{
   // 비 constexpr 변수
   int sz;
   
   // 오류
   // sz의 값이 컴파일 도중에 알려지지 않음
   constexpr auto arraySize1 = sz;
   
   // 오류
   // 같은 문제
   std::array<int, sz> data1;
   
   // ok
   // 10은 확실히 컴파일 시점 상수
   constexpr auto arraySize2 = 10;
   
   // ok
   // arraySize2는 constexpr 객체
   std::array<int, arraySize2> data2;
}
```

```
void Test()
{
   int sz;
   
   // ok
   // arraySize는 sz의 const 복사본
   const auto arraySize = sz;
   
   // 오류
   // arraySize의 값은 컴파일 시점에서 알려지지 않음
   std::array<int, arraySize> data;
}
```

- 모든 constexpr 객체는 const이지만 모든 const 객체가 constexpr인 것은 아니다.  
- 어떤 변수의 값을 반드시 컴파일 시점 상수를 요구하는 문맥에서 사용할 수 있어야 한다면, constexpr로 정의한다.  


## 3. 실행시점에서의 호출

```
// pow는 결코 예외를 던지지 않는 constexpr 함수
const int pow(int base, int exp) noexcept
{
}

// 조건들의 개수
constexpr auto numConds = 5;

// results는 3^numConds 개의 요소들을 담는다.
std::array<int, pow(3, numConds)> results;
```

- pow 앞에 constexpr이 있다고 해서 pow가 반드시 const 값을 돌려주는 것은 아니다.  
- 오직 base와 exp가 컴파일 시점 상수일 때에만 pow의 결과를 컴파일 시점 상수로 사용할 수 있다.  
- 만일 base나 exp 중 하나라도 컴파일 시점 상수가 아니면 pow의 결과가 실행시점에서 계산될 수 있다.  


```
// 실행시점에서 값들을 구한다.
auto base = readFromDB("Base");
auto exp = readFromDB("exponent);

// 실행시점에서 pow함수를 호출한다.
auto baseToExp = pow(base, exp);
```


## 4. 리터럴 형식(literal type) 에서의 constexpr

- constexpr 함수는 반드시 리터럴 형식(literal type)들을 받고 돌려주어야 한다.  
- 리터럴 형식은 컴파일 도중에 값을 결정할 수 있는 형식이다.  
- c++11에서 void를 제외한 모든 내장 형식이 리터럴 형식에 해당한다.  
- 생성자와 적절한 멤버 함수들이 constexpr인 사용자 형식도 리터럴 형식이 될 수 있다.  


```
class Point
{
public:
  constexpr Point(double xVal = 0, double yVal = 0) noexcept
   : x(xVal), y(yVal)
   {}
   
   constexpr double xValue() const noexcept { return x; }
   constexpr double yValue() const noexcept { return y; }
   
   void setX(double newX) noexcept { x = newX; }
   void setY(double newY) noexcept { y = newY; }
  
private:
   double x, y;
}  
```

- Point의 생성자를 constexpr로 선언할 수 있다.  
- 주어진 인수들이 컴파일 시점에서 알려진다면 생성된 Point 객체의 자료 멤버들의 값 역시 컴파일 시점에서 알려줄 수 있기 때문이다.  
- 그런 식으로 초기화된 Point 개체는 constexpr 객체가 될 수 있다.  


```
// ok
// constexpr 생성자가 컴파일 시점에서 "실행됨"
constexpr Point p1(9.4, 27.7);

// ok
constexpr Point p2(28.8, 5.3);
```


- 컴파일 도중에 알려진 값으로 초기화된 Point 객체(즉, constexpr Point 객체)에 대해 호출된다면 조회용 멤버 함수(getter; 줄여서 조회 함수) xValue와 yValue 역시 constexpr이 될 수 있다.  
- 자료 멤버 x와 y의 값을 컴파일 도중에 알 수 있기 때문이다.  
- Point의 조회 함수들은 호출한 결과들로 또 다른 constexpr 객체를 초기화하는 constexpr 함수를 작성하는 것이 가능하다.  


```
constexpr
Point midpoint(const Point& p1, const Point& p2) noexcept
{
	// constexpr 멤버 함수들을 호출
	return { (p1.xValue() + p2.xValue()) /2 ,
			 (p1.yValue() + p2.yValue()) / 2 };
}

// constexpr 함수의 결과를 이용해서 constexpr 객체를 초기화한다.
constexpr auto mid = midpoint(p1, p2);
```



## 5. 제약 조건

```
class Point
{
public:
   constexpr void setX(double newX) noexcept	// c++14
   { x = newX; }
   
   constexpr void setY(double newY) noexcept	// c++14
   { y = newY; }
}
```

- c++11에서는 두 가지 제약 때문에 Point의 멤버 함수 setX와 setY를 constexpr로 선언할 수 없다.  
- 첫째로, 이 멤버 함수들은 작동 대상 객체를 수정하는데, c++11에서 constexpr 멤버 함수는 암묵적으로 const로 선언된다.  
- 둘째로, 이 멤버 함수들은 반환 형식이 void인데, c++11에서 void는 리터럴 형식이 아니다.  
- c++14에서는 두 제약 모두 사라졌다. 그래서 c++14에서는 Point의 설정용 멤버함수(setter; 줄여서 설정 함수)들도 constexpr이 될 수 있다.  


```
// 원점을 기준으로 p와 대칭인 Point 객체를 돌려준다(c++14)
constexpr Point reflection(const Point& p) noexcept
{
   // 비const Point를 생성
   Point result;
   
   // 그 Point의 x와 y를 설정
   retult.setX(-p.xValue());
   retult.setY(-p.YValue());
   
   // 그 복사본을 반환
   return result;
}
```


```
constexpr point p1(9.4, 27.7);
constexpr point p2(28.8, 5.3);
constexpr auto mid = midpoint(p1, p2);

// reflectedMid의 값은 (-19.1 -16.5)이다.
// 이는 컴파일 도중에 알려진다.
constexpr auto reflectedMid = reflection(mid);
```



## 6. 정리

- 가능한 한 항상 constexpr을 사용하라.  
- constexpr 객체와 constexpr 함수 모두, 비constexprt 객체나 함수보다 더 넓은 문맥에서 사용할 수 있다는 것이다.  
- 가능한 한 항상 constexpr을 사용한다면, 해당 객체와 함수를 최대한 많은 상황에서 사용할 수 있다.  
- constexpr을 지정한다는 것은 "이 함수(또는 객체)를 c++이 상수 표현식을 요구하는 문맥에서 사용할 수 있다"는 사실을 천명하는 것이다.  



## 7. constexpr vs const

- const는 컴파일 시에 정수가 아니어도 괜찮고 변수 선언 시 대입 값이 정수 식인 경우 정수 식이 되고, 그렇지 않은 경우는 단순히 const를 수식하는 것이 된다.  
- 이에 비해 constexpr는 꼭 정수 식이어야 된다.  



# 기억해 둘 사항들

- constexpr 객체는 const이며, 컴파일 도중에 알려지는 값들로 초기화된다.
- constexpr 함수는 그 값이 컴파일 도중에 알려지는 인수들로 호출하는 경우에는 컴파일 시점 결과를 산출한다.
- constexpr 객체나 함수는 비constexpr 객체나 함수보다 광범위한 문맥에서 사용할 수 있다.
- constexpr은 객체나 함수의 인터페이스의 일부이다.




# 추가 내용


## constexpr

[[C++11/14] constexpr](http://sweeper.egloos.com/3147813)  


- C++11부터 지원되는 한정자 constexpr는 일반화된 상수 표현식(Generalized constant expression)을 사용할 수 있게 해준다.  
- 일반화된 상수 표현식을 통해 변수나 함수, 생성자 함수에 대하여 컴파일 타임에 평가될 수 있도록 처리해 줄 수 있다.  
- C++17부터는 람다 함수에도 constexpr 키워드 사용이 가능하다.  
- constexpr 변수 또는 함수의 반환값은 반드시 LiteralType이어야 하며, LiteralType은 컴파일 타임에 해당 레이아웃이 결정될 수 있는 타입을 의미한다.  

-  리터럴 타입들의 유형  
-- void  
-- 스칼라 값  
-- 참조  
-- void, 스칼라 값, 참조의 배열  
-- trivial 소멸자 및 이동 또는 복사 생성자가 아닌 constexpr 생성자를 포함하는 클래스.   
-- 또한 해당 비정적 데이터 멤버 및 기본 클래스가 모두 리터럴 타입이고 volatile이 아니어야 함  
- 코드 작업 중 해당 타입이 리터럴 타입인지 확인하고 싶을 땐, std::is_literal_type을 사용하면 된다.


### 변수에서의 사용

- const와 constexpr의 주요 차이점은 const 변수의 초기화를 런타임까지 지연시킬 수 있는 반면, constexpr 변수는 반드시 컴파일 타임에 초기화가 되어 있어야 한다.  
- 초기화가 안 되었거나, 상수가 아닌 값으로 초기화 시도시 컴파일이 되지 않는다.  
- 변수에 constexpr 사용시 const 한정자를 암시한다.  

```
constexpr float x = 42.f;    // OK
constexpr float y { 108.f }; // OK
constexpr int i;             // error C2737: 'i': 'constexpr' 개체를 초기화해야 합니다.
int j = 0;
constexpr int k = j + 1;     // error C2131 : 식이 상수로 계산되지 않았습니다.
```



### 함수에서의 사용

- constexpr을 함수 반환값에 사용할 때는 다음의 제약들이 따른다.  
-- 가상으로 재정의된 함수가 아니어야 한다.  
-- 반환값의 타입은 반드시 LiteralType이어야 한다.  
- C++11에서는 함수 본문에 지역변수를 둘 수 없고, 하나의 반환 표현식만이 와야 하는 제약이 있었으나, C++14부터는 이러한 제약이 사라졌다.  
- constexpr 함수는 컴파일러에게 가능하다면, 상수시간에 컴파일해 달라고 요청하는 것이지만 상황에 따라 컴파일 타임에 미리 실행될 수도 있고, 그렇지 못하고 런타임에 실행될 수도 있다.  


```
// C++11/14 모두 가능
constexpr int factorial(int n)
{
    // 지역 변수 없음
    // 하나의 반환문
    return n <= 1 ? 1 : (n * factorial(n - 1));
}
 
// C++11에서는 컴파일 에러 발생
// C++14부터 가능
constexpr int factorial(int n)
{
    // 지역 변수
    int result = 0;
 
    // 여러 개의 반환문
    if (n <= 1)
        result = 1;
    else
        result = n * factorial(n - 1);
 
    return result;
}
```


- constexpr의 함수 인자들이 constexpr 규칙에 부합하지 못하는 경우엔 컴파일 타임에 실행되지 못하고 런타임에 실행된다.  

```
// 템플릿 인자 N이 컴파일 타임 상수인지 테스트하기 위한 템플릿 구조체
template<int n>
struct constN
{
    constN() { std::cout << N << '\n'; }
};

constexpr int factorial(int n)
{
    return n <= 1 ? 1 : (n * factorial(n - 1));
}
 
int main()
{
    // 4는 리터럴 타입이므로 상수 타임에 컴파일 성공
    constN<factorial(4)> out1;
 
    // ab는 4의 값을 가지지만, 리터럴 타입이 아니므로 컴파일 에러 발생
    // error C2975: 'N': 'constN'의 템플릿 인수가 잘못되었습니다. 컴파일 타임 상수 식이 필요합니다.
    int ab = 4;
    constN<factorial(ab)> out2;
 
    // 리터럴 타입이 아니므로, 이 함수는 런타임에 실행된다.
    // 하지만 정상 동작한다.
    int cd = factorial(ab);
 
    return 0;
}
```
***

[[C++17] if constexpr](http://sweeper.egloos.com/3203973)  
[constexpr(C++)](https://docs.microsoft.com/ko-kr/cpp/cpp/constexpr-cpp?view=vs-2017)  
[constexpr specifier (since C++11)](https://en.cppreference.com/w/cpp/language/constexpr)  
[Understanding constexpr specifier in C++](https://www.geeksforgeeks.org/understanding-constexper-specifier-in-c/)
***