

# 내용


## 1. 0과 NULL 정의

- 리터럴 0은 int이지 포인터가 아니다. 포인터만 사용할 수 있는 위치에 0이 있으면 c++은 마지못해 그것을 널 포인터로 해석한다.
- 정의를 보면 NULL은 __cplusplus 일 경우 0으로 정의하고 있다.


```
#ifndef NULL
	#ifdef __cplusplus
		#define NULL 0
	#else
		#define NULL ((void*)0)
	#endif
#endif
```



## 2. 중복적재 호출

- 0이나 NULL로 그런 중복적재 함수를 호출했을 때, 포인터를 받는 중복적재가 호출되는 일은 없다.
- f(NULL);은 소스 코드의 와관상 의미("NULL, 즉 널 포인터로 f를 호출한다")와 실제 의미("널 포인터가 아닌 어떤 정수 f를 호출한다")가 서로 모순된다.
- 이러한 직관에 반하는 행동 때문에 c++98 프로그래머들은 포인터 형식과 정수 형식들에 대해서는 중복적재를 피하라는 지침을 따랐다.


```
@ 예

// f의 세가지 중복 적재
void f(int);
void f(bool);
void f(void*);

void Test()
{
	f(0);		// f(int)를 호출
	f(NULL);	// f(int)를 호출
	f(nullptr);	// f(void*)를 호출
}
```



## 3. nullptr 장점

- nullptr는 모든 형식의 포인터이다. ( nullptr의 실제 형식은 std::nullprt_t )
- std::nullptr_t는 모든 생(raw) 포인터 형식으로 암묵적으로 변환되며, 이 덕분에 nullptr는 마치 모든 형식의 포인터처럼 행동한다.
- 앞에서 나온 중복잭재 함수 f를 nullptr로 호출하면 void* 중복적재(즉, 포인터를 받는 버전)가 호출된다. (nullptr가 정수 형석으로 해석되지 않음)


## 4. nullptr는 코드의 명확성도 높여준다.

- auto 변수가 관여하는 상황에서 리턴값이 포인터형식인지 정수형식인지 명확히 말 할 수 없는 상황이 발생한다.
- nullptr를 사용하면 포인터 형식임이 명백해진다.


```
@ 예
void Test()
{
   auto result = findRecord(/*인수들*/);
 
   // 이 문맥에서 0(result와 비교하는)은 포인터 형식으로도, 정수 형식으로도 작용할 수 있다.
   if (result == 0)
   {
     ...
   }
   
   // result는 포인터 형식이 명확하다.
   if (result == nullptr)
   {
     ...
   }
}
```


   
## 5. 템플릿에서의 nullptr 사용

p.65

- 첫 호출의 문제는, localAndCall을 0에 넘겨주면 컴파일러가 0의 형식을 파악하기 위해
텀플릿 형식 연역을 적용하는데, 0의 형식은 항상 int라는 것이다. 그래서 이 lockAndCall 호출에 대한
텀플릿 인스턴스 내부에서 매개변수 ptr 형식은 int가 된다. 안타깝게도 이는 lockAndCall 내부의 func 호출에
int가 전달된다는 뜻이다. int는 f1이 기대하는 std::shared_ptr<Widget> 매개변수와 호환되지 않으므로 컴파일 오류가 난다.
lockAndCall을 호출할 때의 의도는 0이 널 포인터로 쓰이도록 하는 것이었지만, 실제로는 0이 평범한 int가 된 것이다.
이 int를 std::share_ptr<Widget>으로서 f1에 넘겨주는 것은 형식 오류에 해당한다.

- 정리하자면, 0으로 lockAndCall을 호출하는 것이 실패하는 이유는 std::shared_ptr<Widget>을 
요구하는 함수에 int가 전달되기 때문이다.

- NULL을 이용한 호출의 분석도 이와 본질적으로 동일하다. NULL이 lockAndCall에 전달되면 매개변수 ptr는
정수 형식으로 연역되며, std::unique_ptr<Widget>을 기대하는 f2에 ptr(int든 int 비슷한 형식이든)를 넘겨주면
형식 오류가 발생한다.

- 반면, nullptr를 이용한 호출에는 아무 문제가 없다. nullptr가 lockAndCall에 전달되면 ptr의 형식은
std::nullptr_t로 연역된다. ptr를 f3에 전달하면 std::nullptr_t에서 Widget*로의 암묵적 변환이 일어난다.
std::nullptr_t는 암묵적으로 모든 포인터 형식으로 변환되기 때문이다.


```
@ 예
int 	f1(std::shared_ptr<Widget> spw);
double 	f2(std::unique_ptr<Widget> upw);
bool	f3(Widget* pw);


template<typename FuncType,
         typename MuxType,
         typename PtrType>
	decltype(auto) lockAndCall(FuncType func,
                                   MuxType& nutex,
                                   PtrType ptr)
{
	using MuxGuard = std::lock_guard<MutType>;
	
	NuxGuard g(mutex);
	return func(ptr);
}


void Test()
{
   auto result1 = localAndCall(f1, f1m, 0);	// 오류

   auto result2 = localAndCall(f2, f2m, NULL);	// 오류

   auto result3 = localAndCall(f3, f3m, nullptr);	// ok
}
```



# 기억해둘 사항들

- 0과 NULL보다 nullptr를 선호하라.
- 정수 형식과 포인터 형식에 대한 중복적재를 피하라.


# 추가 내용

## std::nullptr_t

[cppreference.com](https://en.cppreference.com/w/cpp/types/nullptr_t)
***
  
  
- Defined in header  : cstddef 
- typedef decltype(nullptr) nullptr_t;	(since C++11)
  
- std::nullptr_t is the type of the null pointer literal, nullptr. It is a distinct type that is not itself a pointer type or a pointer to member type.
  
- Example  
-- If two or more overloads accept different pointer types, an overload for std::nullptr_t is necessary to accept a null pointer argument.


```
#include <cstddef>
#include <iostream>
 
void f(int* pi)
{
   std::cout << "Pointer to integer overload\n";
}
 
void f(double* pd)
{
   std::cout << "Pointer to double overload\n";
}
 
void f(std::nullptr_t nullp)
{
   std::cout << "null pointer overload\n";
}
 
int main()
{
    int* pi; double* pd;
 
    f(pi);
    f(pd);
    f(nullptr); // would be ambiguous without void f(nullptr_t)
    // f(0);  	// ambiguous call: all three functions are candidates
    // f(NULL); // ambiguous if NULL is an integral null pointer constant 
                // (as is the case in most implementations)
}
Output:

Pointer to integer overload
Pointer to double overload
null pointer overload
```