# 내용

## 1. 사용 금지 멤버 함수 - c++98

- c++98의 접근방식은 그런 함수들을 private으로 선언하고 정의는 하지 않는 것이다.
- 함수들을 의도적으로 정의하지 않아(not defined), 이들에 접근할 수 있는 코드
  (이를테면 멤버 함수나 클래스의 friend 함수)에서 호출한다고 해도 정의가 없어서 링크가 실패하게 한다.

```
@ 예 - c++98에서의 함수 사용 금지 방법

template<class charT, class traits = char_traits<charT>>
class basic_ios : public ios_base
{
private:

   // private 섹션에 선언되어 있으므로 클라이언트가 호출할 수 없다.
   basic_ios(const basic_ios&);				// not defined
   basic_ios& operator=(const basic_ios&);	// not defined
}
```



## 2. 사용 금지 멤버 함수 - c++11

- =delete를 붙인 함수를 삭제된 함수(deleted function)라고 부른다.
- 원하는 함수(예를들어 복사 생성자와 복사 배정 연산자) 선언의 끝에 "=delete"를 붙이는 것이다.
- 삭제된 함수는 어떤 방법으로든 사용할 수 없다.
- 멤버 함수나 friend 함수에서 basic_ios 객체를 복사하려 하면 컴파일이 실패한다.
- 이는 부적절한 용례가 링크 시점에 가서야 발견되는 c++98방식에 비해 개선된 것이다.


```
@ 예 - c++11에서의 함수 사용 금지 방법

template<class charT, class traits = char_traits<charT>>
class basic_ios : public ios_base
{
public:
   basic_ios(const basic_ios&) = delete;
   basic_ios& operator=(const basic_ios&) = delete;
}
```


p.80
- 삭제된 함수는 private이 아니라 public으로 선언하는 것이 관례이다.  
-- 클라이언트 코드가 멤버 함수를 사용하려 할 때, c++은 먼저 그 함수의 접근성을 점검한 후에야 삭제 여부를 점검한다. 
그런데 private 함수를 사용하는 클라이언트 코드에 대해 그 함수가 private이라는 점을 문제 삼는 컴파일러들이 있다. 
사실 함수를 사용할 수 없는 주된 이유가 함수의 접근성 때문이 아니라는 점에서, 이는 오해의 여지를 제공한다.
구식 코드에서 정의되지 않은 private 멤버 함수를 삭제된 함수로 변경할 때에는, 새 함수들을 public으로 선언하면
대체로 더 나은 오류 메시지가 나온다는 점을 명심하기 바란다.



## 3. 장점 - 그 어떤 함수도 삭제할 수 있다.

- delete는 어떤 함수도 삭제할 수 있으나, private은 멤버 함수에만 적용할 수 있다.

```
@ 예

bool isLucky(int number);

bool isLucky(char); = delete;	// char를 배제
bool isLucky(bool); = delete;	// bool를 배제
bool isLucky(double); = delete;	// double과 float를 배제


// 컴파일 에러
// error C2280: 'isLucky(bool)' : 삭제된 함수를 참조하려고 합니다.
isLucky(true);

// ok
int vi = 0;
isLucky(vi);

// 컴파일 에러
// error C2280: 'isLucky(double)' : 삭제된 함수를 참조하려고 합니다.
float vf;
isLucky(vf);
```


# 기억해 둘 사항들

- 정의되지 않은 비공개 함수보다 삭제된 함수를 선호하라.
- 비멤버 함수와 템플릿 인스턴스를 비롯한 그 어떤 함수도 삭제할 수 있다.



# 추가 내용

## copy (and move) semantics delete

```
class MyType 
{
 public:
  // Disable default constructor.
  MyType() = delete;

  // Disable copy (and move) semantics.
  MyType(const MyType&) = delete;
  MyType& operator=(const MyType&) = delete;

  //...
};

// error: call to deleted constructor of 'MyType'
// note: 'MyType' has been explicitly marked deleted here
//   MyType() = delete;
MyType x;

void foo(const MyType& val) 
{
  // error: call to deleted constructor of 'MyType'
  // note: 'MyType' has been explicitly marked deleted here
  //   MyType(const MyType&) = delete;
  MyType copy = val;
}
```


## function 사용

- While the examples above are centered on copy semantics (which is likely the most common case), any function (member or not) can be deleted.
- Since deleted functions participate in overload resolution they can help catch unintended uses. Let’s say we have the following overloaded print function:

```
void print(int value);
void print(absl::string_view str);
```

- Calling print('x') will print the integer value of ‘x’, when the developer likely intended print("x"). We can catch this:

```
void print(int value);
void print(const char* str);

// Use string literals ":" instead of character literals ':'.
void print(char) = delete;
```


- Note that =delete doesn’t affect just function calls. Attempting to take the address of a deleted function will also result in a compilation error:

```
void (*pfn1)(int) = &print;  // ok
void (*pfn2)(char) = &print; // error: attempt to use a deleted function
```

- This example is extracted from a real world application: absl::StrCat(). Deleted functions are valuable any time a particular part of an interface must be restricted.
- Defining destructors as deleted is stricter than making them private (although this is a big hammer and it may introduce more limitations than intended)


## 소멸자 delete / [] 생성 제한

```
// A _very_ limited type:
//   1. Dynamic storage only.
//   2. Lives forever (can't be destructed).
//   3. Can't be a member or base class.
class ImmortalHeap 
{
 public:
  ~ImmortalHeap() = delete;
  //...
};

Yet another example, this time we want to only allow the allocation of non-array objects:
// Don't allow new T[].
class NoHeapArraysPlease 
{
 public:
  void* operator new[](std::size_t) = delete;
  void operator delete[](void*) = delete;
};

// OK
auto p = new NoHeapArraysPlease;


// error: call to deleted function 'operator new[]'
// note: candidate function has been explicitly deleted
//   void* operator new[](std::size_t) = delete;
auto pa = new NoHeapArraysPlease[10];
```


- [[C++11] "default" and "delete" keyword](http://sweeper.egloos.com/2995404)
- [Function declaration](https://en.cppreference.com/w/cpp/language/function#Deleted_functions)
- [명시적으로 기본 설정 및 삭제된 함수](https://docs.microsoft.com/ko-kr/cpp/cpp/explicitly-defaulted-and-deleted-functions?view=vs-2017)
- [Explicitly Defaulted and Deleted Functions in C++ 11](https://www.geeksforgeeks.org/explicitly-defaulted-deleted-functions-c-11/)
- [C++11 deleted functions (`= delete`)](https://abseil.io/tips/143)
***
