# move constructor


[이동 생성자 및 이동 할당 연산자(C++) - microsoft](https://docs.microsoft.com/ko-kr/cpp/cpp/move-constructors-and-move-assignment-operators-cpp?view=vs-2019)  


## C++ 클래스에 대한 이동 생성자 생성 방법

- 다음 예제와 같이 클래스 형식에 대한 rvalue 참조를 매개 변수로 사용하는 빈 생성자 메서드를 정의합니다.

```
MemoryBlock(MemoryBlock&& other)
   : _data(nullptr)
   , _length(0)
{
}
```

- 이동 생성자에서 소스 개체의 클래스 데이터 멤버를 생성될 개체에 할당합니다.
```
_data = other._data;
_length = other._length;
```


- 소스 개체의 데이터 멤버를 기본 값에 할당합니다.  
-- 이에 따라 소멸자가 리소스(예: 메모리)를 여러 번 해제하는 것이 방지됩니다.
```
other._data = nullptr;
other._length = 0;
```

- 예제
```
// Copy constructor.
   MemoryBlock(const MemoryBlock& other)
      : _length(other._length)
      , _data(new int[other._length])
   {
      std::cout << "In MemoryBlock(const MemoryBlock&). length = "
                << other._length << ". Copying resource." << std::endl;

      std::copy(other._data, other._data + _length, _data);
   }

// Move constructor.
MemoryBlock(MemoryBlock&& other)
   : _data(nullptr)
   , _length(0)
{
   std::cout << "In MemoryBlock(MemoryBlock&&). length = "
             << other._length << ". Moving resource." << std::endl;

   // Copy the data pointer and its length from the
   // source object.
   _data = other._data;
   _length = other._length;

   // Release the data pointer from the source object so that
   // the destructor does not free the memory multiple times.
   other._data = nullptr;
   other._length = 0;
}
```

## 이동 생성자(Move constructor) 생성시 주의점 

### 넘기는 인자의 nullptr 초기화 (other._data = nullptr;)

- 소멸자에서 동적으로 할당한 메모리 해제가 있다면 문제가 발생한다.
- other 객체도 언젠가는 (범위 scope를 벗어날 때) 소멸되는 임시 객체이다.
- other._data는 이미 다른 인스턴스에게 소유권이 이전된 메모리 영역이다.
- 따라서 other._data를 nullptr로 설정하지 않는다면 다른 인스턴스(this)에게 이미 소유권이 넘어간 other._data를 삭제한다.
- 이는 당연히 이동 생성자를 호출한 해당 인스턴스(this)가 가진 other._data를 삭제하는 결과를 초래한다.
- 이는 깊은 복사가 아닌 앝은 복사와 마찬가지 상황인 것이다.


### 파라미터가 const가 아니다.

- 내부에서 other의 멤버인 _data를 수정해야 하므로 const가 아니어야 한다.
- 만약 const면 접근할 수조차 없다.


# 이동 생성자(Move constructor), 이동 대입 연산자(Move assignment operator) 예제

## 이동 생성자(Move constructor)

- rvalue로 객체를 초기화하는 경우에는 원본인 rvalue는 객체 생성이 끝나면 더 이상 의미를 가지지 못한다. 
- 함수(생성자)에서 rvalue를 인자로 받는 방식에서 C++ 11에서는 rvalue reference로 rvalue를 받을 수 있게 되었다. 
- 또한 lvalue reference와 rvalue reference는 서로 명확히 구분되기 때문에 함수 오버로딩 기법을 적용할 수도 있다. 
- 이동 생성자는 이름 그대로 호출되면 원본의 소유권을 대상으로 이전(move)하는 방식으로 객체를 생성한다.

```
class TestMove
{
public:
  // 일반 복사 생성자 - 깊은 복사
  TestMove (const TestMove& rhs)
  {
    name = new char[strlen(rhs.name) + 1];
    cout << "Copy constructor called!" << endl;
  }
   
  // 이동 생성자 - 소유권 이전
  TestMove (TestMove&& rhs)
    : name(rhs.name)
  {
    rhs.name = nullptr;
	
    cout << "Move constructor called!" << endl;
  }
 
  ...
};
```

- 어떤 상황에서는 lvalue 객체에 대해서도 복사 생성자가 아닌 이동 생성자를 적용시켜야 할 필요성이 있을 수 있다. 
- 이 때 가장 간단한 방법이 해당 객체를 rvalue reference로 캐스팅하는 것이다. 
- C++ 11 이후부터 C++ 표준 라이브러리에서는 이러한 기능을 하는 std::move 함수를 제공한다. 


```
// std::move의 개략적인 구현 (C++ 14 Ver.)
template <typename T>
decltype(auto) move (T&& param) 
{
  using ReturnType = std::remove_reference_t<T>&&;
  return static_cast<ReturnType>(param);
}
 
TestMove c1("test");
 
TestMove c2 = c1;             // 복사 생성자 호출
TestMove c3 = std::move(c1);  // std::move 함수를 이용해서 c3를 생성할 때 이동생성자를 호출하게 함
```

## 이동 대입 연산자(Move assignment operator)

- 이동 대입 연산자도 rvalue reference를 인자로 받도록 정의되어 있다.
- 내부에서 소유권 이전이 일어난다는 것 외에는 일반적인 대입 연산자와 동일하다. 


```
TestMove& operator= (TestMove&& rhs)
{
  if (&rhs == this) 
    return *this;
 
  name = rhs.name;
 
  rhs.name = nullptr;
 
  cout << "Move assignment operator called!" << endl;
  
  return *this;
}
```

# Move assignment operator

[이동 생성자 및 이동 할당 연산자(C++) - microsoft](https://docs.microsoft.com/ko-kr/cpp/cpp/move-constructors-and-move-assignment-operators-cpp?view=vs-2019)  

## C++ 클래스에 대한 이동 할당 연산자 생성 방법

- 다음 예제와 같이 클래스 형식에 대한 rvalue 참조를 매개 변수로 사용하고 클래스 형식에 대한 참조를 반환하는 빈 할당 연산자를 정의합니다.
```
MemoryBlock& operator=(MemoryBlock&& other)
{
}
```

- 이동 할당 연산자에서 개체를 자체에 할당하려는 경우 작업을 수행하지 않는 조건문을 추가합니다.
```
if (this != &other)
{
}
```

- 조건문에서 할당될 개체로부터 모든 리소스(예: 메모리)를 해제합니다.  
-- 다음 예제에서는 할당될 개체로부터 _data 멤버를 해제합니다.
```
// Free the existing resource.
delete[] _data;
```

- 첫 번째 절차의 2-3단계에 따라 소스 개체의 데이터 멤버를 생성할 개체로 전송합니다.
```
// Copy the data pointer and its length from the
// source object.
_data = other._data;
_length = other._length;

// Release the data pointer from the source object so that
// the destructor does not free the memory multiple times.
other._data = nullptr;
other._length = 0;
```

- 다음 예제와 같이 현재 개체에 대한 참조를 반환합니다.
```
return *this;
```

- 예제
```
// Move constructor.
MemoryBlock(MemoryBlock&& other)
   : _data(nullptr)
   , _length(0)
{
   std::cout << "In MemoryBlock(MemoryBlock&&). length = "
             << other._length << ". Moving resource." << std::endl;

   // Copy the data pointer and its length from the
   // source object.
   _data = other._data;
   _length = other._length;

   // Release the data pointer from the source object so that
   // the destructor does not free the memory multiple times.
   other._data = nullptr;
   other._length = 0;
}

// Move assignment operator.
MemoryBlock& operator=(MemoryBlock&& other)
{
   std::cout << "In operator=(MemoryBlock&&). length = "
             << other._length << "." << std::endl;

   if (this != &other)
   {
      // Free the existing resource.
      delete[] _data;

      // Copy the data pointer and its length from the
      // source object.
      _data = other._data;
      _length = other._length;

      // Release the data pointer from the source object so that
      // the destructor does not free the memory multiple times.
      other._data = nullptr;
      other._length = 0;
   }
   return *this;
}
```

## Overloading move assignment operator

[Move assignment operator - wikipedia](https://en.wikipedia.org/wiki/Move_assignment_operator)  


- To successfully overload the move assignment operator, the following conditions must be met:  
-- Check if the object calling the operator is not calling the operator on itself.  
-- The current object's data is de-allocated.  
-- The object that is being moved from must have its data marked as nullptr (or something to signify the move)  
-- The operator must return a reference to "*this".  
- Consider the following move assignment operator for a simple string class:[2]

```
class String {
    char* data;

public:
    String& operator=(String&& other) {
        if (this != &other) {           // If we're not trying to move the object into itself...
            delete this->data;          // Delete the string's original data.
            this->data = other.data;    // Copy the other string's data into this string.
            other.data = nullptr;       // Finally, reset the other string's data pointer.
        }
        return *this;                   
    }
};
```

# Move semantics and exceptions

- Effective Modern c++ 정리 참고

- [[Effective Modern C++] 항목 29: 이동 연산이 존재하지 않고, 저렴하지 않고, 적용되지 않는다고 가정하라](https://gist.github.com/ChoiChiWon/88cc036543580712d2bee533e6800edc)


# 자동 생성 조건 및 noexcept

- [[Effective Modern C++] 항목 17 : 특수 멤버 함수들의 자동 작성 조건을 숙지하라](https://gist.github.com/ChoiChiWon/05e918cf6c0bf7ae29021ada454b02e8)  
- [[Effective Modern C++] 항목 14 : 예외를 방출하지 않을 함수는 noexcept로 선언하라](https://gist.github.com/ChoiChiWon/133a427d20e3075267dda4f847bf643b)  


# 참고 사이트

## move constructor
[Defining default copy and move - N2904](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2009/n2904.pdf)  
[move constructor - cppreference](https://en.cppreference.com/w/cpp/language/move_constructor)  
[C++11 Tutorial: Introducing the Move Constructor and the Move Assignment Operator](https://smartbear.com/blog/develop/c11-tutorial-introducing-the-move-constructor-and/)  
[Move constructors and move assignment](https://www.learncpp.com/cpp-tutorial/15-3-move-constructors-and-move-assignment/)  
[A Brief Introduction to Rvalue References](https://www.artima.com/cppsource/rvalue.html)  

## Move Semantics
[Modernes C++ Move Semantics and Forwarding](http://www.josuttis.com/talks/Josuttis_MoveNightmare_170517.pdf)  
[What is move semantics? - stackoverflow](https://stackoverflow.com/questions/3106110/what-is-move-semantics)  
[Move semantics and rvalue references in C++11](https://www.cprogramming.com/c++11/rvalue-references-and-move-semantics-in-c++11.html)  
[Move Semantics, Rvalue References,  and Perfect Forwarding](https://www.aristeia.com/TalkNotes/ACCU2011_MoveSemantics.pdf)  
[Move Semantics and Perfect Forwarding in C++11](https://www.codeproject.com/Articles/397492/Move-Semantics-and-Perfect-Forwarding-in-Cplusplus)  
[Move Constructors](http://www.drdobbs.com/move-constructors/184403855)  

## Move assignment operator
[Move assignment operator - cppreference](https://en.cppreference.com/w/cpp/language/move_assignment)  


***

