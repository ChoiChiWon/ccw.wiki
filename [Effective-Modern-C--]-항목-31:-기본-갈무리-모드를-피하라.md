# 내용

## 1. 기본 갈무리 모드(default capture mode)

- c++11의 기본 갈무리 모드(default capture mode)는 두 가지로, 하나는 참조에 의한(by-reference) 갈무리 모드(줄여서 참조 갈무리 모드)이고
또 하나는 값에 의한(by-value) 갈무리 모드(줄여서 값 갈무리 모드)이다.  
- 기본 참조 갈무리에서는 참조가 대상을 잃을(dangling) 위험이 있다.  
- 기본 값 갈무리는 두 가지 오해를 유발한다는 점에서 위험하다.  
-- 기본 값 갈무리에서는 참조가 대상을 잃는 문제가 없을 것 같지만, 사실은 그렇지 않다.  
-- 기본 값 갈무리 모드는 자기 완결적(self-contained)일 것 같지만, 그렇지 않은 경우도 있다.  





## 2. 기본 참조 갈무리 위험 요소


- 참조 갈무리를 사용하는 클로저는 지역 변수 또는 람다가 정의된 범위에서 볼 수 있는 매개변수에 대한 참조를 가지게 된다.  
- 람다에 의해 생성된 클로저의 수명이 그 지역 변수나 매개변수의 수명보다 오래 지속되면, 클로저 안의 참조는 대상을 잃는다.  


```
using FilterContainer = std::vector<std::function<bool(int)>>;

// 필터링 함수들
FilterContainer filters;


// 이 컨테이너에 5의 배수를 선별하는 필터 함수를 추가하는 예
filters.emplace_back([](int value) 
{
   return value % 5 == 0; 
});
```

```
// 제수(divisor; 나누는 수)를 실행시점에서 계산해야 하는 경우
// 실행시점에서 계산한 제수를 사용하는 필터를 컨테이너에 추가하는 예
void addDivisorFilter()
{
   auto calc1 = computeSomeValue1();
   auto calc2 = computeSomeValue2();
   
   auto divisor = computeDivisor(calc1, calc2);
   
   filters.emplace_back
   ([&](int value)
   {
      return value % divisor == 0; 		// 위험 divisor에 대한 참조가 대상을 잃을 수 있음
   });
}
```

- 이 코드에는 문제의 소지가 있다.  
- 람다는 지역 변수 divisor를 참조하는데, 그 변수는 addDivisorFilter가 반환되면 더 이상 존재하지 않게 된다.  
- addDivisorFilter는 filters.emplace_back이 반환된 직후에 반환되므로, filters에 추가되는 필터 함수는 사실상 이미 "사망 상태로 도착"하는 셈이다.  
- 그러한 필터는 거의 생성 직후부터 미정의 행동을 유발한다.  


```
// divisor의 참조 갈무리를 명시적으로 지정해도 여전히 같은 문제가 발생한다.
filters.emplace_back
([&divisor](int value)
{
   return value % divisor == 0; 		// 위험 이번에도 divisor 참조는 대상을 잃는다.
});
```

- 이러한 명시적 갈무리에는 이 람다 표현식의 유효성이 divisor의 수명에 의존한다는 점이 명확히 나타난다는 장점이 있다.  
- 프로그래머가 "divisor"라는 이름을 명시적으로 타자하다 보면 divisor가 적어도 람다의 클로저만큼은 살아 있어야 한다는 점을 깨닫게 될 가능성이 크다.  
- "[&]"가 암시하는 "그 어떤 참조도 대상을 잃지 않게 해야 한다"라는 일반적인 경고보다 좀 더 구체적인 힌트이다.  



## 3. 참조가 대상을 잃는 예


```
template<typename C>
void WorkWithContainer(const C& container)
{
   auto calc1 = computeSomeValue1();
   auto calc2 = computeSomeValue2();

   auto divisor = computeDivisor(calc1, calc2);
   
   // 컨테이너에 담긴 요소들의 형식
   using std::begin;
   using std::end;
   
   
   if(std::all_of(
		begin(container), end(container),
		[&](const auto& value)
		{ return value % divisor == 0; })
		) 
	{
		...
	} 
	else
	{
		...
	}
}
```


p.234  
- 이 코드가 안전한 것은 사실이나, 그 안전성은 깨지기 쉽다.  
- 이 람다가 다른 문맥에서도 유용할(이를테면 filters 컨테이너에 하나의 함수로 추가하는 등) 것으로 생각한 어떤 프로그래머가 람다를 복사해서 그 문맥에 붙여넣을 수도 있다.  
- 그런데 그 문맥에서 divisor가 클로저보다 먼저 소멸한다면, 앞에서 살펴본 참조가 대상을 잃는 문제가 발생하게 된다.  
- 람다의 갈무리 절에 divisor의 수명을 분석해 봐야 한다는 점을 알려주는 힌트가 전혀 없으므로, 프로그래머로서는 그런 문제를 인식하기가 쉽지 않다.  
- 장기적으로 볼 때, 람다가 의존하는 지역 변수들과 매개변수를 명시적으로 나열하는 것이 더 나은 소프트웨어 공학임은 확실하다.  


- divisor와 관련된 문제를 해결하는 한 가지 방법은 기본 값 갈무리 모드를 사용하는 것이다.  
- filters에 람다를 다음과 같이 추가하면 된다.  

```
filters.emplace_back
([=](int value)
{
   return value % divisor == 0;
});
```


## 4. 기본 값 갈무리 예

- 기본 값 갈무리가 대상을 잃는 문제에 대한 특효약이 아니다.  
- 포인터를 값으로 갈무리하면 그 포인터는 람다에 의해 생성된 클로저 안으로 복사되는데, 람다 바깥의 어떤 코드가 그 포인터를 delete로 삭제하지 않는다는 보장은 없으며,
그런 일이 발생하면 포인터 복사본은 지칭 대상을 잃게 된다.  

```
class Widget
{
public:
   // 생성자 
   void addFilter() const;
   
private:
   // Widget의 필터에 쓰인다.
   int divisor;
}

void Widget::addFilter() const
{
   filters.emplace_back(
		[=](int value) { return value % divisor == 0; }
	);
}
```

- 람다는 divisor에 의존하는데, 값 갈무리 모드에서는 divisor의 값이 람다가 생성하는 클로저 안으로 복사되므로 안전하지 않겠냐라고 생각할 수 있는데 이는 잘못된 생각이다.  
- 갈무리는 오직 람다가 생성된 범위 안에서 보이는, static이 아닌 지역 변수(매개변수 포함)에만 적용된다.  
- Widget::addFilter의 본문에서 divisor는 지역 변수가 아니라 클래스의 한 자료 멤버이므로 갈무리될 수 없다.  
- 그렇지만, 만일 기본 갈무리 모드를 뜻하는 =를 제거하면 코드는 컴파일이 되지 않는다.  


```
void Widget::addFilter() const
{
   filters.emplace_back(
		// 컴파일 오류
		// divisor를 사용할 수 없음
		// error C4573: 'Widget::divisor'을(를) 사용하려면 컴파일러가 'this'를 캡쳐해야 하지만 현재 기본 캡처 모드가 이를 허용하지 않습니다.
		[](int value) { return value % divisor == 0; }
	);
}
```


- divisor를 명시적으로 갈무리하려는(값으로 갈무리하든 참조로 갈무리하든 마찬가지) 갈무리 절은 컴파일 되지 않는다.  
- divisor가 지역 변수도 아니고 매개변수도 아니기 때문이다.  

```
void Widget::addFilter() const
{
   // 컴파일 오류
   // err c3480: 'Widget::divisor': 람다 캡처 변수는 바깥쪽 함수 범위에 속해야 합니다.
   filters.emplace_back(
		// 컴파일 오류
		// divisor를 사용할 수 없음
		[divisor](int value) { return value % divisor == 0; }
	);
}
```



## 5. this 포인터


### 예 1

- 모든 비static 멤버 함수에는 this 포인터가 있으며, 클래스의 멤버 함수를 언급할때마다 그 포인터가 쓰인다.  
- 예를 들어 Widget의 임의의 멤버 함수에서 컴파일러는 내부적으로 divisor를 this->divisor로 대체한다.  
- 이 람다에서 만들어진 클로저의 유효성이 해당 Widget 객체(클로저가 가진 this 복사본의 원본에 해당하는)의 수명에 의해 제한된다.  

```
void Widget::addFilter() const
{
   filters.emplace_back(
		[=](int value) { return value % divisor == 0; }
	);
}
```

- 람다가 클로저 안에 갈무리 하는 것은 divisor가 아니라 Widget의 this 포인터이다.  
- 컴파일러는 이 코드를 마치 다음과 같은 것으로 취급한다. 


```
void Widget::addFilter() const
{
   auto currentObjectPtr = this;
   
   filters.emplace_back(
		[currentObjectPtr](int value) { return value % currentObjectPtr->divisor == 0; }
	);
}
```


### 예 2 - std::make_unique 로 생성

```
using FilterContainer = std::vector<std::function<bool(int)>>;

FilterContainer filters;


void doSomeWork()
{
   // Widget을 생성한다.
   auto pw = std::make_unique<Widget>();
   
   // Widget::divisor를 사용하는필터를 추가한다.
   pw->addFilter();
 
   ... 
}

// 여기서 Widget이 파괴된다.
// 이제 filters에는 대상을 잃은 포인터가 존재한다.
```

- 호출 시 doSomeWork 함수는 std::make_unique로 생성한 Widget 객체에 의존하는, 즉 그 Widget의 this 포인터의 복사본을 담은 필터를 생성해서 filters에 추가한다.  
- 그런데 doSomeWork가 종료되면 std::unique_ptr의 수명 관리(항목 18 참고)에 의해 그 Widget이 파괴된다.  
- 그때부터 filter는 대상을 잃은 포인터를 가진 상태가 된다.  
- 지금 이 문제는 갈무리하려는 자료 멤버의 지역 복사본을 만들어서 그 복사본을 갈무리하면 해결된다.  


```
void Widget::addFilter() const
{
   // 자료 멤버를 복사한다.
   auto divisorCopy = divisor;
   
   filters.emplace_back(
		[divisorCopy](int value)		// 복사본을 갈무리한다.
		{ return value % divisorCopy == 0; }	// 복사본을 사용한다.
	);
}

// 기본 값 갈무리 모드도 잘 작동한다.
void Widget::addFilter() const
{
   // 자료 멤버를 복사한다.
   auto divisorCopy = divisor;
   
   filters.emplace_back(
		[=](int value)				// 복사본을 갈무리한다.
		{ return value % divisorCopy == 0; }	// 복사본을 사용한다.
	);
}
```


- c++14에는 자료 멤버를 갈무리하는 더 나은 방법이 있다. 바로, 일반화된 람다 갈무리(항목 32 참고)를 사용하는 것이다.  

```
void Widget::addFilter() const
{
   filters.emplace_back(
		[divisor = divisor](int value)		// divisor를 클로저에 복사한다.  c++14
		{ return value % divisor == 0; }	// 복사본을 사용한다.
	);
}
```


## 6. 전역 범위 선언, static


- 전역 범위나 이름 공간 범위에서 정의된 객체와 클래스, 함수, 파일 안에서 static으로 선언된 객체는 객체를 람다 안에서 사용할 수는 있지만, 갈무리할 수는 없다.  

```
void addDivisorFilter()
{
   static auto calc1 = computeSomeValue1();		// 정적 변수
   static auto calc2 = computeSomeValue2();		// 정적 변수
   
   static auto divisor = computeDivisor(calc1, calc2);		// 정적 변수
   
   filters.emplace_back
   ([=](int value)						// 아무것도 갈무리 하지 않음
   {
      return value % divisor == 0; 		// 위의 정적 변수를 지칭한다.
   });
 
   ++divisor;		// divisor를 수정한다.
}
```

- 람다는 그 어떤 비정적 지역 변수도 사용하지 않으므로, 아무것도 갈무리하지 않는다.  
- 이 람다의 코드는 static 변수 divisor를 지칭한다.  
- addDivisorFilter의 각 호출의 끝에서 divisor가 증가하며, 따라서 이 함수를 통해서 filters에 추가된 람다는 이전과는 다른 행동(divisor의 새 값에 상응하는)을 보이게 된다.  
- 이 람다는 divisor를 참조로 갈무리한 것과 같으며, 이는 기본 값 갈무리 모드가 뜻하는 바와 직접적으로 모순이 된다.  
- 애초에 기본 값 갈무리 모드를 사용하지 않는다면 이처럼 오해의 여지가 큰 코드가 만들어질 위험도 사라진다.  




# 기억해 둘 사항들

- 기본 참조 갈무리는 참조가 대상을 잃을 위험이 있다.
- 기본 값 갈무리는 포인터(특히 this)가 대상을 잃을 수 있으며, 람다가 자기 완결적이라는 오해를 부를 수 있다.



# 추가 내용

## Lambda Expressions in C++

[Lambda Expressions in C++](https://docs.microsoft.com/en-us/cpp/cpp/lambda-expressions-in-cpp?view=vs-2019)  

- 각종 람다 사용 예제들


```
// Capture Clause

struct S { void f(int i); };

void S::f(int i) {
    [&, i]{};      // OK
    [&, &i]{};     // ERROR: i preceded by & when & is the default
    [=, this]{};   // ERROR: this when = is the default
    [=, *this]{ }; // OK: captures this by value. See below.
    [i, i]{};      // ERROR: i repeated
}
```


```
// variadic template example

template<class... Args>
void f(Args... args) {
    auto x = [args...] { return g(args...); };
    x();
}
```

```
// Generalized capture (C++ 14)

pNums = make_unique<vector<int>>(nums);
//...
      auto a = [ptr = move(pNums)]()
        {
           // use ptr
        };
```

```
// Parameter List

auto y = [] (int first, int second)
{
    return first + second;
};

auto y = [] (auto first, auto second)
{
    return first + second;
};
```


```
// Exception Specification

// throw_lambda_expression.cpp
// compile with: /W4 /EHsc
int main() // C4297 expected
{
   []() noexcept { throw 5; }();
}
```


```
// Return Type

auto x1 = [](int i){ return i; }; // OK: return type is int
auto x2 = []{ return{ 1, 2 }; };  // ERROR: return type is void, deducing
                                  // return type from braced-init-list is not valid
```

```
// static

void fillVector(vector<int>& v)
{
    // A local static variable.
    static int nextValue = 1;

    // The lambda expression that appears in the following call to
    // the generate function modifies and uses the local static
    // variable nextValue.
    generate(v.begin(), v.end(), [] { return nextValue++; });
    //WARNING: this is not thread-safe and is shown for illustration only
}
```


```
// constexpr lambda expressions


// Visual Studio 2017 version 15.3 and later (available with /std:c++17): A lambda expression may be declared as constexpr or 
// used in a constant expression when the initialization of each data member that it captures or 
// introduces is allowed within a constant expression.
int y = 32;
auto answer = [y]() constexpr
{
    int x = 10;
    return y + x;
};

constexpr int Increment(int n)
{
    return [n] { return n + 1; }();
}


// A lambda is implicitly constexpr if its result satisfies the requirements of a constexpr function:
auto answer = [](int n)
{
    return 32 + n;
};

constexpr int response = answer(10);


// If a lambda is implicitly or explicitly constexpr, conversion to a function pointer produces a constexpr function:
auto Increment = [](int n)
{
    return n + 1;
};

constexpr int(*inc)(int) = Increment;
```

***


[[C++14] Generalized lambda capture](http://sweeper.egloos.com/3148118)  
[[TR1] lambda #1](http://sweeper.egloos.com/3015035)  
[Lambda expressions (since C++11)](https://en.cppreference.com/w/cpp/language/lambda)  
[Lambda expressions vs. function objects](https://docs.microsoft.com/en-us/cpp/cpp/lambda-expression-syntax?view=vs-2019)  
[Examples of Lambda Expressions](https://docs.microsoft.com/en-us/cpp/cpp/examples-of-lambda-expressions?view=vs-2019)  
[Modern (Effective) C++ - Avoid default capture modes](http://cppatomic.blogspot.com/2018/03/modern-effective-c-avoid-default.html)  
***
