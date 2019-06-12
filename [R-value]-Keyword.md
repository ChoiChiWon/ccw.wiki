# Keyword


## 1. l-value & r-value

- 좌측값(l-value)은 대입(assignment)시 왼쪽 혹은 오른쪽에 오는 식(expression)이다.
- 우측값(r-value)은 대입 시에 오직 오른쪽에만 오는 식이다.
- 죄측값은 어떠한 메모리 위치를 가리키는데, & 연산자를 통해 그 위치를  참조할 수 있다.
- 우측값은 좌측값이 아닌 값들이다.
- l-value는 단일 표현식을 넘어가도 존재하는 값을 의미한다. (영속성)
- r-value는 단일 표현식이 넘어가면 없어지는 값을 의미한다. (비영속성)

```
// 좌측값들
  int i = 42;
  i = 43;            // ok, i 는 좌측값
  int* p = &i;       // &i 를 쓸 수 있다.
  int& foo();        // int& 을 리턴하는 함수
  foo() = 42;        // ok, foo() 는 좌측값
  int* p1 = &foo();  // ok, &foo() 를 할 수 있다. 


  // 우측값들
  int foobar();          // int 를 리턴하는 함수
  int j = 0;
  j = foobar();          // ok. foobar() 는 우측값이다
  int* p2 = &foobar();   // error. 우측값의 주소는 참조할 수 없다.
  j = 42;                // 42 는 우측값이다. 
```

```
int nCount;
int& lref1 = nCOunt;	        // ok
int& lref2 = 10;		// error : 좌측값 참조에 우측 값을 대입했기 때문

int&& rref1 = 10;		// ok
int&& rref2	= nCount;	// error : 우측 값 참조에 좌측 값을 대입했기 때문
```

```
int LValue1;
	
int&& RVauleRef1 = LVaule1;		// error
int&& RVauleRef2 = std::move(LVaule1);	// ok
int&& RVauleRef3 = RVauleRef2;		// error
```


## 2. Value categories

### 분류 기준

- 값이 식별성(identity)을 가지고 있는가?
- 값이 메모리에서 이동(move)할 수 있는가?
- move 될 수 있는지를 기준으로 lvalue와 rvalue를 나눈다.
- identity를 가지는지 아닌지로 glvalue와 prvalue로 나눈다.


### lvalue (left-hand side value)  

- identity를 가지지만, move 될 수 없는 경우  
  
- lvalue expressions  
-- 모든 변수, 함수, 배열의 이름  
-- 전위 증감 표현식  
-- 문자열 리터럴  
-- lvalue 참조  
-- lvalue 참조 캐스팅  
  
- 특징  
-- 대입문의 좌측에 올 수 있다.  
-- &연산자로 값의 주소를 얻어올 수 있다.  
-- 표현식이 끝나더라도 값이 살아있다.  
  
  
###  prvalue (pure right-hand side value)  

- identity를 가지지 않고 move 될 수 있는 경우
- c++03까지의 rvalue와 같다.
- non-reference를 리턴하는 함수의 실행결과나 non-reference로의 타입 캐스팅 혹은 숫자 boolean 리터럴이 여기에 속한다.
  
- prvalue expressions  
-- 모든 리터럴 값. (문자열 리터럴 제외)  
-- 후위 증감 표현식.   

- 특징  
-- 대입문의 우측에 올 수 있다.  
-- 주소가 없다.  


### xvalue (expiring value)  

- identity를 가지고 move 될 수 있는 경우
- expression이 끝나고 expression이 의미하던 주소로 접근했을 때 값이 존재할 수도 있고, 존재 하지 않을 수도 있다.
- rvalue reference를 리턴하는 함수의 결과값이나 rvalue reference로 타입 캐스팅하는 expression이 xvalue에 해당한다.
- 어떤 데이터든 먼저 메모리 위에 저장되어야 하는데, prvalue가 메모리에 올라온 순간 주소를 갖게 되므로 prvalue가 아니게 된다.
- 컴파일러는 이러한 prvalue를 임시객체에 담은 뒤 구체화하는데 이러한 데이터성 임시객체를 xvalue라고 한다.
- 이 임시객체는 데이터를 제공하기 위해 만들어졌으므로, 내용물을 이동할 수 있고 임시객체는 주소를 갖으므로,  위치성 정보도 갖게된다.
- 다만, 이 임시객체는 컴파일러만 접근할 수 있기 때문에, 직접적으로는 임시객체의 주소를 구할 수 없다.
  
- xvalue expressions  
-- 표현식 안에서 구체화된 rvalue의 임시객체  
-- rvalue 참조  
-- rvalue 참조 캐스팅 (캐스팅 결과가 rvalue이므로 임시객체로 만든다.)  
  
  
### glvalue (generalized lvalue)  
- identity를 가지는 lvalue와 xvalue는 glvalue로 분류된다.
- identity를 가진다는 것은 해당 expression이 끝나도 object는 남아 있다는 것이다.


### rvalue (right-hand side value)  
- 메모리에서 이동될 수 있는 xvalue와 prvalue는 rvalue로 분류된다.
- 이동이란 어떤 공간의 데이터가 다른 공간으로 옮겨지는 작업이다.
- 이동이 완료된 후에는 원래 자리에 데이터가 남지 않는다.


### 왜 c++은 복잡한 value category를 가지게 되었는가


## 3. 복사 생략(Copy Elision)

## 4. Perfect Forwarding

## 5. Move semantics vs Copy semantics


## 6. Universal reference


## 7. std::move / std::forward

### std::move

- 인자로 받은 것을 우측값으로 변환해주는 역할
- STL 에서의 복사가 아닌 이동을 통한 성능 향상




## 8. r-value reference


# 참고 사이트


[Visual C++ 10과 c++ 0x](http://pds26.egloos.com/pds/201301/08/32/VisualC_2010.PDF)  
[What are rvalues, lvalues, xvalues, glvalues, and prvalues?](https://stackoverflow.com/questions/3601602/what-are-rvalues-lvalues-xvalues-glvalues-and-prvalues)  
[Value categories, and references to them](https://docs.microsoft.com/en-us/windows/uwp/cpp-and-winrt-apis/cpp-value-categories)  
[Value categories](https://en.cppreference.com/w/cpp/language/value_category)  
[New Value Terminology - Bjarne Stroustrup](http://www.stroustrup.com/terminology.pdf)  
[C++ rvalue, && and Move](https://holmeshe.me/cpp-rvalue-and-move/)  
[Move semantics and rvalue references in C++11](https://www.cprogramming.com/c++11/rvalue-references-and-move-semantics-in-c++11.html)  
[Perfect forwarding and universal references in C++](https://eli.thegreenplace.net/2014/perfect-forwarding-and-universal-references-in-c/)  
***