# 내용

## 1. std::unique_ptr 란?

- 대부분의 연산(역참조를 비롯해서)에서 std::unique_ptr는 생 포인터와 정확히 동일한 명령들을 실행한다. 
- 널이 아닌 std::unique_ptr는 항상 자신이 가리키는 객체를 소유한다.
- std::unique_ptr를 이동하면 소유권이 원본 포인터에서 대상 포인터로 옮겨진다.(원본 포인터는 널로 설정된다)
- std::unique_ptr의 복사는 허용되지 않는다.
- 만일 std::unique_ptr를 복사할 수 있다면, 두 std::unique_ptr가 같은 자원을 가리킬 뿐만 아니라 두 포인터 모두 자신이 그 자원을 소유하고 있다고(따라서 그 자원을 파괴해야 한다고) 생각하는 상황이 빚어질 것이기 때문이다.
- 그런 의미에서, std::unique_ptr는 이동 전용 형식(move-only type)이다.
- 널이 아닌 std::unique_ptr는 소멸 시 자신이 가리키는 자원을 파괴한다.
- 기본적으로, 자원 파괴는 std::unique_ptr 안에 있는 생 포인터에 delete를 적용함으로써 수행된다.


## 2. std::unique_ptr 사용 예

- 계층구조(hierarchy) 안의 객체를 생성하는 팩토리 함수의 반환 형식으로 사용하는 예


```
class Investment { ... };

class Stock: public Investment { ... };
class Bond: Investment { ... };
class RealEstate: Investment { ... };
```

- 이런 계층구조에 대한 팩토리 함수는 흔히 힙에 객체를 생성하고 그 객체를 가리키는 포인터를 돌려준다.
- 그 객체가 더 이상 필요하지 않게 되었을 때 객체를 삭제하는 것은 호출자의 몫이다. 
- std::unique_ptr는 이런 용법에 완벽히 적합하다.
- 팩토리가 돌려준 자원의 관리는 전적으로 호출자의 책임인데(다른 말로 하면, 호출자가 그 자원을 독점적으로 소유한다.)
- std::unique_ptr는 소멸 시 피지칭 객체를 자동으로 삭제해 주기 때문이다.


```
// Investment 계통구조를 위한 팩토리 함수의 선언
template<typename... Ts>		// 주어진 인수들로 생성한 객체를 가리키는
std::unique_ptr<Investment>		// std::unique_ptr를 돌려줌
makeInvestment(Ts&&... params);


// 이 팩토리 함수가 반환한 std::unique_ptr를 하나의 범위 안에서 사용하는 예
{
   ...
   
   // pInvestment의 형식은 std::unique_ptr<Investment>
   auto pInvestment = makeInvestment( 인수들 );
   
   ...
}	// *pInvestment가 파괴된다.
```


- std::unique_ptr 객체를 생성할 때 커스텀 삭제자(custom deleter)를 사용하도록 지정하는 것도 가능하다.
- 커스텀 삭제자는 해당 자원의 파괴 시점에서 호출되는 임의의 함수(또는, 람다 표현식으로부터 산출되는 것들을 포함한 함수 객체)이다.


```
auto delInvmt = [](Investment* pInvestment)	// 커스텀 삭제자
                {
		   makeLogEntry(pInvestment);
		   deltet pInvestment;
		};
				
template<typename... Ts>	// 반환 형식이 바뀌었음
std::unique_ptr<Investment, decltype(delInvmt)>
makeInvestment(Ts&&... params)
{
   std::unique_ptr<Investment, decltype(delInvmt)>	// 돌려줄 포인터
      pInv(nullptr, delInvmt);
	  
   if ( /* Stock 객체를 생성해야 하는 경우 */ )
   {
      pInv.reset(new Stock(std::forward<Ts>(params)...));
   }
   else if ( /* Bond 객체를 생성해야 하는 경우 */ )
   {
      pInv.reset(new Bond(std::forward<Ts>(params)...));
   }
   else if ( /* RealEstate 객체를 생성해야 하는 경우 */ )
   {
      pInv.reset(new RealEstate(std::forward<Ts>(params)...));
   }
   
   return pInv;
};
```

- 애초에 std:unique_ptr를 사용한다는 것은, 프로그램의 모든 경로에서 파괴가 정확히 한 번만 일어남이 보장됨을 뜻할 뿐만 아니라, 자원의 파괴 방식에 대해 신경 쓸 필요가 전혀 없음을 뜻한다.
- 그 모든 것을 std::unique_ptr가 자동으로 처리해준다.


### 예제 정리

- delInvmt는 makeInvestment가 돌려준 객체에 대한 커스텀 삭제자이다.  
-- 모든 커스텀 삭제 함수는 파괴할 객체를 가리키는 포인터 하나를 받으며, 그 객체를 파괴하는 데 필요한 일들을 수행한다.  
-- 지금 예에서 삭제자가 해야 할 일은 makeLogEntry를 호출한 후 delete를 적용하는 것이다.  
-- 람다 표현식을 이용해서 delInvmt를 생성하는 것은 편리할 뿐만 아니라, 잠시 후에 보겠지만 통상적인 함수를 작성하는 것보다 더 효율적이기도 하다.  
     
- 커스텀 삭제자를 사용할 때에는 그 형식을 std::unique_ptr의 둘째 형식 인수로 지정해야 한다.  
-- 지금 예에서 삭제자의 형식은 delInvmt의 형식이며, makeInvestment의 반환 형식이 std::unique_ptr<Investmentm decltype(delInvmt)>인 것은 바로 그 때문이다.  
  
- makeInvestment의 기본 전략은 널 std::unique_ptr를 만들어서 적절한 형식의 객체를 가리키게 한 후 돌려주는 것이다.  
-- 커스텀 삭제자 delInvmt를 pInv에 연관시키기 위해, pInv 생성 시 delInvmt를 둘째 형식으로 지정한다.  
  
- 생 포인터(이를테면 new로 얻은 포인터)를 std::unique_ptr에 배정하는 문장은 컴파일되지 않는다.  
-- 그런 문장을 허용한다면, 생포인터에서 똑똑한 포인터로의 암묵적 변환이 성립하기 때문이다.  
-- 그런 암묵적 변환에는 문제가 있으므로, c++11의 똑똑한 포인터들은 그런 변환을 금지한다.  
-- 이 때문에, new로 생성한 객체의 소유권을 pInv에 부여하기 위해 reset을 호출했다.  
  
- 각 new 호출에서는 makeInvestment 함수에 전달된 인수들을 new에 완벽하게 전달하기 위해 std::forward를 사용했다(항목 25 참고)  
-- 이렇게 하면 호출자가 함수에 제공한 모든 정보를 함수 안에서 생성할 객체의 생성자에게 손실 없이 넘겨줄 수 있다.
    
- 커스텀 삭제자는 Investment* 형식의 매개변수를 받는다.  
-- makeInvestment 안에서 생성하는 객체의 실제 형식(Stock나 Bond, RealEstate)이 무엇이든, 그 객체는 람다 표현식 안에서 Investment* 객체로서 delete된다.  
-- 즉, 기반 클래스 포인터를 통해서 파생 클래스의 객체를 삭제하는 것이다.  
-- 이것이 제대로 작동하려면 기반 클래스 즉 Investment의 소멸자가 가상 소멸자이어야 한다.


```
class Investment
{
public:
   virtual ~Investment();	// 필수적인 설계 요소
};
```

```
// c++14는 함수 반환 형식의 연역을 지원하므로(항목 3 참고),
// makeInvestment를 다음과 같이 좀 더 간결하고 캡슐화된 방식으로 구현할 수 있다.
template<typename... Ts>
auto makeInvestment(Ts&&... params)	// c++14
{
   // 이제는 makeInvestment의 내부에서 삭제자를 정의
   auto delInvmt = [](Investment* pInvestment)		
                   {
   		      makeLogEntry(pInvestment);
		      deltet pInvestment;
		   };
	  
   if ( /* Stock 객체를 생성해야 하는 경우 */ )
   {
      pInv.reset(new Stock(std::forward<Ts>(params)...));
   }
   else if ( /* Bond 객체를 생성해야 하는 경우 */ )
   {
      pInv.reset(new Bond(std::forward<Ts>(params)...));
   }
   else if ( /* RealEstate 객체를 생성해야 하는 경우 */ )
   {
      pInv.reset(new RealEstate(std::forward<Ts>(params)...));
   }
   
   return pInv;
};
```


## 3. 커스텀 삭제자

- 기본 삭제자(즉 delete)를 사용할 때에는 std::unique_ptr 객체의 크기가 생 포인터의 크기와 같으리라고 가정하는 것이 합당하다.
- 그러나 커스텀 삭제자를 사용하면 상황이 달라진다.
- 함수 포인터를 삭제자로 지정한 경우에는 std::unique_ptr의 크기가 1 워드에서 2 워드로 증가한다.
- 삭제자가 함수 객체일 때에는 std::unique_ptr의 크기가 그 함수 객체에 저장된 상태의 크기만큼 증가한다.
- 상태 없는 함수 객체(이를테면 갈무리 없는 람다 표현식이 산출한)의 경우에는 크기 변화가 없다.
- 따라서 삭제자를 보통의 함수로 구현할 수도 있고 갈무리 없는 람다 표현식으로 구현할 수 있는 경우라면 람다 쪽을 선호하는 것이 바람직하다.


```
auto delInvmt1 = [](Investment* pInvestment)	// 상태 없는 람다 형태의 삭제자
                {
		   makeLogEntry(pInvestment);
		   deltet pInvestment;
		};

template<typename... Ts>
stdu::unique_ptr<Investment, decltype(delInvmt1)>	// 반환 형식은 Investment*와 같은 크기
makeInvestment(Ts&&... args);

void delInvmt2(Investment* pInvestment)			// 함수 형태의 삭제자
{
   makeLogEntry(pInvestment);
   deltet pInvestment;
}

template<typename... Ts>			// 반환 형식의 크기는 Investment*의 크기에
std::unique_ptr<Investment,			// 적어도 함수 포인터의 크기를 더한 것임!
                void (*)(Investment*)>
makeInvestment(Ts&&... params);
```


## 4. 배열용 std::unique_ptr

- std::unique_ptr는 두 가지 형태가 있는데 하나는 개별 객체를 위한 것(std::unique_ptr<T>)이고 또 하나는 배열을 위한 것(std::unique_ptr<T[]>)이다.
- 개별 객체 버전은 색인 적용 연산자(operator[])를 제공하지 않으며, 배열 버전은 역참조 연산자들(operator*와 operator->)을 제공하지 않는다.
- 내장 배열보다 std::array나 std::vector, std::string이 거의 항상 더 나은 선택이다.
- 힙에 생성된 배열을 가리키는 생 포인터를 돌려주는(그리고 그 배열을 클라이언트가 소유하는) c 스타일 API를 다루어야 하는 경우를 제외하면, std::unique_ptr<T[]>를 사용하는 것이 합당한 상황을 생각해내기 힘들다.


```
// std::unique_ptr를 std::shared_ptr로 변환
std::shared_ptr<Investment> sp = makeInvestment( 인수들 );
```

- 이는 std::unique_ptr가 팩토리 함수의 반환 형식으로 아주 적합한 이유의 핵심적인 한 부분이다. 
- 팩토리 함수는 자신이 돌려준 객체를 호출자가 독점적으로 소유하려 하는지, 아니면 소유권을 공유하고자 하는지(std::shared_ptr에 해당) 미리 할 수 없다.
- 팩토리 함수가 std::unique_ptr를 반환한다면 호출자는 가장 효율적인 똑똑한 포인터를 얻게 되며, 게다가 그것을 좀 더 유연한 동기(sibling)로 변환할 수 있는 여지도 생긴다.




# 기억해 둘 사항들

- std::unique_ptr는 독점 소유권 의미론을 가진 자원의 관리를 위한, 작고 빠른 이동 전용 똑똑한 포인터이다.
- 기본적으로 자원 파괴는 delete를 통해 일어나나, 커스텀 삭제자를 지정할 수도 있다.
상태 있는 삭제자나 함수 포인터를 사용하면 std::unique_ptr 객체의 크기가 커진다.
- std::unique_ptr를 std::shared_ptr로 손쉽게 변환할 수 있다.


# 추가 내용

[unique_ptr](http://sweeper.egloos.com/3059961)  


## 1. unique_ptr

- unique_ptr은 auto_ptr과 유사하게 unique_ptr 간의 포인터에 대한 유일한 소유권을 가진다.
- 즉, 두 개의 unique_ptr이 같은 포인터를 소유할 수 없다.
- 하지만, auto_ptr과 다르게 unique_ptr은 복사 생성자와 대입 연산자가 존재하지 않는다.
- std::move를 위한 move 생성자/move 대입 연산자만 존재한다.

```
unique_ptr(unique_ptr&& _Right) _NOEXCEPT
: _Mybase(_Right.release(), _STD forward<_Dx>(_Right.get_deleter()))
{      
    // construct by moving _Right
}
 
_Myt& operator=(_Myt&& _Right) _NOEXCEPT
{      
    // assign by moving _Right
    if (this != &_Right)
    {  
        // different, do the move
        reset(_Right.release());
        this->get_deleter() = _STD forward<_Dx>(_Right.get_deleter());
    }
    return (*this);
}
 
// 그리고 아래와 같이 복사생성자/대입연산자는 금지되어 있다.
unique_ptr(const _Myt&) = delete;
_Myt& operator=(const _Myt&) = delete;
```


```
int _tmain(int argc, _TCHAR* argv[])
{
    std::unique_ptr<int> p1(new int(5));
 
    // 복사생성이 허용되어 있지 않다. 컴파일 에러
    std::unique_ptr<int> p2 = p1;
 
    // 소유권 이전 (p1 -> p3)
    std::unique_ptr<int> p3 = std::move(p1);
 
    // 메모리 해제
    // 굳이 이걸 호출하지 않더라도 스코프 종료시 메모리 해제된다
    p3.reset();
 
    // 아무 것도 수행치 않는다
    p1.reset();
 
    return 0;
}
```

```
int _tmain(int argc, _TCHAR* argv[])
{
    vector<std::unique_ptr<Test> > testList;
 
    std::unique_ptr<Test> test(new Test);
 
    // copy semantics에 의해 복사생성을 시도
    // 컴파일 에러가 발생한다
    testList.push_back(test);
 
    // move로 넘겨야 한다.
    // 소유권을 넘겨버렸기에 test 객체는 empty
    testList.push_back(move(test));
 
    return 0;
}
```


## 2. reset()

[std::unique_ptr::reset - cppreference](https://en.cppreference.com/w/cpp/memory/unique_ptr/reset)  

```
struct Foo {
    Foo() { std::cout << "Foo...\n"; }
    ~Foo() { std::cout << "~Foo...\n"; }
};
 
struct D {
    void operator() (Foo* p) {
        std::cout << "Calling delete for Foo object... \n";
        delete p;
    }
};
 
int main()
{
    std::cout << "Creating new Foo...\n";
    std::unique_ptr<Foo, D> up(new Foo(), D());  // up owns the Foo pointer (deleter D)
 
    std::cout << "Replace owned Foo with a new Foo...\n";
    up.reset(new Foo());  // calls deleter for the old one
 
    std::cout << "Release and delete the owned Foo...\n";
    up.reset(nullptr);      
}

output :
Creating new Foo...
Foo...
Replace owned Foo with a new Foo...
Foo...
Calling delete for Foo object...
~Foo...
Release and delete the owned Foo...
Calling delete for Foo object...
~Foo...
```

## 3. release()

[std::unique_ptr::release - cppreference](https://en.cppreference.com/w/cpp/memory/unique_ptr/release)  

- 메모리 해제 없이 소유권만 반환한다.

```
struct Foo {
    Foo() { std::cout << "Foo\n"; }
    ~Foo() { std::cout << "~Foo\n"; }
};
 
int main()
{
    std::cout << "Creating new Foo...\n";
    std::unique_ptr<Foo> up(new Foo());
 
    std::cout << "About to release Foo...\n";
    Foo* fp = up.release();
 
    assert (up.get() == nullptr);
    std::cout << "Foo is no longer owned by unique_ptr...\n";
 
    delete fp;
}

output :
Creating new Foo...
Foo
About to release Foo...
Foo is no longer owned by unique_ptr...
~Foo
```

## 4. make_unique

[make_unique - cppreference](https://en.cppreference.com/w/cpp/memory/unique_ptr/make_unique)  

```
struct Vec3
{
    int x, y, z;
    Vec3() : x(0), y(0), z(0) { }
    Vec3(int x, int y, int z) :x(x), y(y), z(z) { }
    friend std::ostream& operator<<(std::ostream& os, Vec3& v) {
        return os << '{' << "x:" << v.x << " y:" << v.y << " z:" << v.z  << '}';
    }
};
 
int main()
{
    // Use the default constructor.
    std::unique_ptr<Vec3> v1 = std::make_unique<Vec3>();
    // Use the constructor that matches these arguments
    std::unique_ptr<Vec3> v2 = std::make_unique<Vec3>(0, 1, 2);
    // Create a unique_ptr to an array of 5 elements
    std::unique_ptr<Vec3[]> v3 = std::make_unique<Vec3[]>(5);
 
    std::cout << "make_unique<Vec3>():      " << *v1 << '\n'
              << "make_unique<Vec3>(0,1,2): " << *v2 << '\n'
              << "make_unique<Vec3[]>(5):   " << '\n';
    for (int i = 0; i < 5; i++) {
        std::cout << "     " << v3[i] << '\n';
    }
}

output : 
make_unique<Vec3>():      {x:0 y:0 z:0}
make_unique<Vec3>(0,1,2): {x:0 y:1 z:2}
make_unique<Vec3[]>(5):   
     {x:0 y:0 z:0}
     {x:0 y:0 z:0}
     {x:0 y:0 z:0}
     {x:0 y:0 z:0}
     {x:0 y:0 z:0}
```

***
[std::unique_ptr - cppreference](https://en.cppreference.com/w/cpp/memory/unique_ptr)  
[방법: unique_ptr 인스턴스 만들기 및 사용 - docs.microsoft](https://docs.microsoft.com/ko-kr/cpp/cpp/how-to-create-and-use-unique-ptr-instances?view=vs-2019)  
***
