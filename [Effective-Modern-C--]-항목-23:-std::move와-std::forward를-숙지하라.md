# 내용


## 1. std::move

- std::move와 std::forward는 그냥 캐스팅을 수행하는 함수(구체적으로는 함수 템플릿)이다.
- std::move는 주어진 인수를 무조건 오른값으로 캐스팅하고, std::forward는 특정 조건이 만족될 때에만 그런 캐스팅을 수행한다.

```
template<typename T>
typename remove_reference<T>::type&
move(T&& param)
{
   using Returntype = 
      typename remove_reference<T>::type&&;
	  
   return static_cast<ReturnType>(param);
}

// c++14
template<typename T>
decltype(auto) move(T&& param)
{
   using ReturnType = remove_reference_t<T>&&;
   
   return static_cast<ReturnType>(param);
}
```


- std::move는 객체에 대한 참조(정확히 말하면 보편 참조- 항목24 참고)를 받아서 같은 객체에 대한 어떤 참조를 돌려준다.
- std::move는 하나의 오른값 참조를 돌려준다.
- 형식 T가 하필 왼값 참조이면 T&&는 왼값 참조가 된다. 이를 방지하기 위해, 이 구현은 T에 형식 특질(항목 9 참고) std::remove_reference를 적용한다.  
-- 그러면 반환 형식의 "&&"는 항상 참조가 아닌 형식에 적용된다. 결과적으로 std::move는 반드시 오른값 참조를 돌려준다.  
- 결론적으로, std::move는 자신의 인수를 오른값으로 캐스팅한다.


## 2. 오른값이 이동의 후보가 아닌 경우

p.172

```
class Annotation
{
public:
   explicit Annotation(std::string text);	// 복사할 매개변수
}
```

- 이 Annotationd의 생성자는 text의 값을 읽기만 하면 된다. 그 값을 수정할 필요하는 없다.
- 가능한 한 항상 const를 사용한다는 유서 깊은 전통에 따라, text 매개변수가 const가 되도록 선언을 수정하자.

```
// const 적용
class Annotation
{
public:
   explicit Annotation(const std::string text)
      : value(std::move(text))		// text를 value로 '이동'한다.
   { ... }				// 이 코드는 보기와는 다르게 작동한다.
   
private:
   std::string value;
}
```

- text를 자료 멤버에 복사할 때 복사 연산의 비용을 치르지 않으려면 어떻게 해야할까?
- std::move를 text에 적용해서 오른값을 얻으면 어떨까?

```
// std::move()로 오른값 적용
class Annotation
{
public:
   explicit Annotation(const std::string text)
      : value(std::move(text))	     // text를 value로 '이동'한다.
   { ... }			     // 이 코드는 보기와는 다르게 작동한다.
   
private:
   std::string value;
}
```

- text가 value로 이동하는 것이 아니라 복사된다.
- std::move 때문에 text가 오른값으로 캐스팅되는 것은 확실하다.
- 그런데 text는 const std::string으로 선언되었으므로, 캐스팅 이전에는 왼값 const std::string이고, 캐스팅한 결과는 오른값 const std::string이다.
- 즉, 전체 과정에서 const가 그대로 유지된다.


```
class string		// std::string은 사실 std::basic_string<char>의 typedef임
{
public:
   ...
   string(const string& rhs);	// 복사 생성자
   string(string&& rhs);	// 이동 생성자
}
```

- Annotation 생성자의 멤버 초기화 목록에서 std::move(text)의 결과는 const std::string 형식의 오른값이다.
- 그 오른값은 std::string의 이동 생성자에 전달 할 수 없다. 왜냐하면, 그 이동 생성자는 const가 아닌 std::string에 대한 오른값 참조를 받기 때문이다.
- 그러나 그 오른값을 복사 생성자에 전달할 수는 있다. const에 대한 왼값 참조를 const 오른값에 묶는 것이 허용되기 때문이다. 
- 결과적으로 그 멤버 초기화 목록은 std::string의 복사 생성자를 호출한다.
- text를 오른값으로 캐스팅했어도 그런 일이 벌어진다! 이런 행동 방식은 const 정확성을 유지하기 위해 꼭 필요한 것이다.


### 정리

- 첫째로, 이동을 지원할 객체는 const로 선언하지 말아야 한다. const 객체에 대한 이동 요청은 소리 없이 복사 연산으로 변환된다.
- std::move는 아무것도 실제로 이동하지 않을 뿐만 아니라, 캐스팅되는 객체가 이동 자격을 갖추게 된다는 보장도 제공하지 않는다.
- 확실한 것은, 객체에 std::move를 적용한 결과가 하나의 오른값이라는 것뿐이다.




## 3. std::forward


- std::forward에 대해서도 std::move와 비슷한 이야기가 적용된다. 
- 단, std::move는 주어진 인수를 무조건 오른값으로 캐스팅하지만, std::forward는 특정 조건이 만족될 때에만 캐스팅한다.
- std::forward는 조건부 캐스팅이다. 캐스팅이 적용될 때와 안 될 때를 이해하려면 std::forward의 전형적인 용법을 살펴보는 것이 도움이 될 것이다.


```
// 보편 참조 매개변수를 받아서 그것을 다른 어떤 함수에 전달하는 함수


void process(const Widget& lvalArg);	// 왼값들을 처리하는 함수
void process(Widget&& rvalArg);		// 오른값들을 처리하는 함수

template<typename T>			// param을 process에 넘겨주는 템플릿
void logAndProcesS(T&& param)
{
   atu now = std::chrono::system_clock::now();
   
   makeLogEntry("Calling 'process'", now);
   
   process(std::forward<T>(param));
}

// logAndProcess를 한 번은 왼값으로, 또 한 번은 오른값으로 호출
Widget w;

logAndProcess(w);		// 왼값으로 호출
logAndProcess(std::move(w));	// 오른값으로 호출
```

- 자신의 내부에서 logAndProcess는 주어진 param을 함수 process에 전달한다.
- process는 왼값과 오른값에 대해 중복적재되어 있다.
- logAndProcess를 왼값으로 호출하면 그 왼값이 왼값을 받는 process로 전달되고, logAndProcess를 오른값으로 호출하면 그 오른값이 오른값을 받는 process로 전달되리라고 기대하는 것이 당연하다.

- 다른 모든 함수 매개변수처럼 param은 하나의 왼값이다. 
- 따라서, logAndProcess 내부에서 일어나는 모든 process 호출은 결국 process의 왼값 중복적재 버전을 실행하게 된다.
- 이를 방지하기 위해서는, 만일 애초에 param을 초기화하는 데 쓰인 인수(즉, logAndProcess에 전달된 인수)가 오른값이면, 그리고 오직 그럴 때에만, param을 오른값으로 캐스팅하는 어떤 메커니즘이 필요하다. 
- std::forward가 하는 일이 바로 그것이다.
- 그리고, 이처럼 주어진 인수가 오른값으로 초기화된 것일 때에만 그것을 오른값으로 캐스팅한다는 점에서 std::forward를 조건부 캐스팅이라고 부른다.

- std::forward는 param이 왼값으로 초기화되었는지 오른값으로 초기화되었는지를 어떻게 알까?
- 간단한 답은, 그 정보가 logAndProcess의 템플릿 매개변수 T에 부호화(encoding)되어 있다는 것이다.
- 그 매개변수는 std::forward로 전달되며, std::forward는 거기서 해당 정보를 복원한다.



## 4. std::move를 사용하는 이유

- std::move와 std::forward 둘 다 결국 캐스팅만 수행하는 함수이다.
- 둘의 유일한 차이는 std::move는 항상 캐스팅하지만 std::forward는 조건에 따라서만 한다는 점을 생각하면, 항상 std::forward만 사용하면 되지 않느냐는 의문이 들 수도 있겠다.
- std::move의 매력은 사용하기 편하고, 오류의 여지가 줄어들고, 코드의 명확성이 높아진다.


```
class Widget
{
public:
   Widget(Widget&& rhs)
     : s(std::move(rhs.s))
   { ++moveCtorCalls; }
   
   ...
   
private:
   static std::size_t moveCtorCalls;
   std::string s;
};

// 같은 행동을 std::forward로 구현
class Widget
{
public:
   Widget(Widget&& rhs)
     : s(std::forward<std::string>(rhs.s))	// 관레에서 벗어난, 바람직하지 않은 구현
   { ++moveCtorCalls; }

  ...   
};
```

- 첫 버전의 std::move에서는 함수 인수(rhs.s)만 지정하면 되었지만 둘째 버전의 std::forward에서는 함수 인수(rhs.s)와 템플릿 형식 인수(std::string) 둘 다 지정해야 했음을 주목하기 바란다.
- 그리고 std::forward에 전달하는 형식이 반드시 참조가 아니어야 한다는 점도 주목하기 바란다.

- std::move 쪽이 std::forward보다 타자량이 적고, 전달하는 것이 오른값이라는 정보를 부호화하는 형식 인수를 지정하는 번거로움도 없다.
- 또한, 잘못된 형식을 지정하는 실수를 저지를 여지도 없다.(예를 들어 실수로 std::string&를 지정하면 자료 멤버 s가 이동 생성이 아니라 복사 생성된다.)
- std::move를 사용한다는 것은 주어진 인수를 무조건 오른값으로 캐스팅하겠다는 뜻이지만 std:forward를 사용한다는 것은 오른값에 묶인 참조만 오른값으로 캐스팅하겠다는 뜻이다.
- 전자는 일반적으로 하나의 이동을 준비하는 반면, 둘째 것은 그냥 객체를 원래의 왼값 또는 오른값 성질을 유지한 채로 다른 함수에 그냥 넘겨주는, 즉 전달하는(forward) 것이다.


# 기억해 둘 사항들

- std::move는 오른값으로의 무조건 캐스팅을  수행한다. std::move 자체는 아무것도 이동하지 않는다.
- std::forward는 주어진 인수가 오른값에 묶인 경우에만 그것을 오른값으로 캐스팅한다.
- std::move와 std::forward 둘 다, 실행시점에서는 아무 일도 하지 않는다.



# 추가 내용

[What’s the difference between std::move and std::forward?](https://isocpp.org/blog/2018/02/quick-q-whats-the-difference-between-stdmove-and-stdforward)  


```
void overloaded( int const &arg ) { std::cout << "by lvalue\n"; }
void overloaded( int && arg ) { std::cout << "by rvalue\n"; }
 
template< typename t >
/* "t &&" with "t" being template param is special, and  adjusts "t" to be
   (for example) "int &" or non-ref "int" so std::forward knows what to do. */
void forwarding( t && arg ) 
{
    std::cout << "via std::forward: ";
    overloaded( std::forward< t >( arg ) );
    std::cout << "via std::move: ";
    overloaded( std::move( arg ) ); // conceptually this would invalidate arg
    std::cout << "by simple passing: ";
    overloaded( arg );
}
 
int main() 
{
    std::cout << "initial caller passes rvalue:\n";
    forwarding( 5 );
    std::cout << "initial caller passes lvalue:\n";
    int x = 5;
    forwarding( x );
}

// 결과

    initial caller passes rvalue:
    via std::forward: by rvalue
    via std::move: by rvalue
    by simple passing: by lvalue

    initial caller passes lvalue:
    via std::forward: by lvalue
    via std::move: by rvalue
    by simple passing: by lvalue
```

***

[std::move - cppreference](https://en.cppreference.com/w/cpp/utility/move)  
[std::move in C++](https://www.geeksforgeeks.org/stdmove-in-c/)  
[std::move - LearnCpp](https://www.learncpp.com/cpp-tutorial/15-4-stdmove/)  
[std::forward - cppreference](https://en.cppreference.com/w/cpp/utility/forward)  
[C++ std::move and std::forward](http://bajamircea.github.io/coding/cpp/2016/04/07/move-forward.html)  
***
