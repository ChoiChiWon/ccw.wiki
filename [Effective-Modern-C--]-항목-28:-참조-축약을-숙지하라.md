# 내용

## 1. 보편 참조와 왼값/오른값 부호화를 템플릿에 적용했을 때

- 템플릿 매개변수 T에 대해 연역된 형식에는 param으로 전달된 인수가 왼값이었는지 아니면 오른값이었는지에 대한 정보가 부호화될 것이라는 결론을 이끌어 낼 수 있다.
- 왼값 인수가 전달되면 T는 왼값 참조로 연역된다. 
- 오른값이 전달되면 T는 비참조(non-reference) 형식으로 연역된다.

```
template<typename T>
void func(T&& param);

Widget widgetFactory();	        // 오른값을 돌려주는 함수

Widget w;			// 변수(왼값)

func(w);			// func를 왼값으로 호출한다.
				// T는 Widget&로 연역된다.
							
func(widgetFactory());		// func를 오른값으로 호출한다.
				// T는 Widget으로 연역된다.
```


- 두 func 호출 모두 Widget이 전달되지만, 한 Widget은 왼값이고 다른 하나는 오른값이기 때문에 템플릿 매개변수 T에 대해 연역되는 형식이 다르다.
- 보편 참조가 오른값 참조가 될 것인지 왼값 참조가 될 것인지를 결정하는 것은 바로 이러한 구분이다.
- 이는 std::forward의 작동에 깔린 바탕 메커니즘이기도 하다.


## 2. 참조 축약


- c++11에서 참조에 대한 참조는 오류이다.
- 하지만 보편 참조를 받는 함수 템플릿에 왼값을 넘겨주었을 때는 다르다.

```
int x;
auto& & rx = x;		// 오류! 참조에 대한 참조는 선언할 수 없음


// 보편 참조를 받는 함수 템플릿에 왼값을 넘겨주었을 때
template<typename T>
void func(T&& param);

func(w);	// func를 왼값으로 호출한다.
		// T는 Widget&로 연역된다.

				
// T에 대해 연역된 형식(즉 Widget&)으로 템플릿을 인스턴스화한 결과
void func(Widget& && param);


// 참조축약에 의한 실제로 만들어지는 최종적인 함수 서명
void func(Widget& param);
```

- 참조에 대한 참조이지만, 컴파일 오류가 발생하지 않는다.
- 보편 참조 param은 왼값으로 초기화되므로, param의 형식은 왼값 참조가 된다.
- 참조에 대한 참조가 위법인 것은 사실이지만, 특정 문맥에서는 컴파일러가 참조에 대한 참조를 산출하는 것이 허용된다.
- 템플릿 인스턴스화가 그런 문맥중 하나이다. 그런 경우에는 참조 축약의 규칙이 적용된다.



## 3. 참조 축약 예

- 참조는 두 종류(왼값과 오른값)이므로, 참조에 대한 참조로 가능한 조합은 총 네 가지다
-- 왼값에 대한 왼값, 오른값에 대한 왼값, 왼값에 대한 오른값, 오른값에 대한 오른값
- 참조에 대한 참조가 허용되는 문맥(이를테면 템플릿 인스턴스화 도중)에서 참조에 대한 참조는 다음 규칙에 따라 하나의 참조로 축약된다.  
-- 만일 두 참조 중 하나라도 왼값 참조이면 결과는 왼값 참조이다. 그렇지 않으면(즉, 둘 다 오른값 참조이면) 결과는 오른값 참조이다.
- 연역된 형식 Widget&를 템플릿 func에 대입하면 왼값 참조에 대한 오른값 참조가 되며, 그것에 참조 축약 규칙을 적용한 결과는 바로 왼값 참조이다.
- 기본적으로, std::forward가 작동하는 것은 이 참조 축약 덕분이다.


```
template<typename T>
void f(T&& fParam)
{
   ....		// 어떤 작업을 수행
   someFunc(std::forward<T>(fParam));	// fParam을 someFunc로 전달
}
```

- fParam은 보편 참조이므로, f에 전달된 인수(즉, fParam을 초기화하는 데 쓰인 표현식)가 왼값인지 오른값인지에 대한 정보가 형식 매개변수 T에 부호화된다.
- std::forward의 임무는 만일 f에 전달된 인수가 오른값이라는 점이 T에 부호화되어 있으면(즉, T가 비참조 형식이면), 그리고 오직 그럴 때에만, fParam(왼값)을 오른값으로 캐스팅하는 것이다.


```
template<typename T>
T&& forward(typename								
	    remove_reference<T>::type& param)
{
   return static_cast<T&&>(param);
}
```

- f에 전달된 인수가 Widget 형식의 왼값이라고 하자. 그러면 T는 Widget&로 연역되며, std::forward 호출은 std::forward<Widget&> 형태로 인스턴스화된다.
- Widget&를 std::forward의 구현에 대입하면 다음과 같은 코드가 나온다.

```
Widget& && forward(typename
  		   remove_reference<Widget&>::type& param)
{
   return static_cast<WIdget& &&>(param);
}


// 형식 특질 std::remove_reference<Widget&>::type은 Widget을 산출하므로(항목 9 참고), std::forward는 다음이 된다.
Widget& && forward(Widget& param)
{
   return static_cast<Widget&>(param);
}
```

- 함수 템플릿 f에 왼값 인수가 전달되면 std::forward는 왼값 참조를 받아서 왼값 참조를 돌려주는 형태로 인스턴스화된다.
- param의 형식이 이미 Widget&이므로 std::forward 내부의 캐스팅은 아무 효과도 없다. 
- 정리하자면, 왼값 인수가 전달되면 std::forward는 왼값 참조를 돌려준다.
- 정의상 왼값 참조는 왼값이므로, std::forward에 왼값을 넘겨주면 왼값이 반환된다.


- f에 전달된 인수가 Widget 형식의 오른값일 때는 f의 형식 매개변수 T에 대해 연역되는 형식은 그냥 Widget이다.
- f 내부의 std::forward 호출은 std::forward<Widget>으로 인스턴스화된다. 
- std::forward의 구현에서 T를 Widget으로 대체하면 다음과 같은 모습이 된다.


```
Widget&& forward(typename
		 remove_reference<Widget>::type& param)
{
   return static_cast<Widget&&>(param);
}


// std::remove_reference를 비참조 형식 Widget에 적용하면 애초의 형식(Widget)이 산출되므로, std::forward는 다음이 된다.
Widget&& forward(Widget& param)
{
   return static_cast<Widget&&>(param);
}
```

- 정의상 함수가 돌려준 오른값 참조는 오른값이므로, 이 경우 std::forward는 f의 매개변수 fParam(왼값)을 오른값으로 바꾼다.
- f에 전달된 오른값 인수는 하나의 오른값으로서 someFunc에 전달되며, 이 역시 마땅히 그래야 하는 결과이다.

```
// c++14 에서 std::remove_reference_t 사용
templat<typename T>
T&& forward(remove_reference_t<T>& param)
{
   return static_cast<T&&>(param);
}
```

## 4. 참조 축약이 일어나는 문맥

- 첫째이자 가장 흔한 것은 템플릿 인스턴스화이다. 
- 둘째 문맥은 auto 변수에 대한 형식 연역이다.
-- 이 경우의 세부사항은 템플릿 인스턴스화의 경우와 본질적으로 같다. auto 변수의 형식 연역은 템플릿의 형식 연역과 본질적으로 같기 때문이다(항목 2 참고).
- 셋째 문맥은 typedef와 별칭 선언(항목 9)의 지정 및 사용이다.


```
template<typename T>
void func(T&& param);

Widget widgetFactory();		// 오른 값을 돌려주는 함수

Widget w;			// 변수(왼값)

func(w);			// func를 왼값으로 호출한다.
				// T는 Widget&로 연역된다.
						
func(widgetFactory());		// func를 오른값으로 호출한다.
				// T는 Widget으로 연역된다.
							
// 이를 auto 형태로 사용했을 경우
auto&& w1 = w;
```

- 이 선언은 w1을 왼값으로 초기화하며, 따라서 auto의 형식을 Widget&로 연역된다.
- Widget&를 w1 선언의 auto에 대입하면 다음과 같이 참조 대 참조가 나타난다.

```
Widget& && w1 = w;

// 참조 축약에 의해 이는 다음과 같은 코드로 바뀐다.
// 결과적으로 w1은 왼값 참조이다.
Widget& w1 = w;
```

```
// 다른 예제

// w2를 오른값으로 초기화하며, 따라서 auto는 비참조 형식 Widget으로 연역된다.
auto&& w2 = widgetFactory();

// Widget을 auto에 대입하면 여기에는 참조 대 참조가 없으므로 이것으로 끝이다. 
// w2는 오른값 참조이다.
Widget&& w2 = widgetFactory();
```


- 다음 두 조건이 만족되는 문맥에서 보편 참조는 사실상 오른쪽 참조이다.
- 1. 형식 연역에서 왼값과 오른값이 구분된다.  
-- T 형식의 왼값은 형식 T&로 연역되고, T 형식의 오른값은 형식 T로 연역된다.  
- 2. 참조 축약이 적용된다.  

- 보편 참조라는 개념은 프로그래머가 참조 축약 문맥들의 존재를 알 필요가 없다. 
- 오른값에 대해 서로 다른 형식을 머릿속에서 직접 연역할 필요가 없다.
- 연역된 형식들을 머릿속에서 해당 문맥으로 대입한 후 참조 축약 규칙을 적용할 필요가 없다.


### 참조 축약이 일어나는 문맥은 세번째 typedef와 별칭 선언(항목 9)의 지정 및 사용


- typedef가 지정 또는 평가되는 도중에 참조에 대한 참조가 발생하면 참조 축약이 끼어들어서 참조에 대한 참조를 제거한다.
- 예를 들어 다음처럼 Widget 클래스 템플릿 안에 오른값 참조 형식에 대한 typedef가 포함되어 있다고 하자.


```
templat<typename T>
class Widget
{
public:
   typedef T&& RvalueRefToT;
   ...
};


// Widget을 왼값 참조 형식으로 인스턴스화
Widget<int&> w;


// Widget의 T를 int&로 대체하면 typedef는 다음과 같은 모습이 된다.
typedef int& && RvalueRefToT;


// 참조 축약에 의해 이는 다음으로 줄어든다.
typdef int& RvalueRefToT;
```

- Widget을 왼값참조 형식으로 인스턴스화하면, RvalueRefToT는 오른값 참조가 아니라 왼값 참조에 대한 typedef가 된다.
- 참조 축약이 일어나는 마지막 문맥은 decltype 사용이다.
- 컴파일러가 decltype에 관여하는 형식을 분석하는 도중에 참조에 대한 참조가 발생하면 참조 축약이 등장해서 그것을 제거한다.




# 기억해 둘 사항들
- 참조 축약은 템플릿 인스턴스화, auto 형식 연역, typedef와 별칭 선언의 지정 및 사용, decltype의 지정 및 사용이라는 네 가지 문맥에서 일어난다.
- 컴파일러가 참조 축약 문맥에서 참조에 대한 참조를 만들어 내면, 그 결과는 하나의 참조가 된다. 원래의 두 참조 중 하나라도 왼값 참조이면 결과는 왼값 참조이고, 그렇지 않으면 오른값 참조이다.
- 형식 연역이 왼값과 오른값을 구분하는 문맥과 참조 축약이 일어나는 문맥에서 보편 참조는 오른값 참조이다.



# 추가 내용


## Reference Collapsing Rules

- The first of the remaining two rules for rvalue references affects old-style lvalue references as well. 
- Recall that in pre-C++11, it was not allowed to take a reference to a reference: something like A& & would cause a compile error. 
- C++11, by contrast, introduces the following reference collapsing rules:

```
A& & becomes A&  
A& && becomes A&  
A&& & becomes A&  
A&& && becomes A&&  
```

***

[Reference collapsing (C++11)](https://www.ibm.com/support/knowledgecenter/SSGH3R_13.1.3/com.ibm.xlcpp1313.aix.doc/language_ref/reference_collapsing.html)  
[Reference declaration - cppreference](https://en.cppreference.com/w/cpp/language/reference)  
***
