# 내용

## 1. noexcept

- c++11에서 함수 선언 시 그 함수가 예외를 방출하지 않을 것임을 명시할 때 사용한다.
- 함수의 호출자는 함수의 noexcept 여부를 조회할 수 있으며, 그 조회 결과는 호출 코드의 예외 안정성이나 효율성에 영향을 미찬다.
- 컴파일러가 더 나은 목적 코드(object code)를 산출할 수 있다.
- noexcept가 실제로 약속한 것은 "호출자에게까지 예외가 전달되는 일이 없다" 이다.


```
// f는 예외를 방출하지 않음

inf f(int x) throw();		// c++98 방식

int f(int x) noexcept;		// c++11 방식
```

- 만약 실행시점에서 어떤 예외가 f에 대한 예외가 호출되면 f의 예외 명세가 위반된다.  
- c++98에서는 예외 명세가 위반되면 호출 스택이 f를 호출한 지점에 도달할 때까지 풀리며(unwind), 그 지점에서 몇 가지 동작이 취해진 후 프로그램 실행이 종료된다(terminate)  
- c++11에서는 프로그램 실행이 종료되기 전에 호출 스택이 풀릴 수도 있고 풀리지 않을 수도 있다.  
- 어떤 경우이든 호출자의 나머지 코드(심지어 catch() 블록 까지도)는 결코 실행되지 않는다.  



## 2. copy semantics 에서의 예외처리

```
std::vector<Widget> vw;

Widgetw;
vw.push_back(w);
```

- std::vector에 새 요소를 추가할 때, std::vector에 충분한 공간이 없을 수도 있다.  
--- 이를테면 std::vector의 크기(size)가 용량(capacity)과 같은 상황일 수도 있다.  
- 이런 상황이 발생하면 자신의 요소들을 담을 더 큰 메모리 전체를 새로 할당하고, 기존 메모리 조각의 요소들을 새 조각으로 옮긴다.  
-- 이때 임시 객체에 대한 생성과 소멸이 발생한다. (move semantic 개념이 나오게된 이유)  
-- c++98에서는 기존 메모리에서 새 메모리로 요소들을 일일이 복사하고 기존 메모리에 있는 객체들을 파괴함으로써 이러한 요소 옮기기를 수행했다.  
- 이 접근방식 덕분에 push_back은 강한 예외 안정성을 보장할 수 있었다.  
-- 즉, 요소들을 복사하는 도중에 예외가 던져져도 std::vector의 상태는 변하지 않는다.  
-- 기존 메모리의 모든 요소가 새 메모리에 성공적으로 복사되기 전에는 기존 메모리의 그 어떤 요소도 파괴되지 않기 때문이다.  




## 3. move semantics 에서의 예외처리


- c++11에서는 std::vector 요소들의 복사를 이동으로 대체하여 성능 상향을 이뤘다.  
-- copy semantics에서처럼 임시객체의 생성/삭제가 일어나지 않는다.  
- 그러나 그러면 push_back의 예외안정성 보장이 위반될 수 있다.  
-- 기존 메모리에서 n개의 요소를 이동한 후 (n+1)번째 요소를 이동하는 도중에 예외가 발생하면 push_back 연산이 완료되지 못하고 실패한다.  
-- 원래의 std::vecotr는 이미 수정된 상태이다.  
-- 요소 중 n개가 다른 곳으로 이동했는데, 그것들을 원래대로 복원하는 것이 불가능할 수 있다.  
-- 각 객체를 원래의 메모리로 다시 이동하는 연산 자체에서도 예외가 발생할 수 있기 때문이다.  
- 이동 연산들이 예외를 방출하지 않음이 확실하지 않는 한 c++11 컴파일러는 push_back 안의 복사 연산들을 이동 연산들로 대체하지 않는다. 
- 이동 연산이 예외를 방출하지 않음이 확실한 경우에는 복사를 이동으로 대체해도 안전하다.  





## 4. stl에서의 noexcept

- std::vector::push_back은, 그리고 표준 라이브러리의 여러 함수는 이러한 "가능하면 이동하되 필요하면 복사한다" 전략을 활용한다.  
- c++98에서 강한 예외 안전성을 보장하는 다른 함수들(이릍테면 std::vector::reserve, std::deque::insert 등)이 그런 식으로 작동한다.  
- 이런 함수들은 모두, 오직 이동 연산이 예외를 방출하지 않음이 알려준 경우에만 c++98의 복사 연산을 c++11의 이동 연산으로 대체한다.  
- 이동 연산에 예외를 방출하지 않음을 주어진 연산이 noexcept로 선언되어 있는지를 검사하여 확인한다.




## 5. 조건부 noexcept


```
templat <class T, size_t N>
void swap(T (&a)[N],
		  T (&b)[N]) noexcept(noexcept(swap(*a, *b)));

template <class T1, class T2>
struct pair
{
   void swap(pair& p) noexcept(noexcept(swap(first, p.first)) &&
                      noexcept(swap(second, p.second)));
};
```

p.99 
- 이 함수들은 조건부 noexcpet이다. 즉, 이들이 noexcept인지의 여부는 noexcept절 안의 표현식들이 noexcept인지에 의존한다.  
- 예를 들어 Widget 배열이 두 개 있을 때, 그 둘을 교환하는 swap은 오직 배열의 개별 요소들의 swap이 noexcept일 때에만 noexcept이다.  
- 즉, Widget 배열들에 대한 swap은 Widget들에 대한 swap이 noexcept일 때에만 noexcept 인 것이다.  
- 따라서, Widget 배열들에 대한 swap이 noexcept인지는 Widget을 위한 swap을 작성한 프로그래머가 결정한다.  
- Widget 배열들에 대한 swap의 noexcept 여부는 다른 swap들, 이를테면 Widget 배열들의 배열들에 대한 swap의 noexcept 여부를 결정한다.  
- 마찬가지로, Widget들을 담은 두 std::pair 객체의 swap이 noexcept인지는 Widget들에 대한 swap의 noexcept여부에 의존한다.  




## 6. 언제 noexcept를 사용해야 하는가?

p.100  

- 최적화가 중요하긴 하지만, 더 중요한 것은 정확성(correctness)이다.  
- 함수의 구현이 예외를 방출하지 않는다는 성질을 오랫동안 유지할 결심이 선 경우에만 함수를 noexcept로 선언해야 한다.  
- 만일 함수를 noexcept로 선언하고는 나중에 마음을 바꾼다면, 딱히 흡족한 수습 방안이 없다.  
- 함수의 선언에서 noexcept를 제거(즉, 함수의 인터페이스를 변경)할 수는 있지만, 그러면 클라이언트 코드가 깨질 위험이 생긴다.  


- 대부분의 함수가 예외에 중립적(exception-netural)이다.
- 예외 중립적 함수는 스스로 예외를 던지지는 않지만, 예외를 던지는 다름 함수들을 호출할 수는 있다.  
- 다른 함수가 예외를 던지면 예외 중립적 함수는 그 예외를 그대로 통과시킨다(호출 사슬의 위쪽 어딘가에 있는 예외 처리부에서 처리하길 바라면서).  
- 이처럼 "그냥 통과하는" 예외가 존재할 수 있으므로, 예외 중립적 함수는 결코 noexcept가 될 수 없다.  
- 독자의 어떤 함수가 예외를 방출하지 않는다는 점을 확신할 수 있다면, 당연히 noexcept로 선언해야 한다.  



## 7. 소멸자에서의 noexcept 선언


- 기본적으로 모든 메모리 해제 함수와 모든 소멸자(사용자 정의 소멸자이든, 컴파일러가 자동으로 작성하는 것이든) 암묵적으로 noexcept이다.  
- 따라서 그런 함수들은 직접 noexcept로 선언할 필요가 없다.  
- 소멸자가 암묵적으로 noexcept로 선언되지 않는 유일한 경우는, 예외 방출 가능성을 명시적으로 밝힌(즉, noexcept(false)로 선언된) 소멸자를 가진 형식의 자료 멤버가 클래스에 있을 때뿐이다.  
- 그런 소멸자들은 흔치 않다.  


## 8. 넓은 계약(wide contrace) 좁은 계약(narrow contract)


- 넓은 계약(wide contrace)  
-- 전제조건이 없는 함수를 말한다. 그런 함수는 프로그램의 상태와는 무관하게 호출할 수 있으며, 호출자가 전달하는 인수들에 그 어떤 제약도 가하지 않는다.  
-- 넓은 계약 함수는 결코 미정의 행동을 보이지 않는다.  

- 좁은 계약(narrow contract)  
-- 넓은 계약을 가진 함수가 아닌 함수들은 모두 좁은 계약을 가진 함수이다.  
-- 그런 함수의 경우 함수의 전제조건이 위반되면 그 결과는 미정의 행동이다.  

- 넓은 계약을 가진 함수를 작성하는 경우, 만일 그 함수가 예외를 던지지 않음을 알고 있다면 이 항목의 조언을 따라 함수를 noexcept로 선언하는 것은 쉬운 일이다.  
- 좁은 계약을 가진 함수에 대해서는 상황이 좀 더 까다롭다.  


p.102  

- std::string 매개변수를 받는 f라는 함수가 절대 예외를 방출하지 않는다고 한다면 f를 noexcept로 선언하는게 마땅하다.  
- 그런데 f에, std::string 매개변수의 길이가 32자를 넘지 않아야 한다는 전제조건이 있다고 한다면 길이가 32를 넘는 std::string으로 f를 호출한 결과는 미정의 행동에 해당한다.  
- f에게는 그러한 전제조건을 점검해야 할 의무가 없다.  
- 함수가 자신의 전제조건이 만족되리라고 가정하는 것은 합당한 일이기 때문이다. (전제조건들이 유효한지 확인하는 것은 호출자의 책임이다.)  
- 그렇다면, 비록 전제 조건이 있다고 해도, f를 noexcept로 선언하는 것은 합당한 일로 보인다.  

```
// 전제조건 : s.length() <= 32
void f(const std::string& s) noexcept;
```

- 그런데 f의 구현자가 전제조건 위반을 f에서 직접 점검하기로 했다고 한다면 "전제조건이 위반되었음"을 나타내는 예외를 던지는 것이지만, f는 noexcept로 선언되어 있으므로 그런 방법은 불가능할 수 있다.  
- 예외를 던지면 프로그램이 종료될 것이기 떄문이다. 
- 이런 이유로, 넓은 계약과 좁은 계약을 구분하는 라이브러리 설계자들은 넓은 계약을 가진 함수들에 대해서만 noexcept를 사용하는 경향이 있다.  



## 9. noexcept 사용 함수내의 비noexcept 함수 호출

```
void setup();
void cleanup();

void doWork() noexcept
{
   setup();
   
   // 실제 작업
   ....
   
   cleanup();
}
```

p.103  

- 여기서 doWork()는 비noexcept 함수 setup과 cleanup을 호출함에도 noexcept로 선언되어 있다.  
- setup과 clean이 비록 noexcept로 선언되어 있지는 않지만, 실제로는 예외를 절대로 던지지 않을 수도 있다.  
- 이들을 noexcept로 선언하지 않은 데에는 나름 이유가 있을 것이다.  
- 이를테면 c로 작성된 라이브러리의 일부일 수도 있다. (std 이름공간으로 옮겨진 C 표준 라이브러리의 함수들조차도 예외 명세가 빠져있다. 예를 들어 std::strlen은 noexcept로 선언되어 있지 않다.)  
- 아니면, c++98의 예외 명세를 사용하지 않기로 결정한, 그리고 c++11에 맞게 갱신되지는 않은 어떤 c++98라이브러리의 일부일 수도 있다.  
- 이처럼 noexcept 함수가 적법한 이유로 noexcept 보장이 없는 코드에 의존하는 경우가 있으므로, c++은 이런 코드를 허용하며, 일반적으로 컴파일러는 이에 대해 경고 메시지를 표시하지 않는다.  



# 기억해 둘 사항들

- noexcept는 함수의 인터페이스의 일부이다. 이는 호출자가 noexcept 여부에 의존할 수 있음을 뜻한다.
- noexcept 함수는 비noexcept 함수보다 최적화의 여지가 크다.
- noexcept는 이동 연산들과 swap, 메모리 해제 함수들, 그리고 소멸자들에 특히나 유용하다.
- 대부분의 함수는 noexcept가 아니라 예외에 중립적이다.




# 추가 내용


## C++11 - noexcept

[C++11 - noexcept](https://jacking75.github.io/C++11_noexcept/)


- noexcept 키워드 목적.  
-- throw 키워드에 의한 예외 사양 대체.  
-- 함수가 어떤 예외를 던질 가능성이 있는지를 열거하는 것이 아니라 예외를 던질 가능성이 있는지 없는지만 지정한다.  
-- 예외를 던질 가능성이 있는 함수에는 noexcept(false)을 지정하고, 예외를 던질 가능성이 없는 함수에는 noexcept(true) 또는 noexcept를 지정한다.  


```
class Integer {
  int value_ = 0;

public:
  // getValue() 멤버 함수는 예외를 던지지 않는다
  int getValue() const noexcept
  {
    return value_;
  }
};
```



- 식이 예외를 던질 가능성이 있는지를 판정하는 연산자이다.  
-- noexcept(f(arg)) 처럼 noexcept 연산자에 식을 지정함으로써 이 식이 예외를 던질 가능성이 있는지를 컴파일 시 상수 bool 값으로 받는다.  
-- 즉, 함수에 대해서 지정된 noexcept 정보를 얻는다.  


```
Integer x;
static_assert( noexcept(x.getValue()), "getValue() function never throw exception" );
```


- 용도  
-- noexcept는 대표적으로는 다음 2가지 용도로 사용할 수 있다  
-- 퍼포먼스 향상: 예외를 던지지 않는다는 보장이 있으므로 컴파일러는 예외 던지기에 따른 스택 반전을 위해 스택을 확보할 필요가 없어진다.  
-- 예외를 절대 던지지 않는 강한 예외 안전성 보증(No-throw guarantee)  

```
struct X {
  ~X(); // default 생성자는 default로 noexcept(true)

  // 예외를 던질 가능성이 있다
  // ※ std::vector의 복사 생성자는 예외를 던진다
  std::vector<T> getVector() const;
//std::vector<T> getVector() const noexcept(false);

  // 예외를 던지지 않는다
  int getValue() const noexcept;
//int getValue() const noexcept(true);
};
```


## [C++11] noexcept

[[C++11] noexcept](http://sweeper.egloos.com/3148916)


### throw() specifier

```
throw(typeid, typeid, ...)
```

- throw 한정자는 함수가 예외로 던질 수 있는 typeid의 목록을 인자로 받는다.
- typeid에 해당하는 타입이 클래스나 구조체라면, 상속받는 자식도 역시 예외를 던질 수 있는 타입으로 간주한다.


```
// 아무 타입도 지정하지 않았으므로, 예외를 던지지 않는다.
void no_except() throw();
 
// 모든 타입에 대해 예외를 던진다
void bar() throw(...) {};    // C++11부터 추가된 parameter pack, 즉 C++11 이전엔 이 형태가 불가능
void baz() {};
 
class X {};
class Y {};
class Z : public X {};
class W {};
 
// 함수 f는 X와 Y, 그리고 그들의 자식을 예외로 던질 수 있다.
void foo() throw(X, Y)
{
    int n = 0;
 
    if (n)
        throw Y();    // OK
 
    if (n)
        throw Z();    // Z는 X의 자식이므로, OK
 
    // 예외로 던질 수 없는 걸 던졌으므로, std::unexpected 호출
    throw W();
}
```

- std::unexpected가 호출되면 std::unexpected_handler를 호출하는데, 기본 handler 함수는 std::terminated이다.  
- std::terminated가 호출되면 std::terminated_handler를 호출하는데, 기본 handler 함수는 std::abort이다.  
- std::abort가 호출되면, 프로그램이 조용히 종료되어 버린다.  


게다가, throw() 한정자는 다음의 문제들을 가지고 있다.  
  
// 1. 예외 한정 확장의 경우  
// 처음엔 하나의 예외만 던질 수 있었다가...  
virtual void open() throw(FileNotFound);  
   
// 다음과 같이 여러 개의 예외를 던질 수 있는 식으로 점점 확장될 수 있다.  
// 만약 throw()에 포함되지 않는 타입이 예외를 던지게 되면, std::unexpected가 호출된다.  
// 이는 원하지 않는 결과인 것이다.  
virtual void open() throw(FileNotFound, SocketNotReady, InterprocessObjectNotImplemented, HardwareUnresponsive);  
    
// 2. 예외 한정 불가의 경우  
struct<typename T>  
{  
    // T 타입을 생성시키는 함수  
    // T 타입에 따라 생성자가 예외를 던질수도 아닐수도 있다.  
    // 이 경우엔 throw()를 통해 문제를 해결할 수 없다.  
    void CreateOtherClass() { T t{}; }  
};  
  
이러한 throw의 문제점들이 인지되어, C++11부터 throw() 한정자는 deprecated 되었다.  
  
참고로, VS2013까지는 _NOEXCEPT가 throw()로 define되어 있으며, throw() 한정자가 deprecated되고, noexcept 키워드가 반영되어 있지 않다.  


### noexcept

- C++11(VS2015)부터 throw()가 deprecated 되고, noexcept 키워드가 추가되었다.  
- noexcept 키워드는 연산자(operator)의 형태로, 그리고 한정자(specifier)의 형태로 제공된다.  
- noexcept 연산자는 컴파일 타임에 해당 표현식이 예외를 던지지 않는 표현식인지 체크하여, true/false를 반환한다.  
  
- 표현식이 다음의 경우 중 하나라도 포함하고 있으면, noexcept는 false를 반환하며, 그렇지 않은 경우엔 true를 반환한다.  
-- 상수 표현식이 아닌 함수가 noexcept 키워드를 가지지 않을 경우  
-- 런타임 체크가 필요한 dynamic_cast 등의 RTTI가 포함된 경우  
-- typeid 표현식에 포함된 타입이 상속 관계에 있는 클래스나 구조체일 경우  


```
// 예외를 던질 수 있음
void may_throw();
// 예외를 던지지 못함
void no_throw() noexcept;
 
// 예외를 던질 수 있는 람다
auto lmay_throw = [] {};
// 예외를 던지지 않는 람다
auto lno_throw = [] () noexcept {};
 
class T
{
public:
    // 명시적인 소멸자 선언으로 인해 이동생성자/이동연산자 암시적 생성 금지
    // 하지만 복사생성자/대인연산자는 noexcept로 암시적 생성
    ~T() {}
};
 
class U
{
    std::vector<int> v;
 
public:
    // 명시적인 소멸자 선언으로 인해 이동생성자/이동연산자 암시적 생성 금지
    // 하지만, 복사생성자/대입연산자는 noexcept(false)로 암시적 생성
    // vector<int> v의 복사생성자/대입연산자가 noexcept가 아니기 때문...
    ~U() {}
};
 
class V
{
public:
    // 복사생성자/대입연산자는 noexcept(false)로 암시적 생성
    // 이동생성자/이동연산자는 noexcept로 암시적 생성
    // vector<int> v의 복사생성자/대입연산자가 noexcept가 아니기 때문...
    std::vector<int> v;
};
 
int main()
{
    T t;
    U u;
    V v;
 
    noexcept(may_throw());      // false
    noexcept(no_throw());       // true
    noexcept(lmay_throw());     // false       
    noexcept(lno_throw());      // true

    noexcept(std::declval<T>().~T());   // true  (기본적으로 유저 정의 소멸자는 noexcept)
    noexcept(T(std::declval<T>()));     // true  (T(rvalue t)는 이동생성자가 없으므로 복사생성자가 noexcept)
    noexcept(T(t));                     // true  (T(lvalue t) 복사생성자가 noexcept)
    noexcept(U(std::declval<U>()));     // false (U(rvalue u)는 이동생성자가 없으므로 복사생성자가 noexcept(false))
    noexcept(U(u));                     // false (U(lvalue u)는 복사생성자가 noexcept(false))
    noexcept(V(std::declval<V>()));     // true  (V(rvalue v)는 이동생성자가 noexcept)
    noexcept(V(v));                     // false (V(lvalue v)는 복사생성자가 noexcept(false))
}
```


### throw와 차이점

- 이는 throw에서도 문제로 지적되었던 것인데 throw와의 차이점은 다음과 같다.  
- throw는 std::unexpected를 호출하였고, noexcept는 std::terminated를 호출한다.  
- throw와는 달리 noexcept는 stack unwinding이 발생할수도 아닐 수도 있어 컴파일러가 조금 더 최적화를 할 수 있게 한다.  

- 그리고 다음의 함수들은 기본적으로 noexcept를 가진다.  
-- 암시적으로 생성되는 기본 생성자, 복사 생성자, 대입 연산자, 이동 생성자, 이동 연산자, 소멸자  
-- 유저가 명시적으로 noexcept(false)로 선언하거나, 부모의 소멸자가 그러하지 않은 경우를 제외한 모든 유저 정의 소멸자  
-- operator delete 함수 씨리즈 (할당 해제 함수들)  
- 이 중 암시적으로 생성되는 복사/이동 생성자나 대입/이동 연산자는 자신의 멤버들이 복사나 이동시 noexcept를 보장해야 이들의 생성자나 연산자가 기본적으로 noexcept를 가질 수 있다.  


```
class T
{
public:
    // 명시적인 소멸자 선언으로 인해 이동생성자/이동연산자 암시적 생성 금지
    // 하지만 복사생성자/대인연산자는 noexcept로 암시적 생성
    ~T() {}
};
 
class U
{
    std::vector<int> v;
 
public:
    // 명시적인 소멸자 선언으로 인해 이동생성자/이동연산자 암시적 생성 금지
    // 하지만, 복사생성자/대입연산자는 noexcept(false)로 암시적 생성
    // vector<int> v의 복사생성자/대입연산자가 noexcept가 아니기 때문...
    ~U() {}
};
 
class V
{
public:
    // 복사생성자/대입연산자는 noexcept(false)로 암시적 생성
    // 이동생성자/이동연산자는 noexcept로 암시적 생성
    // vector<int> v의 복사생성자/대입연산자가 noexcept가 아니기 때문...
    std::vector<int> v;
};
```

- noexcept 연산자는 컴파일 타임에 평가되지만, noexcept 한정자는 컴파일 타임에 평가되지 않음을 주의해야 한다.  
- noexcept 한정자가 붙은 함수가 실제 예외를 던지게 되면, 런타임에 std::terminated가 호출된다는 것을 다시 한번 기억하기 바란다.  



### move semantics

- C++11 이후 std::vector뿐 아니라 STL 컨테이너들은 move semantics가 모두 적용되어 있다.  
- 원소에 대한 이동 처리를 할 때 해당 원소가 move시 noexcept를 지원하지 않으면, move semantics가 아닌 copy semantics로 element를 처리한다.  
- 즉, 이동 처리에 대한 strong exception guarantee가 되어 있지 않으면 move semantics의 장점을 포기하는 것이다.  

``` 
struct foo
{
    int value;
 
    explicit foo(int value) : value(value)
    {
        std::cout << "foo(" << value << ")\n";
    }
 
    foo(foo const& other) : value(other.value)
    {
        std::cout << "foo(foo(" << value << "))\n";
    }
 
    foo(foo&& other) noexcept : value(std::move(other.value))
    {
        other.value = -1;
        std::cout << "foo(move(foo(" << value << "))\n";
    }
 
    ~foo()
    {
        if (value != -1)
            std::cout << "~foo(" << value << ")\n";
    }
};
 
int main()
{
    std::vector<foo> foos;
    foos.emplace_back(1);
 
    // 이때, 벡터의 확장을 위해 reserve가 발생.
    // 만약 foo의 이동 생성자가 noexcept를 보장하지 않으면, copy construction이 발생한다
    // 즉, reallocating 과정에서 이동이 아닌 복사가 발생하여 성능 이득을 얻지 못하게 되는 것이다
    foos.emplace_back(2);
}
```


### move_if_noexept

```
template <typename T>
typename std::conditional<
    !std::is_nothrow_move_constructible<T>::value && std::is_copy_constructible<T>::value,
    const T&,
    T&&
>::type move_if_noexcept(T& x);
```

- 이동(move) 또는 복사(copy)될 수 있는 "X" 를 인자로 받아, 이동 생성자가 noexcept이면 std::move(X)를 반환, 그렇지 않으면 X를 반환한다.  
- STL container들이 move semantics에 대한 strong exception guarantee를 요구할 때 사용되고 있다.


```
struct Good
{
    Good() {}
    Good(Good&&) noexcept       // 예외를 던지지 않는다
    {
        std::cout << "Non-throwing move constructor called\n";
    }
    Good(const Good&) noexcept  // 예외를 던지지 않는다
    {
        std::cout << "Non-throwing copy constructor called\n";
    }
};
 
struct Bad
{
    Bad() {}
    Bad(Bad&&)          // 예외를 던질 수 있다
    {
        std::cout << "Throwing move constructor called\n";
    }
    Bad(const Bad&)     // 예외를 던질 수 있다
    {
        std::cout << "Throwing copy constructor called\n";
    }
};
 
int main()
{
    Good g;
    Bad b;
 
    // Good 이동 생성자는 예외를 던지지 않으므로, std::move(g)를 반환
    // 이동 생성자가 실행된다
    Good g2 = std::move_if_noexcept(g);
 
    // Bad 이동 생성자는 예외를 던질 수 있으므로, b를 반환
    // 복사 생성자가 실행된다
    Bad b2 = std::move_if_noexcept(b);
}
```

### throw 문제점
- 모든 예외가 핸들링 되고 있다는 보증을 할 수가 없다.  
-- c++의 exception specification은 compile time check이 아니라 run time check이다.  
-- 가령 함수 내에서 외부 라이브러리를 가져다 사용하는데 알지 못하는 예외가 던져지면 해당 예외는 throw 리스트에 없기 때문에 std::unexpected() 호출로 프로그램이 종료된다.  
- throw로 명시한 예외들을 구분하기 위해 컴파일시 컴파일러에 의해서 추가적인 코드가 들어가게되고 이는 최적화에 오베헤드가 생긴다.  
- virtual 멤버함수로 오버라이딩시 예외를 따로 지정할 수 없다.  
- 임의의 타입을 사용하는 템플릿에서는 어떤 타입에서 어떤 예외가 발생하는지 알수 없기 때문에 템플릿에서는 예외를 지정할 수가 없다.  
```
// 예외 한정 불가의 경우  
struct<typename T>  
{  
    // T 타입을 생성시키는 함수  
    // T 타입에 따라 생성자가 예외를 던질수도 아닐수도 있다.  
    // 이 경우엔 throw()를 통해 문제를 해결할 수 없다.  
    void CreateOtherClass() { T t{}; }  
}; 

// 조건부 noexcept
template <typename T> 
T copy(T const& src) noexcept(noexcept(T(src))){     // (1)
  return src; 
}
```

***


[예외 사양 (throw, noexcept) (c + +)](https://docs.microsoft.com/ko-kr/cpp/cpp/exception-specifications-throw-cpp?view=vs-2017)  
[noexcept(C++)](https://docs.microsoft.com/ko-kr/cpp/cpp/noexcept-cpp?view=vs-2017)  
[noexcept operator (since C++11)](https://en.cppreference.com/w/cpp/language/noexcept)  
[C++ Core Guidelines: The noexcept Specifier and Operator](http://www.modernescpp.com/index.php/c-core-guidelines-the-noexcept-specifier-and-operator)  
[Copy versus Move Semantic: A few Numbers](http://www.modernescpp.com/index.php/copy-versus-move-semantic-a-few-numbers)  
***