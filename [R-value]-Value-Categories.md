# 분류 기준
- 값이 식별성(identity)을 가지고 있는가?
- 값이 메모리에서 이동(move)할 수 있는가?
- move 될 수 있는지를 기준으로 lvalue와 rvalue를 나눈다.
- identity를 가지는지 아닌지로 glvalue와 prvalue로 나눈다.


# lvalue (left-hand side value)

- identity를 가지지만, move 될 수 없는 경우

## lvalue expressions
- 모든 변수, 함수, 배열의 이름
- 전위 증감 표현식
- 문자열 리터럴
- lvalue 참조
- lvalue 참조 캐스팅

## 특징
- 대입문의 좌측에 올 수 있다.
- &연산자로 값의 주소를 얻어올 수 있다.
- 표현식이 끝나더라도 값이 살아있다.


# prvalue (pure right-hand side value)

- identity를 가지지 않고 move 될 수 있는 경우
- c++03까지의 rvalue와 같다.
- non-reference를 리턴하는 함수의 실행결과나 non-reference로의 타입 캐스팅 혹은 숫자 boolean 리터럴이 여기에 속한다.

## prvalue expressions
- 모든 리터럴 값. (문자열 리터럴 제외)
- 후위 증감 표현식.

## 특징
- 대입문의 우측에 올 수 있다.
- 주소가 없다.


# xvalue (expiring value)

- identity를 가지고 move 될 수 있는 경우
- expression이 끝나고 expression이 의미하던 주소로 접근했을 때 값이 존재할 수도 있고, 존재 하지 않을 수도 있다.
- rvalue reference를 리턴하는 함수의 결과값이나 rvalue reference로 타입 캐스팅하는 expression이 xvalue에 해당한다.
- 어떤 데이터든 먼저 메모리 위에 저장되어야 하는데, prvalue가 메모리에 올라온 순간 주소를 갖게 되므로 prvalue가 아니게 된다.
- 컴파일러는 이러한 prvalue를 임시객체에 담은 뒤 구체화하는데 이러한 데이터성 임시객체를 xvalue라고 한다.
- 이 임시객체는 데이터를 제공하기 위해 만들어졌으므로, 내용물을 이동할 수 있고 임시객체는 주소를 갖으므로, 위치성 정보도 갖게된다.
- 다만, 이 임시객체는 컴파일러만 접근할 수 있기 때문에, 직접적으로는 임시객체의 주소를 구할 수 없다.

## xvalue expressions
- 표현식 안에서 구체화된 rvalue의 임시객체
- rvalue 참조
- rvalue 참조 캐스팅 (캐스팅 결과가 rvalue이므로 임시객체로 만든다.)


# glvalue (generalized lvalue)
- identity를 가지는 lvalue와 xvalue는 glvalue로 분류된다.
- identity를 가진다는 것은 해당 expression이 끝나도 object는 남아 있다는 것이다.

# rvalue (right-hand side value)
- 메모리에서 이동될 수 있는 xvalue와 prvalue는 rvalue로 분류된다.
- 이동이란 어떤 공간의 데이터가 다른 공간으로 옮겨지는 작업이다.
- 이동이 완료된 후에는 원래 자리에 데이터가 남지 않는다.


# Value Category - example
[Value Category Meanings](https://riptutorial.com/cplusplus/example/2602/value-category-meanings)


- Expressions in C++ are assigned a particular value category, based on the result of those expressions. Value categories for expressions can affect C++ function overload resolution.
- Value categories determines two important-but-separate properties about an expression. One property is whether the expression has identity. An expression has identity if it refers to an object that has a variable name. The variable name may not be involved in the expression, but the object can still have one.
- The other property is whether it is legal to implicitly move from the expression's value. Or more specifically, whether the expression, when used as a function parameter, will bind to r-value parameter types or not.
- C++ defines 3 value categories which represent the useful combination of these properties: lvalue (expressions with identity but not movable from), xvalue (expressions with identity that are moveable from), and prvalue (expressions without identity that are moveable from). C++ does not have expressions which have no identity and cannot be moved from.
- C++ defines two other value categories, each based solely on one of these properties: glvalue (expressions with identity) and rvalue (expressions that can be moved from). These act as useful groupings of the prior categories.
This graph serves as an illustration:

![](http://i.stack.imgur.com/C09fH.png)

## glvalue - example

- A glvalue (a "generalized lvalue") expression is any expression which has identity, regardless of whether it can be moved from or not. This category includes lvalues (expressions that have identity but can't be moved from) and xvalues (expressions that have identity, and can be moved from), but excludes prvalues (expressions without identity).
- If an expression has a name, it's a glvalue:

```
struct X { int n; };
X foo();

X x;
x; // has a name, so it's a glvalue
std::move(x); // has a name (we're moving from "x"), so it's a glvalue
              // can be moved from, so it's an xvalue not an lvalue

foo(); // has no name, so is a prvalue, not a glvalue
X{};   // temporary has no name, so is a prvalue, not a glvalue
X{}.n; // HAS a name, so is a glvalue. can be moved from, so it's an xvalue
```

## lvalue - example

- An lvalue expression is an expression which has identity, but cannot be implicitly moved from. Among these are expressions that consist of a variable name, function name, expressions that are built-in dereference operator uses and expressions that refer to lvalue references.
- The typical lvalue is simply a name, but lvalues can come in other flavors as well:

```
struct X { ... };

X x;         // x is an lvalue
X* px = &x;  // px is an lvalue
*px = X{};   // *px is also an lvalue, X{} is a prvalue

X* foo_ptr();  // foo_ptr() is a prvalue
X& foo_ref();  // foo_ref() is an lvalue
```

##  prvalue - example

- A prvalue (pure-rvalue) expression is an expression which lacks identity, whose evaluation is typically used to initialize an object, and which can be implicitly moved from. These include, but are not limited to:

```
Expressions that represent temporary objects, such as std::string("123").
A function call expression that does not return a reference
A literal (except a string literal - those are lvalues), such has 1, true, 0.5f, or 'a'
A lambda expression
```

- The built-in addressof operator (&) cannot be applied on these expressions.


## rvalue - example

- An rvalue expression is any expression which can be implicitly moved from, regardless of whether it has identity.
- More precisely, rvalue expressions may be used as the argument to a function that takes a parameter of type T && (where T is the type of expr). Only rvalue expressions may be given as arguments to such function parameters; if a non-rvalue expression is used, then overload resolution will pick any function that does not use an rvalue reference parameter. And if none exist, then you get an error.
The category of rvalue expressions includes all xvalue and prvalue expressions, and only those expressions.
The standard library function std::move exists to explicitly transform a non-rvalue expression into an rvalue. More specifically, it turns the expression into an xvalue, since even if it was an identity-less prvalue expression before, by passing it as a parameter to std::move, it gains identity (the function's parameter name) and becomes an xvalue.

```
Consider the following:
std::string str("init");                       //1
std::string test1(str);                        //2
std::string test2(std::move(str));             //3

str = std::string("new value");                //4 
std::string &&str_ref = std::move(str);        //5
std::string test3(str_ref);                    //6
```

- std::string has a constructor which takes a single parameter of type std::string&&, commonly called a "move constructor". However, the value category of the expression str is not an rvalue (specifically it is an lvalue), so it cannot call that constructor overload. Instead, it calls the const std::string& overload, the copy constructor.
- Line 3 changes things. The return value of std::move is a T&&, where T is the base type of the parameter passed in. So std::move(str) returns std::string&&. A function call who's return value is an rvalue reference is an rvalue expression (specifically an xvalue), so it may call the move constructor of std::string. After line 3, str has been moved from (who's contents are now undefined).
- Line 4 passes a temporary to the assignment operator of std::string. This has an overload which takes a std::string&&. The expression std::string("new value") is an rvalue expression (specifically a prvalue), so it may call that overload. Thus, the temporary is moved into str, replacing the undefined contents with specific contents.
- Line 5 creates a named rvalue reference called str_ref that refers to str. This is where value categories get confusing.
- See, while str_ref is an rvalue reference to std::string, the value category of the expression str_ref is not an rvalue. It is an lvalue expression. Yes, really. Because of this, one cannot call the move constructor of std::string with the expression str_ref. Line 6 therefore copies the value of str into test3.
- To move it, we would have to employ std::move again.


## xvalue - example

- An xvalue (eXpiring value) expression is an expression which has identity and represents an object which can be implicitly moved from. The general idea with xvalue expressions is that the object they represent is going to be destroyed soon (hence the "eXpiring" part), and therefore implicitly moving from them is fine.

```
struct X { int n; };
extern X x;

4;                   // prvalue: does not have an identity
x;                   // lvalue
x.n;                 // lvalue
std::move(x);        // xvalue
std::forward<X&>(x); // lvalue
X{4};                // prvalue: does not have an identity
X{4}.n;              // xvalue: does have an identity and denotes resources
                     // that can be reused
```



# 참고 사이트

[Value categories, and references to them - microsoft](https://docs.microsoft.com/en-us/windows/uwp/cpp-and-winrt-apis/cpp-value-categories)  
[value categories - cppreference](https://en.cppreference.com/w/cpp/language/value_category)  
[What are rvalues, lvalues, xvalues, glvalues, and prvalues? - stackoverflow](https://stackoverflow.com/questions/3601602/what-are-rvalues-lvalues-xvalues-glvalues-and-prvalues)  
[Value Categories in C++17](https://medium.com/@barryrevzin/value-categories-in-c-17-f56ae54bccbe)  
[Glvalue real examples and explanation? - stackoverflow](https://stackoverflow.com/questions/27364787/glvalue-real-examples-and-explanation)  
[Building intuition on Value Categories](http://marcodiiga.github.io/building-intuition-on-value-categories)  
[c++ references - slideshare](https://www.slideshare.net/corehard_by/c-references)  
***
