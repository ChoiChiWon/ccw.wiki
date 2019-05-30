
# 내용

## 1. 완벽 전달

- 완벽 전달은 단순히 객체들을 전달하는 것만이 아니라, 그 객체들의 주요 특징, 즉 그 형식, 왼값 또는 오른값 여부, const나 volatile 여부까지도 전달하는 것을 말한다.


```
template<typename T>
void fwd(T&& param)		// 임의의 인수를 받는다.
{
   f(std::forward<T>(param));	// 그 인수를 f에 전달한다.
}
```

- 전달하는 함수(줄여서 전달 함수)는 필연적으로 일반적(generic) 함수이다. 
- 예를 들어 위의 fwd 템플릿은 임의의 형식의 인수를 받아서 그대로 전달한다.
- 이러한 일반성을 논리적으로 연장하면, 전달 함수는 그냥 템플릿 함수가 아니라 가변 인수 템플릿(variadic template), 즉 임의의 형식과 개수의 인수들을 받는 템플릿이어야 한다는 결론에 도달한다. 
- 다음은 fwd의 가변 인수 버전이다.

```
template<typename... Ts>
void fwd(Ts&&... params)		// 임의이 인수들을 받는다.
{
   f(std::forward<Ts>(params)...);	// 그것들을 f에 전달한다.
}
```

- 만일 어떤 인수로 f를 호출했을 때 일어나는 일과 같은 인수로 fwd를 호출했을 때 일어나는 일이 다르다면 완벽 전달은 실패한 것이다.

```
f( 표현식 );	// 이 호출이 하는 일과 
fwd( 표현식 );	// 이 호출이 하는 일이 다르다면, 
		// fwd는 표현식을 f에 완벽하게 전달하지 못한 것이다.
```


## 2. 완벽하게 전달할 수 없는 인수들의 각 종류


### 중괄호 초기치

```
void f(const std::vector<int>& v);

// 이 경우 f를 중괄호 초기치로 호출하는 코드는 컴파일되지만,
f({ 1, 2, 3 });	// ok;	"{1, 2, 3}"는 암묵적으로 std::vector<int>로 변환된다.

// 같은 중괄호 초기치를 fwd에 넘겨주는 코드는 컴파일되지 않는다.
fwd({ 1, 2, 3 });	// 오류! 컴파일되지 않음
```

- f를 직접 호출하면(f({1, 2, 3})처럼), 컴파일러는 호출 지점에서 함수에 전달된 인수들의 형식들과 f에 선언된 매개변수들의 형식들을 비교해서 호환 여부를 파악하고, 필요하다면 적절한 암묵적 변환을 수행해서 호출을 성사시킨다.
- 위의 예에서 컴파일러는 {1, 2, 3}으로부터 임시 std::vector<int> 객체를 생성해서 f의 매개변수 v에 묶는다.
- 전달 함수 템플릿 fwd를 통해서 f를 간접적으로 호출할 때에는 상황이 다르다. 
- 이제는 컴파일러가 fwd의 호출 지점에서 전달된 인수들과 f에 선언된 매개변수를 직접 비교할 수 없다. 
- 대신 컴파일러는 fwd에 전달되는 인수들의 형식을 연역하고, 연역된 형식들을 f의 매개변수 선언들과 비교한다. 이때 다음 두 조건중 하나라도 만족되면 완벽 전달이 실패한다.


- fwd의 매개변수들 중 하나 이상에 대해 컴파일러가 형식을 연역하지 못한다.  
-- 이 경우 코드는 컴파일되지 않는다.
  
- fwd의 매개변수들 중 하나 이상에 대해 컴파일러가 형식을 잘못 연역한다.  
-- 첫번째 그 형식으로는 fwd의 인스턴스를 컴파일할 수 없는 것이다.  
-- 두번째 컴파일된다고 해도 fwd의 연역된 형식들을 이용해서 호출한 f가 fwd에 전달된 인수들로 f를 직접 호출했을 때와는 다르게 행동하는 것이다.  
-- 예를 들어 f가 중복적재된 함수 이름이고, "잘못된" 형식 연역 때문에 fwd에서 호출되는 f의 중복적재가 f를 직접 호출했을 때 선택되는 중복적재와는 다른 경우에는 그처럼 서로 다른 행동이 나올 수 있다.  


- "fwd({ 1, 2, 3 })" 호출에서 문제는 std::initializer_list가 될 수 없는 형태로 선언된 함수 템플릿 매개변수에 중괄호 초기치를 넘겨준다는 것이다.
- 이를 표준에서는 "비연역 문맥(non-deduced context)"이라고 부른다.
- fwd의 매개변수가 std::initializer_list가 될 수 없는 형태로 선언되어 있어서 fwd 호출에 쓰인 표현식 {1, 2, 3}의 형식을 컴파일러가 연역하는 것이 금지되었다는 뜻이다.
- fwd의 매개변수의 형식을 연역할 수 없으므로, 컴파일러로서는 이 호출을 거부할 수밖에 없다.
  
  
- auto 변수는 중괄호 초기치로 초기화해도 그 형식이 잘 연역된다.
- 그런 변수는 std::initializer_list 객체로 간주된다. 
- 이로부터, 전달 함수가 매개변수 형식을 반드시 std::initializer_list로 연역해야 하는 상황에 대한 간단한 우회책을 고안해 낼 수 있다.
- 다음 예처럼 auto를 이용해서 지역 변수를 선언한 후 그 지역 변수를 전달 함수에 넘겨주면 된다.

```
auto il = { 1, 2, 3 };	// il의 형식 연역 결과는 std::initializer_list<int> 이다.

fwd(il);		// ok; il이 f로 완벽하게 전달된다.
```


### 널포인터를 뜻하는 0 또는 NULL

- 0이나 NULL을 널 포인터로서 템플릿에 넘겨주려 하면 컴파일러가 그것을 포인터 형식이 아니라 정수 형식(보통은 int)으로 연역하기 때문에 문제가 생긴다. 
- 결과적으로, 0과 NULL은 널 포인터로서 완벽하게 전달되지 못한다.
- 0이나 NULL 대신 nullptr를 사용하면 된다.


### 선언만 된 정수 static_const 및 constexpr 자료 멤버

```
class Widget
{
public:
   static constexpr std::size_t MinVals = 28;	// MinVals의 선언
   ...						// MinVals의 정의는 없음
};
...

std::vector<int> widgetData;
widgetData.reserve(Widget::MinVals);	// MinVals를 사용
```

- MinVals의 정의가 없어도 이 코드는 잘 작동한다.
- 컴파일러는 MinVals가 언급된 모든 곳에 28이라는 값을 배치함으로써 누락된 정의(원래는 정의가 필수이다)를 처리한다.
- MinVals의 값을 위한 저장소를 따로 마련하지 않는다는 것이 문제가 되지는 않는다.
- 만일 어떤 코드가 MinVals의 주소를 취한다면(이를테면 MinVals를 가리키는 포인터를 만든다면) MinVals를 위한 저장소가 필요해지며(그래야 포인터가 가리킬 뭔가가 생긴다), 그러면 이 코드는 컴파일되긴 하지만 MinVals의 정의가 없어서 링크에 실패한다.


```
void f(std::size_t val);

// f를 MinVals로 호출하는 것은 문제가 없다. 컴파일러가 그냥 MinVals를 해당 값으로 대체하기 때문이다.
f(Widget::MinVals);		// ok; 그냥 f(28)로 처리됨

// 그러나 fwd를 거쳐서 f를 호출하려 하면 상황이 어려워진다.
fwd(Widget::MinVals);		// 오류! 링크에 실패한다.
```

- 이 코드는 컴파일되지만, 링크는 되지 않아야 정상이다. 
- MinVals의 주소를 취하는 코드를 작성했을 때에도 그런 증상이 일어난다고 말했음을 기억할 것이다.
- 둘다 바탕에 깔린 문제가 같으므로, 증상도 같다.
- 소스 코드에 MinVals의 주소를 취하는 부분이 없다고 해도, fwd의 매개변수는 보편참조이며, 컴파일러가 산출한 코드에서 참조는 포인터처럼 취급되는 것이 보통이다.
- MinVals를 참조로 전달하는 것은 사실상 포인터로서 넘겨주는 것이며, 그러면 포인터가 가리킬 뮈가 필요하다.
- 그래서 일반적으로 정수 static_const 및 constexpr 자료 멤버를 참조로 전달하려면 그 멤버를 정의할 필요가 있다.
- 그리고 그러한 요구조건 때문에, 같은 코드라도 완벽 전달이 관여하지 않을 때에는 성공하지만 완벽 전달이 관여하면 실패하는 경우가 발생한다.
- 표준에 따르면, MinVals를 참조로 전달하려면 MinVals를 정의해야 한다. 그러나 모든 구현이 이러한 요구조건을 강제하지는 않는다.
- 그래서 독자가 사용하는 컴파일러나 링커에 따라서는 정의되지 않은 정수 static_const와 constexpr 자료 멤버를 완벽하게 전달하는 것이 가능할 수 도 있다.
- 그런 코드가 이식성을 갖추고 있으리라고 기대해서는 안 된다.


```
// 이식성을 갖춘 코드
// 해당 정수 static_const 또는 constexpr 자료 멤버의 정의를 제공

constexpr std::size_t Widget::MinVals;	// Widget의 .cpp 파일에서
```


### 중복적재된 함수 이름과 템플릿 이름



```
void f(int (*pf)(int));		// pf는 processing function(처리 함수0를 뜻한다.)

// 의미는 위의 것과 동일하다.
void f(int pf(int));	// 위와 동일한 f를 선언한다.


int processVal(int value);
int processVal(int value, int priority);

// 다음처럼 processVal을 f에 넘겨주는 것이 가능하다.
f(processVal);	// ok

// 오류
fwd(processVal);	// 오류! processVal인지?
```

- f는 함수를 가리키는 포인터(줄여서 함수 포인터)를 기대하지만, processVal은 함수 포인터가 이니다.
- 사실 함수도 아니다. 이것은 서로 다른 두 함수가 공유하는 하나의 이름이다.
- 그렇지만 컴파일러는 두 함수(중복적재)중 어떤 것이 필요한지 알고 있다.
- 바로, f의 매개변수 형식과 일치하는 버전이다. 그래서 컴파일러는 int를 받는 processVal을 선택해서 그 함수의 주소를 f에 넘겨준다.
- 이런 일이 가능한 것은, processVal의 버전 중 f의 호출에 필요한 것이 무엇인지를 컴파일러가 f의 선언을 보고 알아 낼 수 있기 때문이다.
- 그러나 함수 템플릿인 fwd에는 그러한 호출에 필요한 형식에 관한 정보가 전혀 없다. 따라서 컴파일러는 어떤 중복적재를 선택해야 할지 결정하지 못한다.
- processVal 자체에는 형식이 없으며, 형식이 없으면 형식 연역도 없다. 
- 형식 연역이 없다는 것이 바로 완벽 전달이 실패하는 또 다른 경우이다.
- 중복적재된 함수 이름 대신(또는 그런 이름과 함께) 함수 템플릿을 사용하려 할 때에도 같은 문제가 발생한다.
- 함수 템플릿은 하나의 함수를 나타내는 것이 아니라 다수의 함수를 대표한다.


```
template<typename T>
T workOnVal(T param)	// 값들을 처리하는 템플릿 함수
{
  ...
}

fwd(workOnVal);		// 오류! workOnVal의 어떤 인스턴스인지?
```

- fwd 같은 완벽 전달 함수가 중복적재된 함수 이름이나 템플릿 이름을 받아들이게 하려면, 전달하고자 하는 중복적재나 템플릿 인스턴스를 명시적으로 지정하면 된다.
- 완벽 전달 함수는 그 어떤 것(anything)도 받아들이도록 설계되므로, 무엇을 전달해야 하는지를 알려주는 문서화를 갖추지 않은 완벽 전달 함수는 클라이언트가 제대로 사용할 수 없다.


```
using ProcessFuncType = int (*)(int);	        // typedef들을 만든다.
ProcessFuncType processvalPtr = processVal;	// processVal에 필요한 서명을 명시한다.

fwd(processValPtr);		                // ok
fwd(static_cast<ProcessFuncType>(workOnVal));	// ok
```


### 비트필드

```
struct IPv4Header
{
   std::unit32_t version:4,
		 IHL:4,
		 DSCP:6
		 ECN:2,
		 totalLength:16,
	...
};


void f(std::size_t sz);		// 호출할 함수

IPv4Header h;
...
f(h.totalLength);		// ok

fwd(h.totalLength);		// 오류!
```


- 문제는 fwd의 매개변수가 참조이고 h.totalLength는 비const 비트필드라는 점이다.
- c++ 표준은 둘의 조합에 대해 "비const 참조는 절대로 비트필드에 묶이지 않아야 한다(shall not)"라고 명확하게(평소와는 달리) 선고한다.
- 비트필드들은 컴퓨터 워드의 임의의 일부분(이를테면 32비트 int의 비트 3~5)으로 구성될 수 있는데, 그런 일부 비트를 직접적으로 지칭하는 방법은 없다. 
- 그런데 임의의 비트들을 가리키는 포인터를 생성하는 방법은 없으며(c++에서 직접 가리킬 수 있는 가장 작은 것은 char이다) 따라서 참조를 임의의 비트들에 묶는 방법도 없다.



## 2. 결론

- 대부분의 경우 완벽 전달은 광고된 그대로 작동한다. 
- 완벽 전달을 두고 고민해야 하는 경우는 거의 없다.
- 그러나 작동하지 않을 때에는, 즉 합당해 보이는 코드가 컴파일되지 않거나, 더 나쁘게는 컴파일이 되지만 예상과 다르게 행동할 때에는, 완벽 전달에서 완벽하지 않은 점들을 아는 것이 중요하다. 


# 기억해 둘 사항들

- 완벽 전달은 템플릿 형식 연역이 실패하거나 틀린 형식을 연역했을 때 실패한다.
- 인수가 중괄호 초기치이거나 0 또는 NULL로 표현된 널 포인터, 선언만 된 정수 static_const 및 constexpr 자료멤버,
템플릿 및 중복적재된 함수 이름, 비트필드이면 완벽 전달이 실패한다.



# 추가 내용


[Perfect forwarding and universal references in C++](https://eli.thegreenplace.net/2014/perfect-forwarding-and-universal-references-in-c/)  
[Perfect-Forwarding Failure Cases](https://github.com/peter-can-write/cpp-notes/blob/master/perfect-forwarding-failure-cases.md)  
[Modern (Effective) C++ - Perfect forwarding fail cases](http://cppatomic.blogspot.com/2018/02/modern-effective-c-perfect-forwarding.html)  
[non-deduced context](https://en.cppreference.com/w/cpp/language/template_argument_deduction)  
***

