# 정의

변수를 정의할 때 명시적으로 형을 지정하지 않고 컴파일 때 자동으로 결정해주는 키워드

# 내용

## 1. auto 변수의 형식은 해당 초기치로부터 연역되므로, 반드시 초기치를 제공해야 한다.

p.40

-. 선언과 동시에 초기화되어야 한다.

```
# 예 1
void Test()
{
   // 컴파일 에러
   // auto로 선언하면 반드시 초기화가 되어야 한다.
   // error C3531: 'a' 형식에 'auto'이(가( 포함된 기호에는 이니셜라이저가 있어야 합니다.
   auto a;
	
   // ok
   auto b = 0;
}
```

```
// 클래스 내부에서 auto 사용
Class	TestAuto
{
public:

   // ok
   // 리턴값이 명시적 값이 있기 때문에
   auto func() {}
   auto func1() { return 1; }
   auto func2() { return nullptr; }
	
   // 컴파일 에러
   // error C3533: 매개 변수에 'auto'이(가) 포함된 형식을 포함할 수 없습니다.
   //void func3(auto a) {}
	
private:

     // 컴파일 에러
     // error C2853: 'inx': 비정적 데이터 멤버는 'auto'가 포함된 형식을 포함할 수 없습니다.
     //auto inx;
     //auto inx2 = 0;
}
```

## 2. auto는 형식 연역을 사용하므로(항목 2 참고), 예전에는 컴파일러만 알던 형식을 지정할 수 있다.

p.41

-. 형식 연역 = Type Deduction (타입 추론)
-. 타입명이 지나치게 긴 경우 가독성에 어려움이 있는데 이 경우 auto를 사용하여 간결하게 표현할 수 있다.
-. c++14의 경우 람다의 매개 변수 타입에 auto를 사용할 수 있다.


```
# 예

void Test()
{
     // 타입을 auto로 변경하여 간결하게 선언
     auto derefUPLess = [] (const std::unique_ptr<Widget>& p1,
                         const std::unique_ptr<Widget>& p2)
     {
          return *p1 < *p2;
     }

     // c++14부터 람다 인자 auto를 사용해 간결히 표현
     auto derefUPLess = [] (const auto& p1, const auto& p2)
     {
         return *p1 < *p2;
     }
	
     int a, b;
     auto c = derefUPLess(&a, &b);
}


// 반복자(iterator)의 역참조를 통해 초기화되는 지역 변수
template <typename It>
void dwim(It b, It e)
{
     for(; b != e; ++b)
     {
         typename std::iterator_traits<It>::value_type currValue = *b;
     }
}

template <typename It>
void dwim(It b, It e)
{
     for(; b != e; ++b)
     {
         // auto 사용 
         auto currValue = *b;
     }
}
```

## 3. std::function vs auto

p.41

### 본문 내용
std::function을 사용하는 것과 auto를 사용하는 것 사이에는, 전자의 경우 구문이 장황하고
매개변수 형식들을 반복해서 지정해야 한다는 외견상의 차이보다 더 중요한 차이가 있다.
auto로 선언된, 그리고 클로저를 담는 변수는 그 클로저와 같은 형식이며, 따라서 그 클로저에 요구되는 
만큼의 메모리만 사용한다. 그러나 클로저를 담는 std::function으로 선언된 변수의 형식은
std::function 템플릿의 한 인스턴스이며, 그 크기는 임의의 주어진 서명에 대해 고정되어 있다.
그런데 그 크기가 요구된 클로저를 저장하기에 부족할 수도 있으며, 그런 경우 std::function은 
힙 메모리를 할당해서 클로저를 저장한다. 결과적으로, 대체로 std::function 객체는
auto로 선언된 객체보다 메모리를 더 많이 소비한다. 그리고 인라인화(inlining)를 제한하고
간접 함수 호출을 산출하는 구현 세부사항 때문에, std::function 객체를 통해서 
클로저를 호출하는 것은 거의 항상 auto로 선언된 객체를 통해 호출하는 것보다 느리다.
다른말로 하면, 일반적으로 std::function 접근방식은 auto 접근방식보다 메모리와 시간을 더 많이 소비한다.

### std::function
일반화된 함수 포인터 템플릿.
std::function 객체는 호출 가능한 객체를 지정 할 수 있다.
함수 포인터와는 다르게 함수객체, 람다, std::bind 등을 가리킬 수 있다.


### 정리
std::function은 모든 종류의 함수 객체를 담을 수 있는 템플릿인데
모든 함수 객체를 가리킬 수 있어야 하기 때문에 모든 함수형 객체에 필요한 메모리 공간을 확보해 둔다.
이는 구체적인 함수(클로저/타입)보다 더 많은 메모리를 소비한다.
또한 여러 함수 객체의 호출 방식이 서로 다르기 때문에 std::function 템플릿 클래스인 함수객체
호출 시간이 구체적인 함수를 호출하는 시간보다 오래 걸린다.
auto는 해당 함수 객체의 구체적인 타입으로 추론하여 처리(컴파일시)하므로
저장공간과 호출 수행시간에 더 이점이 있다.


```
# 예

void Test()
{
     auto derefUPLess = [] (const auto& p1, const auto& p2)
     {
         return *p1 < *p2;
     }

     std::function<bool(const std::unique_ptr<Widget>&, 
         const std::unique_ptr<Widget>&)>
         derefUPLess = [] (const std::unique_ptr<Widget>& p1,
         const std::unique_ptr<Widget>& p2)
     {
         return *p1 < *p2;
     }
}
```


# 기억해 둘 사항들

# 추가 내용