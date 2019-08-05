# 질문

- 어떠한 경우 forwarding 실패가 발생하는가? (forwarding 문제점)

***


## forwarding 문제점

```
void Foo(int& i)
{
    std::cout << "Value: " << i << std::endl;
}
 
void ForwardThis(int& i)
{
    Foo(i);
}
 
int main()
{
    int a = 1;
 
    ForwardThis(a);
    ForwardThis(1);     // error
 
    return 0;
}
```

- L-Value 레퍼런스는 오른쪽 값으로 L-Value 만 받을 수 있다.
- 하지만 1은 L-Value가 아니라 R-Value이다. 


### 오버로드 함수를 통한 해결

- 오버로드를 통해서 문제를 해결할 수는 있으나 인자값이 많아지만 많아질수록 그에 대응하는 모든 오버로드 함수를 제공해야 한다.


```
// 오버로드 함수 제공

void Foo(const int& i)
{
    std::cout << "Passed Value: " << i << std::endl;
}
 
void ForwardThis(const int& i)
{
    Foo(i);
}
```


### perfect forwarding 해결


```
void Foo(int& i)
{
    std::cout << "Value: " << i << std::endl;
}

void Foo(const int& i)
{
    std::cout << "const Value: " << i << std::endl;
}

// R-Value reference
void ForwardThis(int&& i)
{
    Foo(i);
}

void Test()
{
    int a = 1;
	
    ForwardThis(std::move(a));   // ok

    ForwardThis(1);  // ok
}
```

# std::forward 예제


```
struct Foo
{
    Foo(const int&) { std::cout << "l-value" << std::endl; }
    Foo(int&&) { std::cout << "r-value" << std::endl; }
};

template <typename T>
static std::shared_ptr<Foo> Factory(T&& v)
{
    return std::shared_ptr<Foo>(new Foo(v));
}

static void Test1()
{
   int a = 0;

   auto f1 = Factory(a);   // l-value 호출

   auto f2 = Factory(1);   // l-value 호출
}
```

- r-value reference 생성자가 정상적으로 호출되지 않는다.
- r-value reference 인자로 받는 Factory() 함수를 오버로딩 해줘야 가능

```
template <typename T>
static std::shared_ptr<Foo> Factory(T&& v)
{
    return std::shared_ptr<Foo>(new Foo(std::move(v)));
}
```

- perfect forwarding을 이용해서 함수의 인자를 생성자로 직접 전달 할 수 있게함

```
struct Foo
{
    Foo(const int&) { std::cout << "l-value" << std::endl; }
    Foo(int&&) { std::cout << "r-value" << std::endl; }
};

template <typename T>
static std::shared_ptr<Foo> Factory(T&& v)
{
    return std::shared_ptr<Foo>(new Foo(std::forward<T>(v)));
}

static void Test1()
{
    int a = 0;

    auto f1 = Factory(a);   // l-value 호출

    auto f2 = Factory(1);   // r-value 호출
}
```
