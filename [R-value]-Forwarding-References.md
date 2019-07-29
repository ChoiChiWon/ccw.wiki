# 질문

- Forwarding references 란 무엇을 의미하는가?
- cv-qualified type 이란?

***

## Forwarding

- 함수가 자신의 인자를 다른 함수로 넘기는 것을 Forwarding라고 한다.

```
template<typename T>
void foo(T&& param) 
{
   f(std::forward<T>(param)); // f로 forward 함
}
```

## Forwarding references 정의

- 각종 사이트에서 정의한 내용


[Is this a forwarding reference? - stackoverflow](https://stackoverflow.com/questions/40819058/is-this-a-forwarding-reference)  

- A forwarding reference is an rvalue reference to a cv-unqualified template parameter


[RValue-Reference, Move Constructor and Perfect Forwarding ](https://xuhongxu.com/2019/06/rvalue-reference-move-constructor-and-perfect-forwarding/)  

- Forwarding references are a special kind of references that preserve the value category of a function argument.

```
template<class T>
int f(T&& x) {                    // x is a forwarding reference
    return g(std::forward<T>(x)); // and so can be forwarded
}

int main() {
    int i;
    f(i); // argument is lvalue, calls f<int&>(int&), std::forward<int&>(x) is lvalue
    f(0); // argument is rvalue, calls f<int>(int&&), std::forward<int>(x) is rvalue
}
```


## cv-qualified type

- cv의 c는 const를 의미하고 v는 휘발성을 의미함
- const , volatile , mutable 등
- cv-unqualified type은 cv-qualified가 아닌 모든 type을 의미한다.

[cv (const and volatile) type qualifiers - cppreference](https://en.cppreference.com/w/cpp/language/cv)  

## 기타 참고 사이트


[Binding priority of forwarding reference - stackoverflow](https://stackoverflow.com/questions/46997165/binding-priority-of-forwarding-reference)  

- A forwarding reference is an rvalue reference to a cv-unqualified template parameter that does not represent a template parameter of a class template (during class template argument deduction ([over.match.class.deduct])).


[Forwarding references - cppreference](https://en.cppreference.com/w/cpp/language/reference#Forwarding_references)  

- Forwarding references are a special kind of references that preserve the value category of a function argument,
- making it possible to forward it by means of std::forward. 


[Lecture Slides for the C++ Programming Language](https://books.google.co.kr/books?id=MmCWCwAAQBAJ&pg=PA608&lpg=PA608&dq=A+forwarding+reference+is+an+rvalue+reference+to+a+cv-unqualified+template+parameter&source=bl&ots=fTaB98zSS_&sig=ACfU3U1F2Vk3K2TjPkiABkIvDwBxXWHnBQ&hl=ko&sa=X&ved=2ahUKEwiq3eby69njAhXNM94KHcHaCkYQ6AEwBHoECAkQAQ#v=onepage&q=A%20forwarding%20reference%20is%20an%20rvalue%20reference%20to%20a%20cv-unqualified%20template%20parameter&f=false)  

- A cv-unqualified rvalue reference that appears in a type-deducing context for template parameters is called a forwarding reference.

```
Forwarding References Example

template <typename T>
void f(T&& p);

void main()
{
	int i = 42;
	const int ci = i;
	const int& rci = i;
	
	f(i);	// i is lvalue with type int
		// T is int&
		// p has type int&
				
	f(ci);	// ci is lvalue with type const int
		// T is const int&
		// p has type const int&
			
	f(rci);	// rci is lvalue with type const int&
		// T is const int&
		// p has type const int&
			
	f(2);	// 2 is rvalue with type int
		// T is int
		// p has type int&&
			
	f(std::move(i));    // std::move(i) is rvalue with type int&&
			    // T is int
			    // p has type int&&

}
```
