# 내용

## 1. enum을 포함하는 범위

- "범위 없는 enum(unscoped enum)"은 그 범위에 같은 이름이 있으면 안 된다.
- c++11의 새로운 열거형인 "범위 있는 enum(scoped enum)"에서는 그러한 이름 누수가 발생하지 않는다.


```
@ 예 - unscoped enum

void Test()
{
   enum Color { block, white, red };

   // 오류! 이 범위에 이미 white가 선언되어 있음
   // errorC2365: 'white': 재정의: 이전 정의는 '열거자'입니다.
   auto white = false;
}
```

```
@ 예 - scoped enum
void Test()
{
   enum class Color { block, white, red };

   // ok: 이 범위에 다른 "white"는 없음
   auto white = false;

   // 오류! 이 범위에 "white"라는 이름의 열거자가 없음
   Color c = white;

   // ok
   Color c = Color::white;

   // ok
   auto c = Color::wihte;
}
```


## 2. scoped enum 장점 - 형식 적용

- 그 열거자들에 형식이 휠씬 강력하게 적용된다는 점이다.
- unscoped enum의 열거자들은 암묵적으로 정수 형식으로 변환된다.(그리고 정수 형식으로부터 암묵적으로 부동소수점 형식으로 변환된다.)


```
@ 예 - unscoped enum

void Test()
{
   enum Color { block, white, red };

   // x의 소인수들을 돌려주는 함수
   std::vector<std::size_t> primeFactors(std::size_t x);

   Color c = red;

   // Color를 double과 비교(!)
   // enum을 정수형식과 비교하는 상황이 발생한다.
   if (c < 14.5)
   {
      auto factors = primeFactors(c);
   }
}
```

```
@ 예 - scoped enum

void Test()
{
   enum class Color = { block, white, red };

   Color c = Color::red;

   // 오류
   // Color와 double를 비교할 수 없음
   // error C2678: 이항 '<': 왼쪽 피연산자로 'Color' 형식을 사용하는 연산자가 없거나 허용되는 변환이 없습니다.
   if (c < 14.5)
   {
      // 오류
      // std::size_t를 기대하는 함수에 Color를 전달할 수 없음
      auto factors = primeFactors(c);
   }
}
```


## 3. scoped enum 장점 - 전방 선언(forward declaration)이 가능

- 열거자들을 지정하지 않고 열거형 이름만 미리 선언할 수 있다.
- c++98에서 컴파일러는 최적화를 위해 오직 enum 정의(모든 열거자가 나열된)만 지원하고 enum 선언은 허용하지 않는다
- enum을 전방 선언 할 수 없으면 컴파일 의존 관계가 늘어난다.  
-- 의존도가 높은 헤더 파일에 enum이 포함되었다고 했을 때 새 열거자를 추가하면 시스템 전체를 다시 컴파일해야 한다.
- 전방선언으로 선언했을 때 enum을 담은 헤더는 다시 컴파일할 필요가 없다.

```
enum class Status;	// 전방 선언

void continueProcessiong(Status s);	// 전방 선언된 enum 사용
```


- scoped enum의 바탕 형식은 컴파일러가 언제라도 알 수 있으며, 바탕 형식은 기본적으로 int이다.

```
enum class Status;	// 바탕 형식은 int

// 그 기본 형식이 마음에 들지 않는다면 다른 형식을 명시적으로 지정하면 된다.
// Status의 바탕 형식은 std::unit32_t
// 어떤 방식이든, 컴파일러는 밤위 있는 enum의 열거자들의 크기를 미리 알게 된다.
enum class Status: std::uint32_t;	
```



## 4. unscoped enum이 유용한 상황

- c++11의 std::tuple 안에 있는 필드들을 지칭할 때 유용하다.

```
@ 예 - std::tuple에서 필드의 의미를 알기 힘들 때

using UserInfo =
   std::tuple<std::string,		// 사용자 이름
	          std::string,		// 이메일 주소
			  std::size_t>;		// 평판치

			  
UserInfo uInfo;

// 필드 1의 값을 앋는다.
// 해당 필드가 무엇을 뜻하는지 바로 알기 힘들다.
auto val = std::get<1>(uInfo);	
```

```
@ 예 - unscoped enum으로 필드 이름 연관

// unscoped enum으로 필드 번호를 필드 이름에 연관시키면 그런 것들을 일일이 기억할 필요가 없다.
enum UserInfoFields { uiName, uiEmail, uiReputation };

UserInfo uInfo;

// std::get<1> 보다 직관적이다.
// UserInfoFields에서 std::size_t(std::get이 요구하는 형식)로의 암묵적 변환이 일어난다.
auto val = std::get<uiEmail>(uInfo);
```

```
@ 예 - scoped enum

enum class UserInfoFields { uiName, uiEmail, uiReputation };

UserInfo uInfo;

// scoped enum은 형변환을 명시적으로 해줘야 하기 때문에 코드가 길어지고 직관성이 떨어진다.
auto val = std::get<static_cast<std::size_t>(UserInfoFields::uiEmail)>(uInfo);
```


## 5. scoped eunum template 사용 예

p.77
std::get은 하나의 템플릿이며, 여기에 넘겨주는 것은 함수 인수가 아니라 템플릿 인수다(괄호가 아니라 꺽쇠를 사용했음을 주목할 것).
따라서 열거자를 std::size_t로 변환하는 함수는 그 결과를 컴파일 도중에 산출해야 한다. 항목 15에서 설명하겠지만,
그러려면 그 함수는 반드시 constexpr 함수이어야 한다.
좀 더 정확하게 말하면 그러한 함수는 constexpr 함수 템플릿이어야 한다.
그 어떤 종류의 enum에 대해서도 작동해야 하기 때문이다. 그리고 만일 그러한 일반화를 시도한다면, 반환 형식도 일반화할 필요가 있다.
즉, std::size_t를 돌려주는 것이 아니라 enum의 바탕 형식을 돌려주어야 한다. 
이 부분은 std::underlying_type 형식 특질을 사용하면 된다. 마지막으로, 그 함수는 noexcept(항목14)로 선언해야 한다.
결코 예외를 던지지 않을 것을 알고 있기 때문이다.

다음은 이상의 사항들을 모두 고려해서 만든, 임의의 열거자 하나를 받아서 그 값을 컴파일 시점 상수로서 돌려주는 함수 템플릿 toUType이다.

```
@ 예

tempate<typename E>
constexpr typename std::underlying_type<E>::type
	toUType(E enumerator) noexcept
{
	return
		static_cast<typename
					std::underlying_type<E>::type>(enumerator);
}
```

```
@ 예 - std::underlying_type_t 사용 c++14

// c++14에서는 typename std::underlying_type<E>::type을 
// 깔끔한 std::underlying_type_t(항목 9 참고)로 대체해서 toUType을 더욱 단순화할 수 있다.
tempate<typename E>
constexpr std::underlying_type_t<E>
	toUType(E enumerator) noexcept
{
	return static_cast<std::underlying_type_t<E>>(enumerator);
}
```

```
@ 예 - auto 적용 c++14

template<typename E>
constexpr auto
   toUType(E enumerator) noexcept
{
   return static_cast<std::underlying_type_t<E>>(enumerator);
}


// 어떤 형태로 구현했든, toUType을 이용하면 튜플의 한 필드에 다음과 같이 접근할수 있다.

// auto val = std::get<toUType(UserInfoFields::uiEmail)>(uInfo);

// 범위 없는 enum을 사용할 때보다는 여전히 타자량이 많지만, 
// 그래도 이름공간 오염을 피하고 열거자들과 관련된 의도치 않은 변환이 방지된다는 장점이 있다.
```


# 기억해 둘 사항들

- c++98 스타일의 enum을 이제는 범위 없는 enum이라고 부른다.
- 범위 있는 enum의 열거자들은 그 안에서만 보인다. 이 열거자들은 오직 캐스팅을 통해서만 다른 형식으로 변환된다.
- 범위 있는 enum과 범위 없는 enum 모두 바탕 형식 지정을 지원한다. 범위 있는 enum의 기본 바탕 형식은 int이다.
  범위 없는 enum에는 기본 바탕 형식이 없다.
- 범위 있는 enum은 항상 전방 선언이 가능하다. 범위 없는 enum은 해당 선언에 바탕 형식을 지정하는 경우에만 선언이 가능하다.



# 추가 내용

## enum class 참고 사이트

- [[C++11] enum과 enum class](https://unikys.tistory.com/376)
- [Better types in C++11 - nullptr, enum classes (strongly typed enumerations) and cstdint](https://www.cprogramming.com/c++11/c++11-nullptr-strongly-typed-enum-class.html)
- [Enumeration declaration](https://en.cppreference.com/w/cpp/language/enum)
- [enum class -- scoped and strongly typed enums](http://www.stroustrup.com/C++11FAQ.html#enum)
***


## std::underlying_type

- 열거형 형식에 대한 내부 정수 계열 형식을 생성
- Defined in header <type_traits> 

```
template< class T >
struct underlying_type;		// (since C++11) 
```

- If T is a complete enumeration type, provides a member typedef type that names the underlying type of T.  
- Otherwise, the behavior is undefined. 	(until C++20)  
- Otherwise, if T is not an enumeration type, there is no member type. Otherwise (T is an incomplete enumeration type), the program is ill-formed. (since C++20)  


```
@ 예
#include <iostream>
#include <type_traits>
 
enum e1 {};
enum class e2: int {};
 
int main() {
    bool e1_type = std::is_same<
        unsigned
       ,typename std::underlying_type<e1>::type
    >::value; 
 
    bool e2_type = std::is_same<
        int
       ,typename std::underlying_type<e2>::type
    >::value;
 
    std::cout
    << "underlying type for 'e1' is " << (e1_type?"unsigned":"non-unsigned") << '\n'
    << "underlying type for 'e2' is " << (e2_type?"int":"non-int") << '\n';
}

Output: 
underlying type for 'e1' is unsigned
underlying type for 'e2' is int
```


- [cppreference.com](https://en.cppreference.com/w/cpp/types/underlying_type)
- [underlying_type 클래스](https://docs.microsoft.com/ko-kr/cpp/standard-library/underlying-type-class?view=vs-2017)
***