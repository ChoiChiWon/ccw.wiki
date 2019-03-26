# 내용

## 1. 별칭 선언(alias declaration)

- 구문
     using identifier = type;

- 설명  
    -- identifier : 별칭 이름입니다.  
    -- type       : 별칭을 만들 형식 식별자입니다.  

```
@ 예
typedef
	std::unique_ptr<std::unordered_map<std::string, std::string>>
	UPtrMapSS;
	
using UPtrMapSS =
	std::unique_ptr<std::unordered_map<std::string, std::string>>
	

@ 사용 예	
void Test()
{
   // FP는 int 하나와 const std::string& 하나를 받고 
   // 아무것도 돌려주지 않는 함수와 동의어
   typedef void(*FP)(int, const std::string&);	   // typedef

   // 위와 같은 의미
   using FP = void(*)(int, const std::string&);	   // 별칭 선언
}	
```


## 2. 별칭 템플릿(alias templates)

- typedef는 템플릿화할 수 없지만 별칭 선언은 템플릿화 할 수 있다.
- 템플릿화된 별칭 선언을 별칭 템플릿(alias templates)이라고 부른다.
- 템플릿화가 가능한 덕분에, c++98에서는 템플릿화된 struct 안에 내포된 typedef들을 활용하는 편법을
  동원해야 표현할 수 있었던 것들을 c++11에서는 좀 더 직접적으로 표현할 수 있다.

  
```
@ 예

// using 사용
template<typename T>
using MyAllocList = std::list<T, MyAlloc<T>>;

MyAllocList<Widget> lw;


// typedef 사용
template<typename T>
struct MyAllocList
{
	typedef std::list<T, MyAlloc<T>> type;
};

MyAllocList<Widget>::type lw;
```


## 3. template에서의 typename vs using 사용

- 템플릿 매개변수로 지정된 형식의 객체들을 담는 연결 목록을 생성하려는 목적으로 템플릿 안에서 typedef를
  사용하려 한다면, typedef 이름 앞에 typename을 붙여야 한다.
- c++ 규칙중 의존적 형식의 이름 앞에는 반드시 typenam을 붙여야 한다.
- 별칭 템플릿으로 정의하면 typename을 붙일 필요가 없다.

  
```
@ 예 : typename

template<typename T>
class Widget
{
private:
   // Widget<T>에는 MyAllocList<T> 형식의 자료 멤버가 있다.
   typename MyAllocList<T>::type list;
}


@ 예 : MyAllocList를 별칭 템플릿(using)으로 정의하면 typename을 붙일 필요가 없다.

template<typename T>
using MyAllocList = std::list<T, MyAlloc<T>>;

template<typename T>
class Widget
{
private:
   MyAllocList<T> list;	// "typename" 없음, "::type" 없음
};
```

- 컴파일러가 Widget 템플릿을 처리하는 과정에서 MyAllocList<T>가 쓰인(즉, 별칭 템플릿의 용례) 부분에 도달했을 때, 
  컴파일러는 그 MyAllocList<T>가 형식의 이름임을 이미 알고 있다. 
- MyAllocList가 형식 템플릿이므로, MyAllocList<T>는 반드시 형식의 이름이어야 하기 때문이다.
- 즉, MyAllocList<T>는 비의존적 형식(non-dependent type)이며, 따라서 typename 지정자를 붙일 필요가 없고 붙여서도 안 된다.

- Widget 템플릿 안에서 MyAllocList<T>::type(즉, 내포된 typedef의 용례)을 만난 컴파일러는 그것이 형식의 이름임을 확신하지 못한다.
- 왜냐하면 MyAllocList의 어떤 특수화(specialization)에서 MyAllocList<T>::type이 형식 이외의 어떤 것을 지칭할 가능성이 남아 있기 때문이다. 


## 4. template 특수화 


```
class Wine {...};

// T가 Wine의 경우에 대한 MyAllocList의 특수화
template<>
class MyAllocList<Wine>
{
private:
   enum class WineType
   {
      White, Red, Rose;
   }
   
   WineType type;	// 이 클래스에서 type은 자료 멤버임
}
```

- 이 경우 MyAllocList<WIne>::type은 형식을 지칭하지 않는다.
- Wine으로 Widget을 인스턴스화하면 Widget 템플릿 안의 MyAllocList<T>::type은 형식이 아니라 자료 멤버를 지칭한다. 
- 따라서 Widget 템플릿 안에서 MyAllocList<T>::type이 형식을 지칭하는지는 전적으로 T가 무엇인지에 의존한다. 
- 이 때문에, 그것이 형식임을 컴파일러가 안심하고 받아들이게 하기 위해서는 반드시 typename을 붙여 주어야 한다.



## 5. 형식 특질(type trait)


- 형식 특질은 <type_traits> 헤더 안에 있는 일단의 템플릿들을 말한다. 
- <type_traits> 헤더에 여러 형식 특질(type trait)들이 있는데 하나의 예측 가능한 인터페이스를 제공한다.
- 변환을 적용하고자 하는 형식 T가 주어졌을 때, 변환을 적용한 결과로 나온 형식은 항상 std::변환<T>::type이다.

```
std::remove_const<T>::type		// const T를 T로 변환

std::remove_reference<T>::type	// T&나 T&&를 T로 변환

std::add_lvalue_reference<T>::type		// T를 T&로 변환
```

- 템플릿 안의 형식 매개변수에 그 접미어를 붙인다면(실제 응용에서는 항상 그런 식으로 형식 특질을 사용한다.) 
  그 앞에 typename도 반드시 붙여야 한다.
- c++11의 형식 특질들이 모두 템플릿화된 struct 안에 내포된 typedef들로 구현되었다는 사실 때문에 필요한 것이다.

- c++11의 모든 형식 변환에 대한 별칭 템플릿 버전들을 c++14에 포함시켰다
- c++11에 있는 std::변환<T>::type 형태의 각 형식 특질에 대해, c++14에서는 std::변환_t 형태의 별칭 템플릿이 있다.


```
@ 예

std::remove_cost<T>::type	// c++11: const T -> T
std::remove_const_t<T>		// 해당 c++14 버전

std::remove_reference<T>::type	// c++11: T&/T&& -> T
std::remove_reference_t<T>		// 해당 c++14 버전

std::add_lvalue_reference<T>::type	// c++11: T -> T&
std::add_lvalue_reference_t<T>	// 해당 c++14 버전


template<class T>
using remove_const_t = typename remove_const<T>::type;

template<class T>
using remove_reference_t = typename remove_reference<T>::type;

template <class T>
using add_lvalue_reference_t =
	typename std::add_lvalue_reference<T>::type;
```


# 기억해 둘 사항들

- typedef는 템플릿화를 지원하지 않지만, 별칭 선언은 지원한다.
- 별칭 템플릿에서는 "::type" 접미어를 붙일 필요가 없다. 
  템플릿 안에서 typedef를 지칭할 때에는 "typename" 접두서를 붙여야 하는 경우가 많다.
- c++14는 c++11의 모든 형식 특질 변환에 대한 별칭 템플릿들을 제공한다.


# 추가 내용

## 별칭 선언(alias declaration)

- typedef가 타입을 짧게 축약(abbreviation)하는 것에 가깝다면, using 타입 별칭은 선언(alias declaration)하는 것에 가깝다 할 수 있다.
- type-id가 짧을 경우엔 가독성이 비슷하다 할 수 있는데, 이게 길어지면 길어질수록 using 키워드의 가독성이 더 좋아진다.

```
@ 예
// C++ 11
// 중간의 "="가 delimeter 역할을 해주어 가독성 증가
using fmtfl = std::ios_base::fmtflags;
using UserMap = std::unordered_map<int, std::string>>;
 
// C++ 03
typedef std::ios_base::fmtflags fmtfl;
typedef std::unordered_map<int, std::string>> UserMap;
```

```
@ 예 : template 가독성

// 템플릿 별칭이 직접적으로 불가했기에, 템플릿 구조체안으로 별칭을 숨겨야했다.
template <typename T>
struct xvector
{
    typedef vector<T, xallocator<T>> type;
};
 
// public 별칭에 접근해야지만 목적 달성
xvector<int>::type idList { 1, 2, 3 };

// xvector를 많이 쓰면 쓸수록 ::type을 매번 쳐줘야 함은 물론이고,  
// xvector<T>::type이 또 다른 파라미터로 쓰일 땐 코드 가독성이 상당히 떨어지게 된다.

// 별도의 allocating 방식을 사용하는 xallocator 할당자가 존재함을 가정
template <typename T>
using xvector = vector<T, xallocator<T>>;
 
xvector<int> idList { 1, 2, 3 };
```
   
- [[C++11] Type alias declaration - using](http://sweeper.egloos.com/3203908)  
- [Type alias, alias template (since C++11)](https://en.cppreference.com/w/cpp/language/type_alias)  
- [별칭 및 typedef(C++)](https://docs.microsoft.com/ko-kr/cpp/cpp/aliases-and-typedefs-cpp?view=vs-2017)  
- [Item 9: alias 선언(using 사용)이 typedef 보다 좋아요](https://github.com/abiles/gameServer2015/wiki/Item-9:-alias-%EC%84%A0%EC%96%B8(using-%EC%82%AC%EC%9A%A9)%EC%9D%B4-typedef-%EB%B3%B4%EB%8B%A4-%EC%A2%8B%EC%95%84%EC%9A%94)  
***

## 별칭 템플릿(alias template)

- [Creating type aliases and alias templates](https://subscription.packtpub.com/book/application_development/9781786465184/1/ch01lvl1sec6/creating-type-aliases-and-alias-templates)  
***

## 특수화(specialization)

- [완전 템플릿 특수화](http://sweeper.egloos.com/1930517)  
- [explicit (full) template specialization](https://en.cppreference.com/w/cpp/language/template_specialization)  
- [Template Specialization in C++](https://www.geeksforgeeks.org/template-specialization-c/)  
- [템플릿 특수화(C++)](https://docs.microsoft.com/ko-kr/cpp/cpp/template-specialization-cpp?view=vs-2017)  
- [C++ Tutorial - Template Specialization - 2018](https://www.bogotobogo.com/cplusplus/template_specialization_function_class.php)  
***

## 형식 특질(type trait)
- [C++ Tutorial - Traits : A Template Specialization - 2018](https://www.bogotobogo.com/cplusplus/template_specialization_traits.php)  
- [C++ Type Traits](http://www.drdobbs.com/cpp/c-type-traits/184404270)  
- [C++ Traits](https://dont.tech/2017/09/28/c-traits/)  
***
