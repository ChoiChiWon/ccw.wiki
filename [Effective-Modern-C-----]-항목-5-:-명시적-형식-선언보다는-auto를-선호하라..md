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

형식 연역 = Type Deduction (타입 추론)  
타입명이 지나치게 긴 경우 가독성에 어려움이 있는데 이 경우 auto를 사용하여 간결하게 표현할 수 있다.  
c++14의 경우 람다의 매개 변수 타입에 auto를 사용할 수 있다.  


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

## 4. 형식 단축(type shortcut)

p.42

### # 본문 내용
auto의 장점이 변수 초기화 누락을 방지하고 장황한 변수 선언을 피하는 것,  
그리고 클로저를 직접 담는 것에서 그치는 것은 아니다. 또 다른 한 장점은,  
내가 "형식 단축(type shortcut)"이라고 부르는 것과 관련된 문제를 피할 수 있다는 것이다.  

```
# 예

void Test()
{
     std::vector<int> v;
	
     // warning C4267: '초기화 중': 'size_t'에서 'unsigned int'(으)로 변환하면서 데이터가 손실될 수 있습니다.
     unsigned sz = v.size();
	
     // std::vector<int>::size_type;
     // using size_type = typename _Mybase::size_type;
}
```

### # 본문 내용
v.size()의 공식적인 반환 형식은 std::vector<int>::size_type이다.
std::vector<int>::size_type 형식은 부호 없는 정수 형식이다.
예를 들어 32비트 windows에서 unsigned와 std::vector<int>::size_type은 같은 크기이지만,
64비트 windows에서는 unsigned가 32비트인 반면 std::vector<int>::size_type은 64비트이다.


## 5. 명시적 선언과 그 실제 활용에서의 형태가 다른 경우

p.43 ~ p.44


### # 본문 내용
std::unordered_map의 키 부분이 const라는 점을 기억한다면 이 코드의 문제점을 찾아 낼 수 있을 것이다.  
키 부분이 const이므로, 해시 테이블(std::unordered_map이 바로 해시 테이블이다)에 담긴  
std::pair의 형식은 std::pair<std::string, int>가 아니라 std::pair<const std::string, int>이다.  
그런데 이는 루프 위의 변수 p에 대해 선언된 형식과는 다르다. 그래서 컴파일러는   
std::pair<const std::string, int> 객체들 (즉, 해시 테이블에 담긴 객체들)을 어떻게든  
std::pair<const std::string, int> 객체들(p의 선언된 형식에 해당하는)로 변환하려 든다.  
루프의 각 반복에서, 컴파일러는 p를 묶고자 하는 형식의 임시 객체츨 생성하고, m의 각 객체를 복사하고,  
참조 p를 그 임시 객체에 묶음으로써 그러한 변환을 실제로 수행한다.  
그 임시 객체는 루프 반복의 끝에서 파괴된다.   

```
# 예
void Test()
{
     std::unordered_map<std::string, int> m;

     // std::unordered_map의 키는 const이나 그냥 std::string로 선언
     // 임시 객체를 생성하고 복사하고 루프의 마지막에 임시 객체 파괴하는 일들이 일어남
     for(const std::pair<std::string, int>& p : m)
     {
         std::cout << p.second << std::endl;
     }

     // auto 사용
     for(const auto& p : m)
     {
         std::cout << p.second << std::endl;
     }
}
```

### # 본문내용

p의 주소를 취하면 실제로 m 안의 한 요소를 가리키는 포인터를 얻게 된다는 점이다.  
auto를 사용하지 않는 코드에서는 임시 객체를 가리키는 포인터를 얻게 될 뿐이다.  
그 포인터가 가리키는 것은 루프의 각 반복의 끝에서 파괴되어 버린다.  

std::vector<int>::size_type을 사용해야 하는 지점에서 unsigned를 사용하는 예와  
std::pair<const std::string, int>라고 지정해야 하는 지점에서 std::pair<std::string, int>를  
지정하는 예는 형식을 명시적으로 지정하면 원하지도, 기대하지도 않은 암묵적 변환이 일어날 수 있음을 잘 보여준다.  
대상 변수의 형식을 auto로 지정하면 선언할 변수의 형식과 그 변수의 초기화에 쓰이는  
표현식의 형식 불일치 문제를 걱정할 필요가 없다.  


# 기억해 둘 사항들

1. auto 변수는 반드시 초기화해야 하며, 이식성 또는 효율성 문제를 유발할 수 있는 형식 불일치가
발생하는 경우가 거의 없으며, 대체로 변수의 형식을 명시적으로 지정할 때보다 타자량도 더 적다.

2. auto로 형식을 지정한 변수는 항목 2와 항목 6에서 설명한 문제점들을 겪을 수 있다.


# 추가 내용

## 1. auto 타입 추론 및 c++17에서의 list initialization 초기화 변화

http://sweeper.egloos.com/3201343

-. 항목7과 연관된 내용

### 1-1. C++11에서의 auto 타입 추론

C++에서는 다음과 같은 방법들로 변수를 초기화할 수 있다.  
default 초기화 : int i;  
value 초기화 : std::string str{"abc"};  
direct 초기화 : std::string str("abc");  
copy 초시화 : std::string str = "abc";  
list 초기화 : std::string str { 'a', 'b', 'c' };  
aggregate 초기화 : T object = { arg1, arg2 }; char[4] = { 'a', 'b', 'c' };  
reference 초기화 : char& c = s[0];  

C++11에서 braced-init-list라 불리우는 일반화된 문법을 통한 초기화 방법이 소개되었고,   
braced-init-list를 통한 초기화를 list initialization이라 부른다.  
List initialization은 크게 두 가지 형태로 제공될 수 있다.  
direct list initialization : T object { arg1, arg2 };  
copy list initialization : T object = { arg1, arg2 };  


C++11까지는 위 두 가지 방법이 동일한 형태로 타입 추론되었으며, 아래 예제 코드는 아무런 문제가 없었다.  

// direct list initialization => class std::initializer_list<int>  
auto a { 1234, 5678 };  

// copy list initialization => class std::initializer_list<int>  
auto b = { 1234, 5678 };  


### 1-2. C++17에서의 변화

C++17에서는 위의 규칙이 다음과 같이 변경되었다.  
direct list initialization의 auto 타입 추론은 요소가 하나일 때만 T로 추론되고, 나머지는 모두 ill-formed  
copy list initialization의 auto 타입 추론은 요소들이 모두 같은 타입일 때 class std::initialier_list<T>로 추론되고,   
요소들의 타입이 서로 다를 경우 ill-formed  

즉, 위 C++11의 예제를 C++17 환경에서 컴파일하면 아래와 같은 결과가 나온다.  

// direct list initialization => int  
auto a { 1234 };  
 
// error C3518: 'b': direct-list-initialization 컨텍스트에서 'auto'에 대한 형식은 하나의 이니셜라이저 식에서만 추론할 수 있습니다.  
auto b { 1234, 5678  };  
 
// copy list initialization => class std::initializer_list<int>  
auto c = { 1234, 5678 };  

a 변수의 경우 direct list initialization에 적법하기에, int로 제대로 타입 추론이 되었지만,   
b의 경우 요소 수가 하나보다 많기에 ill-formed 처리되어, 위와 같은 컴파일 에러가 발생하는 것이다.  

```
# 예
static void Test()
{
     // direct list initialization => int
     auto a { 1234 };
	
     // copy list initialization => int
     auto b = { 1234 };
	
     // 컴파일 에러
     // error C3518: 'a': direct-list-initialization 컨텍스트에서 'auto'에 대한 형식은 하나의 이니셜라이저 식에서만 추론할 수 있습니다.
     // c++11 버전에서는 컴파일 성공
     // c++17 버전에서는 컴파일 에러
     auto c { 1234, 5678 };

     // copy list initialization => class std::initializer_list<int>
     auto d = { 1234, 5678 };
	
     // 컴파일 에러
     // error C3535: 'auto'의 형식을 'initializer list'에서 추론할 수 없습니다.
     // error C2398: 요소 '2': 'double'에서 'int'(으)로의 변환에는 축소 변환이 필요합니다.
     auto e = { 1234, 5.678f };
}
```


## 2. decltype과 auto 반환

-. 항목3과 연관된 내용  

http://sweeper.egloos.com/3148281


decltype은 declared type(선언된 형식)의 줄임말로써, 주어진 이름이나 표현식의 구체적인 타입을 알려주는 키워드이다.  
TR1부터 도입된 decltype은 주로 주어진 템플릿 인자에 기반한 generic programming의 어려움을 해소하기 위해 도입되었다.  
auto가 값에 상응하는 타입을 추론시켜주는 키워드라면,  
decaltype은 값으로부터 타입을 추출해 낼 수 있는 키워드라고 생각하면 된다.  


### 2-1. decltype과 auto 반환 in C++11

C++11(VS2013)부터 auto 타입 반환이 가능해지고 trailing return type(후행 반환 형식)으로 decltype을 사용함으로써,   
템플릿 함수의 auto 반환이 상당히 유연해지고 자유로워졌다.  

```
// auto 반환함수와 후행 반환 형식으로 int 사용  
auto add_function(int a, int b) -> int  
{  
     return a + b;  
}  
 
// auto 반환과 후행 반환 형식으로 decltype()을 사용  
template <typename T, typename U>  
auto add_template(T&& x, U&& y) -> decltype(std::forward<T>(x) + std::forward<U>(y))  
{  
     return std::forward<T>(x) + std::forward<U>(y);  
}  
 
// BUILDER의 makeObject() 반환 형식으로부터 자유로워짐  
template <typename TBuilder>  
auto MakeAndProcessObject(const TBuilder& builder) -> decltype(builder.makeObject())  
{  
    auto val = builder.makeObject();  
    // process...  
    return val;  
}  
```

C++11에서 auto 반환 함수는 반드시 후행 반환 형식을 지정해 주어야 하며,  
특히 템플릿 함수들의 경우 타입을 템플릿 인자들로부터 추론해야 하므로 decltype을 활용하지 않으면,  
컴파일 단계에서 auto 반환 형식을 재대로 추론하지 못해 컴파일 에러가 발생하게 된다.  

error: 'add_template' function uses 'auto' type specifier without trailing return type  
 auto add_template(T x, U y)// -> decltype(x + y)  


### 2-2. auto 반환 in C++14

C++14(VS2015)부터는 auto 반환시 후행 반환 형식을 지정해 주지 않아도 컴파일 에러없이 반환 타입을 추론해 준다.  
즉, C++11에서 그랬듯 일일히 후행 반환 형식을 써주지 않아도 되는 것이다.  

```
template <typename T, typename U>    
auto add_template(T&& x, U&& y) // -> decltype(std::forward<T>(x) + std::forward<U>(y))  
{  
    return std::forward<T>(x) + std::forward<U>(y);      
}  
 
auto add_function(int a, int b) // -> decltype(a+b)  
{  
    return a + b;  
}  
 
template <typename TBuilder>  
auto MakeAndProcessObject(const TBuilder& builder)  // -> decltype(builder.makeObject())  
{  
    auto val = builder.makeObject();  
    // process...  
    return val;  
}  
 
struct Builder  
{  
    static std::string makeObject() { return std::string("hello"); }  
};  
 
int main()
{
    add_template(1, 2);
    add_function(1, 2);
   
    // a is std::string type
    Builder builder;
    auto a = MakeAndProcessObject(builder);
}
```
