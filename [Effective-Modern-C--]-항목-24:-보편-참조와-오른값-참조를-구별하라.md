# 내용

## 1. "T&&" 의미

- 오른 값 참조의 의미  
-- 오직 오른값에만 묶이며, 일차적인 존재의 이유는 이동의 원본이 될 수 있는 객체를 지정하는 것이다.  
- 오른값 참조 또는 왼값 참조 중 하나  
-- 소스 코드에서는 오른값 참조(즉, "T&&")처럼 보이지만, 때에 따라서는 왼값 참조(즉, "T&")인 것처럼 행동힌다.  
-- 이러한 이중성 덕분에, 이런 참조는 오른값에 묶을 수도 있고(오른값 참조처럼) 왼값에 묶을 수도 있다(왼값 참조처럼).  
-- 더 나아가서, 이런 참조는 const 객체에 묶을 수도 있고 비const 객체에 묶을 수도 있으며, 마찬가지로 volatile 객체에 묶을 수도 있고 비volatile 객체에 묶을 수도 있다.  
-- 이런 참조를 보편 참조(universal reference)라고 부른다.  

```
void f(Widget&& param);		// 오른값 참조

Widget&& var1 = Widget();	// 오른값 참조

auto&& var2 = var1;		// 오른값 참조 아님

template<typename T>
void f(std::vector<T>&& param);	// 오른값 참조

template<typename T>		// 오른값 참조 아님
void f(T&& param);
```


## 2. 보편 참조(universal reference)

- 보편 참조는 두 가지 문맥에서 나타난다.  
-- 함수 템플릿 매개변수  
-- auto 선언  

```
// 함수 템플릿 매개변수
template<typename T>
void f(T&& param);		// param은 보편 참조

// auto 선언
auto&& var2 = var1;		// var2는 보편 참조
```
  
  
- 템플릿 f에서는 param의 형식이 연역되고, var2의 선언에서는 var2의 형식이 연역된다. 
- 이 예에서처럼 형식 연역이 일어나지 않는 문맥에서 "T&&"를 발견했다면, 그것은 오른값 참조이다.

```
void f(Widget&& param);		// 형식 연역 없음
				// param은 오른값 참조
							
Widget&& var1 = Widget();	// 형식 연역 없음
				// var1은 오른값 참조
```
  
  
- 보편 참조는 참조이므로 반드시 초기화해야 한다. 
- 보편 참조가 오른값 참조를 나타내는지 왼값 참조를 나타내는지는 보편 첨조의 초기치가 결정한다.
- 초기치가 오른값이면 보편 참조는 오른값 참조에 해당한다. 초기치가 왼값이면 보편참조는 왼값 참조에 해당한다.
- 보편 참조가 함수의 매개변수인 경우, 초기치는 그 함수를 호출하는 지점에서 제공한다.

```
template<typename T>
void f(T&& param);	// param은 보편 참조

Widget w;
f(w);		// f에 왼값이 전달됨
		// param의 형식은 Widget&(즉, 왼값 참조)
			
f(std::move(w);	// f에 오른값이 전달됨
		// param의 형식은 Widget&&(즉, 오른값 참조)
```
  
  
- 하나의 참조가 보편 참조이려면 반드시 형식 연역이 관여해야 한다.

```
template<typename T>
void f(std::vector<T>&& param);		// param은 오른값 참조

void Test()
{
   std::vector<int> v;
   
   // f 호출시 형식 T가 연역된다.
   // 그러나 param의 형식 선언의 형태가 "T&&"가 아니라 "std::vector<T>&&"이다.
   // 이 때문에 param은 보편 참조가 될 수 없다. 따라서 param은 오른값 참조이다.
   
   // 오류! 왼값을 오른값 참조에 묶을 수 없음
   f(v);	
}
```
  
  
- const 한정사 하나만 붙여도 참조는 보편 참조가 되지 못한다.

```
tempate<typename T>
void f(const T&& param);	// param은 오른값 참조
```
  
  
- "T&&"라고 다 보편 참조는 아니다.  
-- 예를 들어 템플릿 안에서 형식이 "T&&"인 함수 매개변수를 발견했을 때, 그것이 반드시 보편 참조라고 확신할 수는 없다.  
-- 템플릿 안에서는 형식 연역이 반드시 일어난다는 보장이 없기 때문이다.  

```
templat<class T, class Allocator = allocator<T>>	// c++ 표준에서 발췌
class vector
{
public:

  // push_back의 매개변수는 확실히 보편 참조가 요구하는 형태이지만, 이 경우에는 형식 연역이 전혀 일어나지 않는다.
  // push_back은 반드시 구체적으로 인스턴스화된 vector의 일부이어야 하며, 
  // 그 인스턴스의 형식은 push_back의 선언을 완전하게 결정하기 때문이다.
  void push_back(T&& x);
  ...
};


std::vector<Widget> v; 

// std::vector 템플릿은 다음과 같이 은스턴스화 된다.
class vector<Widget, allocator<Widget>> 
{
public:
   void push_back(Widget&& x);	// 오른값 참조
}
```
  
  
- emplace_back  
-- 이 경우 형식 매개변수 Args는 vector의 형식 매개변수 T와 독립적이다.   
-- 따라서 Args는 emplace_back이 호출될 때마다 연역되어야 한다.  

```
template<class T, class Allocator = allocator<T>>
class vector
{
public:
   template <class... Args>
   void emplace_back(Args&&... args);
   ...
};
```



## 3. auto 변수 보편 참조

- auto&&를 형식으로 해서 선언된 변수는 보편 참조이다.
- 형식 연역이 일어나며, 형태("T&&")가 정확하기 때문이다.


```
// 임의의 함수 호출에 걸린 시간을 기록하는 c++14 람다

auto timeFuncInvocation = [] (auto&& func, auto&&... params)
{
   // 타이머를 시작한다.
   std::forward<decltype(func)>(func)(           // params로 func를 호출
     std::forward<decltype(params)>(params)...
   );
   
   // 타이머를 정지하고 경과 시간을 기록한다.
}
```

- func는 그 어떤 호출 가능 객체(왼값이든 오른값이든)와도 묶을 수 있는 보편 참조이다.
- params는 임의의 형식, 임의의 개수의 객체들과 묶일 수 있는 0개 이상의 보편 참조들(즉, 보편 참조 매개변수 묶음)이다.
- auto 보편 참조 덕분에, 결과적으로 timeFuncInvocation은 거의 모든 함수의 실행 시간을 측정할 수 있다.



# 기억해 둘 사항들

- 함수 템플릿 매개변수의 형식이 T&& 형태이고 T가 연역된다면, 또는 객체를 auto&&로 선언한다면, 그 매개변수나 객체는 보편 참조이다.
- 형식 선언의 형태가 정확히 형식&&가 아니면, 또는 형식 연역이 일어나지 않으면, 형식&&는 오른값 참조를 뜻한다.
- 오른값으로 초기화되는 보편 참조는 오른값 참조에 해당한다. 왼값으로 초기화되는 보편 참조는 왼값 참조에 해당한다.



# 추가 내용

## Universal reference

[[C++11] Universal reference](http://sweeper.egloos.com/3149089)  


### Universal reference 란?
- type&& 이슈의 핵심은 때로는 rvalue reference를 의미하나, 때로는 rvalue 또는 lvalue reference로 해석된다는 것이다.
- 분명히 구문상 생긴 것은 rvalue reference인 것 같은데, 실제 의미는 lvalue reference일 수 있다는 것이다.
- 이렇게 특이한 유연성을 가지는 reference를 가리켜, universal reference라고 한다.


### 어떤 녀석이 universal reference인가?
- 변수나 인자가 type deduction(추론)이 필요하며, 정확히 "T&&"로 선언되면, 해당 변수나 인자는 universal reference이다.
- 변수가 타입 추론이 필요한 경우는 auto로 선언된 변수이고, 인자가 타입 추론이 필요한 경우는 템플릿 함수의 인자인 경우다.
- 참고로, 위 둘의 타입 추론 규칙은 완벽하게 동일하며, 템플릿 함수의 인자로 훨씬 많이 사용된다.


### auto&&

- 모든 레퍼런스와 마찬가지로 universal reference 역시 반드시 초기화가 되어야 한다.
- universal reference는 그것이 rvalue reference인지 lvalue reference인지 결정하는 initializer가 존재한다.
- Universal reference는 추론될 타입이 rvalue reference인가? lvalue reference인가?에 따라 &&를 해석한다.

```
Widget&& var1 = someWidget;
auto&& var2 = var1;  
```

- 위 예제에서 var1의 주소를 알 수 있으므로, var1 자체(변수 그 자체)는 lvalue이다.
- var2의 타입은 auto&&로 선언되었기에 universal reference이고, var1이 lvalue이므로 var2는 lvalue reference로 해석된다.
- 아무 생각없이 코드를 읽다보면, var2가 rvalue reference라고 읽을 수 있는 함정이 숨어 있는 것이다.
- 즉, 위 예제의 2라인은 다음과 동일하다 할 수 있다.

```
Widget& var2 = var1;
```


### T&& as template function argument

```
template <typename T>
void f(T&& param);
 
// 주소를 취할 수 없는 literal 10은 rvalue
// 따라서, param은 rvalue reference (int&&)
f(10);
 
// 주소를 취할 수 있는 x는 lvalue
// 따라서, param은 lvalue reference (int&)
int x = 10;
f(x);
```

- 위 예제의 f 함수는 무엇이 인자로 넘어오는지에 따라, param은 rvalue reference가 될 수도, lvalue reference가 될 수도 있다.
- 이럴 경우 param이 universal reference인 것이다.
- "&&"이 universal reference를 의미하는 경우는 타입 추론이 필요한 경우만이라는 것을 잊지 말아야 한다.
- 이 말을 뒤집으면, 타입 추론이 아닌 명시가 되어 있는 경우에는 "&&"는 늘 rvalue reference를 의미한다는 소리다.
- 타입을 추론해야 하는 경우 &&는 universal reference이고, 타입이 명시적인 경우엔 &&는 rvalue reference인 것이다.
***

[Universal References in C++11—Scott Meyers](https://isocpp.org/blog/2012/11/universal-references-in-c11-scott-meyers)  
[Universal vs Forwarding References in C++](https://blog.petrzemek.net/2016/09/17/universal-vs-forwarding-references-in-cpp/)  
[Perfect forwarding and universal references in C++](https://eli.thegreenplace.net/2014/perfect-forwarding-and-universal-references-in-c)  
***