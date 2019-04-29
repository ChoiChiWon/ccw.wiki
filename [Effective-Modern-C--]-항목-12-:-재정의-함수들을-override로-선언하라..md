# 내용

## 1. 재정의

- 재정의가 일어나려면 다음과 같은 여러 필수조건을 만족해야 한다.  
-- 기반 클래스 함수가 반드시 가상 함수이어야 한다.  
-- 기반 함수와 파생 함수의 이름이 반드시 동일해야 한다. (단, 소멸자는 예외)  
-- 기반 함수와 파생 함수의 매개변수 형식들이 반드시 동일해야 한다.  
-- 기반 함수와 파생 함수의 const성이 반드시 동일해야 한다.  
-- 기반 함수와 파생 함수의 반환 형식과 예외 명세(exception specification)가 반드시 호환되어야 한다.  

- c++11에 추가된 조건  
-- 멤버 함수들의 참조 한정사(reference qualifier)들이 반드시 동일해야 한다.  
-- 참조 한정사(reference qualifier)를 이용하면 멤버 함수를 왼값에만 또는 오른값에만 사용할 수 있게 제한할 수 있다.  
-- 가상 함수가 아닌 멤버 함수에도 멤버 함수 참조 한정사를 적용할 수 있다.  

```
class Widget
{
public:
   // doWork의 이 버전은 *this가 왼값일때에만 적용된다.
   void doWork() &;
   
   // dowork의 이 버전은 **this가 오른값일 때에만 적용된다.
   void doWork() &&;
};

// 팩토리 함수 (오른값을 돌려줌)
Widget makeWidget();

// 보통 객체 (왼값을 돌려줌)
Widget w;

// 왼값용 Widget::doWork(즉, Widget::doWork &)를 호출한다.
w.doWork();

// 오른값용 Widget::doWork(즉, Widget::doWork &&)를 호출한다.
makeWidget().doWork();
```

- 만일 기반 클래스의 가상 함수에 참조 한정사가 있으면, 그 함수를 재정의하는 파생 클래스의 해당 함수에도 정확히 같은 참조 한정사가 있어야 한다
- 만일 그렇지 않으면, 선언된 함수가 파생 클래스에 여전히 존재하긴 하지만, 기반 클래스의 그 어떤 것도 재정의하지 않는다.



## 2. 예 - 파생 클래스 함수가 같은 이름의 기반 클래스 함수를 재정의하지 않는 이유

```
class Base
{
public:
   virtual void mf1() const;
   virtual void mf2(int x);
   virtual void mf3() &;
   void mf4() const;
};

class Derived: public Base
{
public:
   virtual void mf1();
   virtual void mf2(unsigned int x);
   virtual void mf3() &&;
   void mf4() const;
}

```

답은 다음과 같다.

- Base에서는 mf1이 const로 선언되었지만, Derived에서는 그렇지 않다.
- Base에서는 mf2가 int를 받지만, Derived에서는 unsigned int를 받는다.
- Base에서는 mf3이 왼값으로 한정되지만, Derived에서는 오른값으로 한정된다.
- Base에서 mf4는 virtual로 선언되지 않았다.


## 3. override

- c++11은 파생 클래스 함수가 기반 클래스의 버전을 재정의하려 한다는 의도를 명시적으로 표현하는 방법을 제공한다.
- 그런 파생 클래스 함수를 override로 선언하는 것이다.  
- 오직 특정한 문맥에서만 예약어로 작용한다는 특성을 가지고 있다.  
-- override는 멤버 함수 선언의 끝에 나올 때에만 예약된 의미를 가진다.  

```
class Base
{
public:
   virtual void mf1() const;
   virtual void mf2(int x);
   virtual void mf3() &;
   virtual void mf4() const;
};

class Derived: public Base
{
public:
   virtual void mf1() const override;
   virtual void mf2(int x) override;
   virtual void mf3() & override;
   void mf4() const override;
}
```


## 4. 멤버 함수 참조 한정사(reference qualifier) 사용

- 상수 멤버 함수와 유사하다.
- 상수멤버함수는 멤버 함수 뒤에 const를 붙임으로 상수 타입 인스턴스가 호출할 수 있는 함수를 지정하는 것이다. 
- reference qualifier는 &나 &&를 멤버 함수 뒤에 붙여서 왼값 또는 오른값 반환하는 함수를 직접 지정해준다.



### 왼값 참조

```
class Widget
{
public:
   using DataType = std::vector<double>;
   
   DataType& data() { return values; }
   
private:
   DataType values;
};


Widget w;

// w.values를 vals1에 복사
auto vals1 = w.data();
```

- Widget::data의 반환 형식은 왼값 참조(정확히는 std::vector<double>&)이고 왼값 참조는 정의상 왼값으로 취급되므로, 이 코드는 하나의 왼값으로 vals1을 초기화한다. 
- 주석에도 나와 있듯이 vals1은 w.values로부터 복사 생성된다.


```
// Widget을 생성하는 팩토리 함수
Widget makeWidget();

// 이 makeWidget이 돌려준 Widget 객체 안의 std::vector를 이용해서 변수를 초기화
// Widget 안에 있는 values를 vals2에 복사
auto vals2 = makeWidget().data();
```

- Widget::data는 왼값 참조를 돌려주며, 언제나 왼값 참조는 하나의 왼값이므로, 역시 이번에도 새 객체(vals2)는 Widget 안의 values로부터 복사 생성된다.
- Widget은 makeWidget이 돌려준 임시 객체(즉, 오른값)이므로 그 임시 객체 안의 std::vector를 복사하는 것은 시간 낭비이다.
- 복사보다는 이동이 바람직하지만, data가 왼값 참조를 돌려주기 때문에 c++의 규칙들을 준수하는 컴파일러는 반드시 복사 연산을 위한 코드를 작성해야 한다.


### 왼값 / 오른값 반환

- data가 오른값 Widget에 대해 호출된 경우에는 반드시 오른값을 돌려주게 하는 것이다.
- 왼값 참조 중복적재는 왼값 참조(즉, 하나의 왼값)를 돌려주고 오른값 참조 중복적재는 오른값 참조를 돌려준다(함수 반환 형식으로서의 오른값 참조는 하나의 오른값이다.)

```
class Widget
{
public:
   using DataType = std::vector<double>;
   
   // 왼값 Widget에 대해서는 왼값을 반환
   DataType data() & { return values; }
   
   // 오른값 Widget에 대해서는 오른값을 반환
   DataType&& data() && { returnd std::move(values); }
   
private:
   DataType values;
};
```

```
// Widget::data의 왼값 중복적재를 호출
// vals1은 복사 생성됨
auto vals1 = w.data();


// Widget::data의 오른값 중복적재를 호출
// vale2는 이동 생성됨
auto vals2 = makeWidget().data();
```



## 5. 요점

- 기반 클래스의 가상 함수를 재정의하려는 의도를 가진 멤버 함수를 파생 클래스 안에서 선언할 때에는 그 함수를 반드시 override로 선언하라.  
- 그런데 함 멤버 함수에 참조 한정사가 붙어 있으면 그 함수의 모든 중복적재에도 참조 한정사를 지정해야 한다.  
-- 이는 참조 한정되지 않은 중복적재가 왼값객체와 오른값 객체 모두에 대해 호출될 수 있기 때문이다.  
-- 그런 중복적재는 참조 한정된 중복적재들과 경쟁하며, 따라서 그 함수에 대한 모든 호출이 중의적인 호출로 변한다.  
  


# 기억해 둘 사항들

- 재정의 함수는 override로 선언하라.
- 멤버 함수 참조 한정사를 이용하면 멤버 함수가 호출되는 객체(*this)의 왼값버전과 오른값 버전을 다른 방식으로 처리할 수 있다.





# 추가 내용

## override

- 자식 클래스에서 선언되어 있는 가상 함수에 override 키워드를 붙이면, 부모 클래스에 반드시 동일 시그너처를 가지는 가상 함수가 선언되어 있어야 한다.
- 부모 클래스에 선언되어 있지 않은 형태의 멤버 함수에 override 키워드를 붙이면, 아래와 같은 컴파일 에러가 발생한다.
--error C3668: 'XXXClass::FuncA' : 재정의 지정자 'override'가 있는 메서드가 기본 클래스 메서드를 재정의하지 않았습니다.
- 부모 클래스의 가상 함수를 상속 받는답시고, 자식 클래스에서 시그너처를 다르게 선언해 전혀 다른 함수를 만들어 내는 것을 피할 수 있다.

```
class BaseClass
{
    virtual void funcA();
    virtual void funcB() const;
    virtual void funcC(int = 0);
    void funcD();
};

class DerivedClass: public BaseClass
{
    virtual void funcA() override; // ok

    virtual void funcB() override; // compiler error: DerivedClass::funcB() does not
                                   // override BaseClass::funcB() const

    virtual void funcC( double = 0.0 ) override; // compiler error:
                                                 // DerivedClass::funcC(double) does not
                                                 // override BaseClass::funcC(int)

    void funcD() override; // compiler error: DerivedClass::funcD() does not
                           // override the non-virtual BaseClass::funcD()
};
```

```
struct A
{
    virtual void foo();
    void bar();
};
 
struct B : A
{
    void foo() const override; // Error: B::foo does not override A::foo
                               // (signature mismatch)
    void foo() override; // OK: B::foo overrides A::foo
    void bar() override; // Error: A::bar is not virtual
};
```

## final

- class의 final속성을 선언하는데 사용되는 키워드이다. 
- final 선언된 클래스는 다른 클래스의 부모 클래스가 될 수 없다. 
- virtual 소멸자를 만들지 않은 라이브러리들을 상속해서 쓰는 오류를 막아준다.


[[C++11] "override" keyword](http://sweeper.egloos.com/2994397)  
[override 지정자](https://docs.microsoft.com/ko-kr/cpp/cpp/override-specifier?view=vs-2017)  
[override specifier (since C++11)](https://en.cppreference.com/w/cpp/language/override)  
***