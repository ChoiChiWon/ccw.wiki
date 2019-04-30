# 내용

## 1. 초기화 갈무리(init capture)


- 객체를 클로저 안으로 이동(이동 전용 객체(이를테면 std::unique_ptr나 std::future 등)를 클로저 안으로 들여오려는 경우 등)하는 방법을 c++14에서 제공(c++11 미지원)한다.  
- 초기화 갈무리로는 다음과 같은 것들을 지정할 수 있다.  
-- 람다로부터 생성되는 클로저 클래스에 속한 자료 멤버의 이름  
-- 그 자료 멤버를 초기화하는 표현식  


```
// 초기화 갈무리를 이용해서 std::unique_ptr를 클로저 안으로 이동하는 예

class Widget
{
public:
   bool isValidated() const;
   bool isProcessed() const;
   bool isArchived() const;
   
private:
};

// Widget을 생성
auto pw = std::make_unique<Widget>();

// 여기서 *pw를 조작한다.
...

// 클로저의 자료 멤버를 std::move(pw)로 초기화한다.
auto func = [pw = std::move(pw)]
{
   return pw->isValidated() && pw->isArchived();
}
```

- "="의 좌변은 클로저 클래스 안의 자료 멤버(클로저에서 사용할)의 이름이고, 우변은 그것을 초기화하는 표현식이다.  
- 좌변의 범위는 해당 클로저 클래스의 범위이고, 우변의 범위는 람다가 정의되는 지점의 범위와 동일하다.  
- 위의 예에서 "=" 좌변의 이름 pw는 클로저 클래스 안의 자료 멤버를 지칭하는 반면 우변의 이름 pw는 람다 이전에 선언된 객체, 즉 std::make_unique 호출로 초기화한 변수를 지칭한다.  
- "pw = std::move(pw)"는 클로저 안에서 자료 멤버 pw를 생성하되, 지역 변수 pw에 std::move를 적용한 결과로 그 자료 멤버를 초기화하라"는 뜻이다.  


```
// 클로저 안의 자료 멤버를 make_unique 호출 결과로 초기화
auto func = [pw = std::make_unique<Widget>()]
{
   return pw->isValidated() && pw->isArchived();
}
```



## 2. 이동 갈무리를 흉내 내는 방법

- 갈무리할 객체를 std::bind가 산출하는 함수 객체로 이동하고, 그 '갈무리된' 객체에 대한 참조를 람다에 넘겨준다.


```
// 지역 std::vector를 생성해서 거기에 적절한 값들을 추가한 후 클로저 안으로 이동하는 예제


// 클로저 안으로 이동할 객체
std::vector<double> data;

// data에 자료를 채운다.
...

// c++14의 초기화 갈무리
auto func = [data = std::move(data)]
{
   // 여기서 data를 사용
}

// c++11에서 초기화 갈무리를 흉내 내는 방법
auto func = 
   std::bind(
      [](const std::vector<double>& data)
	  {
	     // 여기서 data를 사용
		 std::move(data)
	  });
```


## 3. 바인드 객체

- std::bind가 돌려주는 함수 객체를 바인드 객체라고 부른다.
- std::bind의 첫 인수는 호출 가능한 객체이고, 나머지 인수들은 그 객체에 전달할 값들을 나타낸다.
- 바인드 객체는 std::bind에 전달된 모든 인수의 복사본들을 포함한다. 각 왼값 인수에 대해, 비인드 객체에는 그에 해당하는 복사 생성된 객체가 있다.


### 람다 operator() 멤버 함수 const
- 람다로부터 만들어진 클로저 클래스의 operator() 멤버 함수는 const이다. 이 때문에 람다 본문 안에서 클로저의 모든 자료 멤버는 const가 된다. 
- 그러나 바인드 객체 안의 이동 생성된 data 복사본은 const가 아니다.
- 람다 안에서 data 복사본이 수정되지 않게 하려면 지금 예제에서처럼 람다의 매개변수를 const에 대한 참조로 선언해야 한다.
- 만일 변이 가능한 람다를 사용한다면, 즉 람다를 mutable로 선언하면, 해당 클로저 클래스의 operator()는 const로 선언되지 않을 것이므로 람다의 매개변수 선언에서 const를 제거해야 마땅하다.


```
// c++11에서 초기화 갈무리를 흉내 내는 방법
auto func = 
   std::bind(
      [](const std::vector<double>& data)
	  {
	     // 여기서 data를 사용
		 std::move(data)
	  });
```

- 바인드 객체는 std::bind에 전달된 모든 인수의 복사본을 저장하므로, 이 예의 바인드 객체는 람다가 산출한 클로저(std::bind의 첫 인수)의 복사본도 저장한다. 
- 따라서 그 클로저의 수명은 바인드 객체의 수명과 같다. 
- 이는 클로저가 존재하는 한 이동 갈무리를 흉내 내는 객체를 담은 바인드 객체도 존재함을 똣한다는 점에서 중요하다.



## 4. c++11에서 이동 갈무리를 흉내 내는 방법

- 객체를 c++11 클로저 안으로 이동 생성하는 것은 불가능하나, 객체를 c++11 바인드 객체 안으로 이동 생성하는 것은 가능하다.
- c++11에서 이동 갈무리를 흉내 내는 방법은, 객체를 바인드 객체 안으로 이동 생성하고, 이동 생성된 객체를 람다에 참조로 전달하는 것이다.
- 바인드 객체의 수명이 클로저의 수명과 같으므로, 바인드 객체 안의 객체들을 마치 클로저 안에 있는 것처럼 취급하는 것이 가능하다.


```
// 클로저 안에서 std::unique_ptr를 생성하는 예 - c++14


// 클로저 안에서 pw를 생성한다.
auto func = [pw = std::make_unique<Widget>()]
{
   return pw->isValidated() && pw->isArchived();
}

// 이를 c++11에서 흉내 낸 것
auto func = 
   std::bind(
      [](const std::uniquq_ptr<Widget>& pw)
	  {
	     return pw->isValidated() && pw->isArchived(); },
		 std::make_uniquq<Widget>()
	  );
```




# 기억해 둘 사항들

- 객체를 클로저 안으로 이동할 때에는 c++14의 초기화 갈무리를 사용하라.
- c++11에서는 직접 작성한 클래스나 std::bind로 초기화 갈무리르 흉내 낼 수 있다.



# 추가 내용

[Lambdas Part 2: Capture Lists and Stateful Closures](https://arne-mertz.de/2015/11/lambdas-part-2-capture-lists-and-stateful-closures/)  
[[C++14] Generalized lambda capture](http://sweeper.egloos.com/3148118)  
[Generalized Lambda Expressions in C++14](https://www.geeksforgeeks.org/generalized-lambda-expressions-c14/)  
[Generalized capture](https://riptutorial.com/cplusplus/example/1950/generalized-capture)  
***
