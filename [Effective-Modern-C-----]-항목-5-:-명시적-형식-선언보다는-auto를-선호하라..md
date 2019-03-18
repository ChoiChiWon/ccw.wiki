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


# 기억해 둘 사항들

# 추가 내용