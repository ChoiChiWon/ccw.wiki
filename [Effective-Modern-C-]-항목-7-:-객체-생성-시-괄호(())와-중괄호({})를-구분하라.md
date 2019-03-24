# 내용

## 1. 중괄호 초기화(braced initialization : {})는 암묵적 좁히기 변환(narrowing conversion)을 방지한다.

- 중괄호 사용시 축소변환(narrowing conversion)이 발생할 경우 컴파일 에러 발생

```
void Test()
{
   double x, y, z;
	
   // 컴파일 오류
   // error C2397: 'double'에서 'int'(으)로의 변환에는 축소 변환이 필요합니다.
   int sum { x + y + z };
}
```

## 2. 중괄호 초기화는 구문 해석(most vexing parse)에 자유롭다

- 인수 없이 Widget의 생성자를 호출하려 하면, 사실은 객체가 아니라 함수를 선언하게 된다.  
- 그러나 매개 변수 목록을 중괄호로 감싸서 함수를 선언할 수는 없으므로, 중괄호를 이용해서 객체를 기본 생성할 때에는
이런 문제를 겪지 않는다.

```
void Test()
{
   Widget w1(10);	// 인수 10으로 Widget의 생성자를 호출

   Widget w2();	// 기본 생성자 호출이 아닌 Widget를 돌려주는 w2라는 이름의 함수를 선언

   Widget w3{};	// 인수 없이 Widget의 생성자를 호출
}
```

## 3. 중괄호 초기화와 std::initializer_list, 생성자 중복적재 해소 사이의 관계


- 중괄호 초기화시 std::initializer_list 생성자 호출로 해석될 여지가 조금이라도 있다면 컴파일러는 반드시 그 해석을 선택한다.  
- auto로 선언된 변수에 대해서는 std::initializer_list 형식으로 연역되는 경우가 많다.  
- 복사 생성이나 이동 생성이 일어났을 상황에서도 std::initializer_list 생성자가 끼어들어서 기회를 가로챈다.  
- std::initializer_list 생성자가 가능한 최선의 부합인 경우에도 그 생성자를 호출할 수 없는 상황이 발생하기도 한다.  

```
# 예 1 : std::initializer_list 생성사 사용시
class Widget
{
public:
   Widget(int, bool);	// a
   Widget(int, double);	// b
   Widget(std::initializer_list<long double>);		// c
}

void Test()
{
   // a 호출
   Widget w1(10, true);
	
   // c 호출
   // std::inializer_list 생성자 호출
   // 10과 true가 long double로 변환
   Widget w2{10, true};
	
   // b 호출
   Widget w3(10, 5.0);
	
   // c 호출
   // std::inializer_list 생성자 호출
   // 10과 5.0이 long double로 변환
   Widget w4{10, 5.0};
}
```

```
# 예 2 : 부합하는 생성자가 있더라도 std::initializer_list 생성자 선택
class Widget
{
public:
   Widget(int i, bool b);
   Widget(int i, double d);
   Widget(std::initializer_list<bool> il);
}

void Test()
{
   // 컴파일 오류
   // std::initializer_list<bool> 생성자 호출
   // 5.0을 축소 변환(narrowing conversion)으로 인식
   Widget w{10, 5.0};
}
```

## 4. std::initializer_list 빈 생성자 호출

- 빈 std::initializer_list로 std::initializer_list 생성자를 호출하고 싶다면
다음처럼 빈 중골호 쌍을 괄호로 감싸거나 빈 중괄호 쌍을 또 다른 중괄호 쌍으로 감싸면 된다.

Widget w4({});	// std::initializer_list 생성자를 빈 초기치 목록으로 호출  
Widget w5{{}};	// 마찬가지


## 5. stl 에서의 std::initializer_list

- std::vector에는 컨테이너의 초기 크기와 컨테이너의 모든 초기 요소의 값을 지정할 수 있는 
   비 std::initializer_list 생성자가 있다.  
- 수치 형식의 값들을 담는 std::vector(이를테면 std::vector<int>)를 생성할 때 생성자에 인수 두 개를 
   지정한다면, 그 인수들을 괄호로 감싸느냐 중괄호로 감싸느냐에 따라 아주 다른 결과가 나온다.

```
void Test()
{
   // 비 std::initializer_list 생성자를 사용
   // 모든 요소의 값이 20인, 요소 10개짜리 std::vector가 생성됨
   std::vector<int> v1(10,20);

   // std::initializer_list 생성자를 사용
   // 값이 각각 10과 20인 두 요소를 담은 std::vector가 생성됨
   std::vector<int> v1{10,20};
}
```


## 6. 클래스 작성시 std::initializer_list 생성자 사용


- 클래스 생성자중 std::initializer_list가 존재한다면 중괄호 초기화 구문을 이용하는 코드에서는
   항상 주의를 해야 한다. 

- std::initializer_list 중복적재는 그냥 다른 중복적재들과 경쟁하는 것이 아니라, 다른 중복적재들이
고려 대상에서 완전히 제외될 정도로 가려버린다. 따라서 그런 강력한 중복적재 후보는 꼭 그래야 할 이유가
있을 때에만 추가해야 한다.


## 7. 중괄호({}) vs 괄호(())

-  중괄호 사용  
-- 괄호와는 비교할 수 없을 정도로 다양한 문맥에 적용할 수 있다.  
-- 축소변환(narrowing conversion)을 방지해 준다.  
-- 구문 해석에서 자유롭다.  

- 괄호 사용  
-- c++의 구문적 전통과의 일관성  
-- auto가 std::initializer_list를 연역하는 문제가 없다.  
-- 객체 생성 시 의도치 않게 std::initializer_list 생성자가 호출되는 일이 없다.  

## 8. 템플릿

- 템플릿 작성자에게는 객채 생성시 괄호와 중괄호중 어느 것을 사용해야 하는지 판단하는 것이 어렵다.

```
# 예

template<typename T,				// 생성할 객체의 형식  
	typename... Ts>					// 사용ㅇ할 인수들의 형식들  
void doSomeWork(Ts&&... params)
{
   params... 으로부터 지역 T 객체를 생성한다.
}

의사코드로 표시된 줄을 실제 코드로 바꾸는 방법은 다음 두 가지이다. (std::forward에 관한 항목25를 보라)  

// 괄호 사용
T localObject(std::forward<Ts>(params)...);

// 중괄호 사용
T localObject{std::forward<Ts>(params)...};


void Test()
{
   doSomeWork<stD::vector<int>>(10,20);
}

// 만일 doSomeWork가 괄호를 이용해서 localObject를 생성한다면, 그 결과는 요소가 10개인 std::vector이다.  
// doSomeWork가 중괄호를 이용한다면 결과는 요소가 2개인 std::vector이다.  
// 어느 쪽이 옳은지는 doSomeWork 작성자가 알 수 없다.  
// 오직 호출자만이 알 수 있을 뿐이다.  
```

# 기억해둘 사항들

1. 중괄호 초기화는 가장 광범위하게 적용할 수 있는 초기화 구문이며, 좁히기 변환을 방지하며, c++의 가장
   성가신 구문 해석에서 자유롭다.
   
2. 생성자 중복적재 해소 과정에서 중괄호 초기화는 가능한 한 std::initializer_list 매개변수가 있는
   생성자와 부합한다. (심지어 겉으로 보기에 그보다 인수들에 더 잘 부합하는 생성자들이 있어도)
   
3. 괄호와 중괄호의 선택이 의미 있는 차이를 만드는 예는 인수 두 개로 std::vector<수치형식>을 생성하는 것이다.

4. 템플릿 안에서 객체를 생성할 때 괄호를 사용할 것인지 중괄호를 사용할 것인지 선택하기 어려울 수도 있다.


# 추가 내용

## Uniform initialization
	
- C++11에 들어오면서 도입된 initializer_list의 도움으로 모든 오브젝트 타입에 대해 동일한 방식으로 리스트형 초기화(list initialization)를 할 수 있게 되었다.

```
std::string s1("test");   // direct initialization 
std::string s2 = "test";  // copy initialization


T object {other};   // direct list initialization 
T object = {other}; // copy list initialization


- Standard containers:
std::vector<int> v { 1, 2, 3 };
std::map<int, std::string> m { {1, "one"}, { 2, "two" }};

- Dynamically allocated arrays:
int* arr2 = new int[3]{ 1, 2, 3 };    

- Arrays:
int arr1[3] { 1, 2, 3 }; 
		
- Built-in types:
int i { 42 };
double d { 1.2 };    
		
		
- User-defined types:
class foo
{
   int a_;
   double b_;
public:
   foo():a_(0), b_(0) {}
   foo(int a, double b = 0.0):a_(a), b_(b) {}
};

   foo f1{}; 
   foo f2{ 42, 1.2 }; 
   foo f3{ 42 };
   
   
- User-defined POD types:
   struct bar { int a_; double b_;};
   bar b{ 42, 1.2 };
```		


### 참고 사이트	

[Uniform initialization ](http://sweeper.egloos.com/3058356)

[균일 초기화 및 생성자 위임 ](https://docs.microsoft.com/ko-kr/cpp/cpp/uniform-initialization-and-delegating-constructors?view=vs-2017)

[Uniform Initialization in C++ ](https://www.geeksforgeeks.org/uniform-initialization-in-c/)

[Modern C++ Features – Uniform Initialization and initializer_list ](https://arne-mertz.de/2015/07/new-c-features-uniform-initialization-and-initializer_list/)

[Understanding uniform initialization ](https://subscription.packtpub.com/book/application_development/9781786465184/1/ch01lvl1sec7/understanding-uniform-initialization)
