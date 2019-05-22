# 내용

## 1. 오른값 참조 vs 보편 참조 1


### 오른값 참조

- 오른값 참조는 이동할 수 있는 객체에만 묶인다.
- 어떤 매개변수가 오른값 참조라면, 그 참조에 묶인 객체를 이동할 수 있음이 확실하다.
- 그런 객체를 다른 함수에 넘겨주되 그 함수가 객체의 오른값 성질을 활용할 수 있도록 넘겨주어야 하는 경우도 흔히 생긴다.
- 이를 위해서는 그런 객체에 묶이는 매개변수를 오른값으로 캐스팅해야 한다. (std::move 를 사용)

```
// 오른값 참조
class Widget
{
   Widget(Widget&& rhs);	// rhs는 이동이 가능한 객체를 참조함이 확실하다.
   ...
};

// std::move 사용
class Widget
{
public:
   Widget(Widget&& rhs)	        // rhs는 오른값 참조
     : name(std::move(rhs.name)),
	 p(std::move(rhs.p))
	 { ... }
	 
private:
  std::string name;
  std::shared_prt<SomeDataStructure> p;
   
};
```

### 보편 참조

- 이동에 적합한 객체에 묶일 수도 있고 아닐 수도 있다
- 보편 참조는 오른값으로 초기화되는 경우에만 오른값으로 캐스팅되어야 한다.
- std::forward가 하는 일이 바로 그것이다.

```
class Widget
{
public:
   template<typename T>
   void setName(T&& newName)	// newName은 보편 참조
   {
      name = std::forward<T>(newName);
   }
};
```


## 2. 오른값 참조 vs 보편 참조 2

- 오른값 참조를 다른 함수로 전달할 때에는 오른값으로의 무조건 캐스팅을 적용해야 한다(std::move를 통해서)
- 한편 보편 참조를 다른 함수로 전달할 때에는 오른값으로의 조건부 캐스팅을 적용해야 한다(std::forward를 통해서)
- 오른값 참조에 std::forward를 사용해도 원하는 행동이 일어나게 하는 것이 가능하지만, 소스코드가 장황하고 실수의 여지가 있으며 관용구에 벗어난 모습이 된다. 
- 따라서 오른값 참조에 std::forward를 사용하는 것은 피해야 한다.
- 보편 참조에 std::move를 사용하는 것은 더 나쁘다. 그러면 왼값(이를테면 지역 변수)이 의도치 않게 수정되는 결과가 빚어질 수 있기 때문이다.


```
class Widget
{
public:
   template<typename T>
   void setName(T&& newName)		// 보편 참조
   {					// 컴파일되긴 하지만 아주아주 나쁘다.
      name = std::move(newName);
   }
   
private:
   std::string name;
   std::shared_ptr<SomeDataStructure> pl
};

void Test()
{
   std::string getWidgetName();	// 팩토리 함수
   
   Widget w;
   
   auto n = getWidgetName();	// n은 지역 변수
   
   w.setName(n);		// n을 w로 이동한다.
   
   ...				// 이제 n의 값은 알 수 없다.
}
```

- setName은 내부적으로 std::move를 이용해서 참조 인수를 오른값으로 무조건 캐스팅한다.
- 그러면 n의 값이 w.name으로 이동하며, setName의 실행이 끝나서 다시 호출 지점으로 돌아갔을 때 n은 미지정 값(unspecified value)을 가진다.
- setName은 자신의 매개변수를 수정하지 말아야 하므로 const를 명시하는 것이 바람직하지만, 보편 참조는 const일 수 없다(항목 24 참고).


### setName을 const 왼값에 대한 버전과 오른값에 대한 버전 두 가지로 중복적재했을 경우

```
// setName을 const 왼값에 대한 버전과 오른값에 대한 버전 두 가지로 중복적재 사용 예
class Widget
{
public:
   void setName(const std::string& newName)	// const 왼값으로 name을 설정
   { name = newName; }
   
   void setName(std::string&& newName) 	        // 오른값으로 name을 설정
   { name = std::move(newName); }
};
```

- 작성하고 유지보수해야 할 소스 코드의 양이 늘었다(템플릿 함수 하나가 비템플릿 함수 두개로 변했다). 
- 효율성이 떨어질 수 있다.


예를 들어 setName을 이런 식으로 사용한다고 하자  
w.setName("Adela Novak");  

p.184  
- 보편 참조를 받는 버전의 setName에서는 문자열 리터럴 "Adela Novak"이 그대로 setName으로 넘어가서 w 안의 std::string 자료 멤버에 대한 배정 연산자의 인수로 쓰인다.  
- 즉, 그 문자열 리터럴이 w의 자료 멤버 name에 직접 배정되며, 임시 std::string 객체는 생성되지 않는다.  
- 그러나 중복적재된 setName 버전들에서는 문자열 리터럴로부터 임시 std::string 객체가 생성되어서 setName의 매개변수에 묶이고,
- 그 임시 std::string이 w의 자료 멤버로 이동한다. 즉, setName을 한 번 호출했을 때 std::strign이 w의 자료 멤버로 이동한다.  
- 즉, setName을 한 번 호출했을 때 std::string 생성자가 한 번(임시 객체 생성을 위해),  
- std::string 이동 배정 연산자가 한 번(newName을 w.name으로 이동하기 위해),  
- 그리고 std::string 소멸자가 한 번(임시 객체를 파괴하기 위해) 실행 될 수 있는 것이다.   

## 3. 왼값과 오른값에 대한 중복적재 문제점

- 설계의 규모가 변성(scalability)이 나쁘다는 것이 가장 심각한 문제이다.  
-- Widget::setName은 매개변수를 하나만 받으므로 중복적재가 두 개면 되었다.  
-- 그러나 매개변수가 더 많고 각 매개변수가 왼값일 수도 있고 오른값일 수도 있다면 중복적재의 수가 기하급수적으로 증가한다.  
- 함수들, 구체적으로 함수템플릿들 중에는 왼값일 수도 있고 오른값일 수도 있는 매개변수들을 무제한으로 받는 것들이 있다는 점이다.


```
// std::make_shared와 c++14의 std::make_unique(항목 21 참고)

template<class T, class... Args>	// c++11 표준에서 발췌
shared_ptr<T> make_shared(Args&&... args);

template<class T, class... Args>
unique_ptr<T> make_unique(Args&&... args);
```

- 이런 함수들에 대해서는 왼값과 오른값에 대한 중복적재가 현실적으로 불가능하다.
- 유일한 방안은 보편 참조이다.
- 이런 함수의 내부에서 보편 참조 매개변수를 다른 함수에 전달할 때에는 다름 아닌 std::forward를 적용한다.


## 4. std::move(오른값 참조의 경우)나 std::forward(보편 참조의 경우)를 적용하는 것은 해당 참조의 마지막 사용이어야 한다.

- 오른값 참조나 보편 참조에 묶인 객체를 한 함수 안에서 여러 번 사용하기도 한다.
- 그 객체를 다 사용하기 전에 다른 객체로 이동하는 일은 피해야 한다.


```
template<typename T>		// text는 보편 참조
void setSignText(T&& text)
{
   sign.setText(text);		// text를 사용하되 수정하지는 않는다.
   
   auto now = std::chrono::system_click::now();
   
   signHistory.add(now, std::forward<T>(text));	// text를 오른값으로 조건부 캐스팅
```

- 이 코드에서 중요한 것은, sign.setText가 text의 값을 변경하지 않게 하는 것이다.
- std::forward를 보편 참조를 마지막으로 사용하는 지점에서만 적용한 것은 바로 그 때문이다.
- std::move에 대해서도 같은 논리가 적용된다(즉, std::move는 오른쪽 참조를 마지막으로 사용하는 지점에서만 적용해야 한다).


## 5. return문에서 std::move나 std::forward 사용

- 함수가 결과를 값으로 돌려준다면(return by value; 갑 반환 방식), 그리고 그것이 오른값 참조나 보편 참조에 묶인 객체라면,
해당 참조를 돌려주는 return문에서 std::move나 std::forward를 사용하는 것이 바람직하다.

```
Materix
operator+(Matrix&& lhs, const Matrix& rhs)	// 결과를 값으로 반환
{
   lhs += rhs;
   return std::move(lhs);		        // lhs를 반환값으로 이동한다.
}
```

- return 문에서 lsh를 오른값으로 캐스팅(std::move를 통해)한 덕분에, 컴파일러는 lhs를 함수의 반환값 장소로 이동한다.


- std::movve 호출이 없다면, lhs가 왼값이므로, 컴파일러는 그것을 반환값 정소로 복사해야 한다. 
- Matrix 형식이 복사 생성보다 효율적인 이동 생성을 지원한다고 할 때, return 문에서 std::move를 사용하면 좀 더 효율적인 코드가 만들어진다.

```
Materix
operator+(Matrix&& lhs, const Matrix& rhs)	// 결과를 값으로 반환
{
   lhs += rhs;
   return lhs;		// lhs를 반환값으로 복사한다.
}
```

- Matrix가 이동을 지원하지 않는다고 해도, 오른값으로의 캐스팅이 해가 되지는 않는다.
- 오른값이 그냥 Matrix의 복사 생성자에 의해 복사될 뿐이기 때문이다.(항목 23 참고)
- 결과를 값으로 돌려주는 함수의 반환값에 오른값 참조로의 std::move를 적용해서 잃을 것은 없으며, 오히려 얻을 것이 많을 수 있다.



## 6. 반환값 최적화(return value Optimization, RVO)

- 원래의 객체가 오른값이라면, 그 객체의 값을 반환값으로 이동하는 것이 바람직하다 (그러면 값비싼 복사 연산을 피할 수 있다)
- 그러나 원래의 객체가 왼값이라면 실제로 복사본을 생성해야 한다.
- std::forward 호출이 없다면 frac은 무조건 reduceAndCopy의 반환값으로 복사된다.

```
template<typename T>
Fraction reduceAndCopy(T&& frac)	// 값 전달 방식의 반환값 보편 참조 매개변수를 받는다.
{
  frac.reduce()
  return std::forward<T>(frac);		// 오른값은 반환값으로 이동하고, 왼값은 복사한다.
}
```


- '복사'를 이동으로 바꿈으로써 함수를 '최적화'할 수 있다고 생각한다.
- makeWidget의 '복사'버전에서, 만일 지역 변수 w를 함수의 반환값을 위해 마련한 메모리 안에 생성한다면 w의 복사를 피할 수 있다는 점은 이미 오래 전부터 알려져 있었다. 
- 이것이 소위 반환값 최적화(return value Optimization, RVO)이다.
- c++ 표준 위원회는 그 결성 초기부터 이러한 최적화를 명시적으로 승인했다.

```
// makeWidget의 '복사' 버전
Widget makeWidget()		
{
   Widget w;			// 지역 변수
   
   ...				// w를 설정한다.
   
   return w;			// w를 반환값에 '복사'한다.
}

// makeWidget의 '이동' 버전
Widget makeWidget()		
{
   Widget w;			
   
   ...					
   
   return std::move(w);		// w를 반환값에 '이동'한다. (이렇게 하면 안 됨)
}
```

- 컴파일러가 결과를 값 전달 방식으로 번환하는 함수의 어떤 지역 객체의 복사(또는 이동)를 제거할 수 있으려면
-- (1) 그 지역 객체의 형식이 함수의 반환 형식과 같아야 한다.
-- (2) 그 지역 객체가 바로 함수의 반환값이어야 한다.

- makeWidget의 '복사' 버전에서는 그 두 조건이 모두 만족되므로, 제대로 된 c++ 컴파일러라면 반드시 반환값 최적화를 적용해서 w의 복사를 피할 것이라고 가정해도 안전하다.
- 즉, makeWidget의 '복사'버전은 사실 아무것도 복사하지 않는다.

- makeWidget의 이동 버전은 말 그대로 이동을 수행한다(Widget이 이동 생성자를 제공한다고 할 때). 
- 그런데 이 경우에 컴파일러가 반환값 최적화를 적용하지 않는 이유는, 즉 함수의 반환값을 위해 마련한 메모리에서 w를 생성해서 이동 연산을 아예 제거하지 않는다.
- 앞의 조건 (2)에서 보듯이, 반환값 최적화는 함수가 반환하는 지역 객체에만 적용된다. 그런데 makeWidget의 이동 버전은 그 조건을 만족하지 않는다.
- makeWidget의 '이동' 버전이 돌려주는 것은 지역 객체 w가 아니라 std::move(w)의 결과, 즉 w에 대한 참조이다.
- 지역 객체에 대한 참조를 돌려주는 것은 반환값 최적화의 필수 조건을 만족하지 못한다. 
- 따라서 컴파일러는 반드시 w를 함수의 반환값 장소로 옮겨야 한다.



## 7. 반환값에서의 암묵적 std::move 적용

- 표준에 따르면 반환값 최적화가 허용되는 경우 복사 제거가 일어나거나, 아니면 반환되는 객체에 암묵적으로 std::move가 적용되어야 한다.

```
Widget makeWidget()
{
   Widget w;
   ...
   
   return w;
}

// 이 경우 컴파일러는 반드시 w의 복사 제거를 수행하거나, 아니면 함수를 애초에 다음과 같이 작성된 것처럼 취급해야 한다.
Widget makeWidget()
{
   Widget w;
   ...
   
   return std::move(w);		// 복사 제거를 수행하지 않을 때에는 w를 오른값으로 취급한다.
}
```

- 이는 값 전달 방식의 함수 매개변수의 경우와 비슷하다. 
- 그런 매개변수는 함수의 반환값 최적화를 위한 복사 제거의 대상이 아니지만, 함수가 그런 매개변수를 반환하는 경우 컴파일러는 그것을 반드시 오른값으로 취급해야 한다. 

```
Widget makeWidget(Widget w)		// 함수의 반환값과 형식이 같은, 값 전달 방식의 매개변수
{
   ...
   
   return w;
}

// 컴파일러는 이를 마치 다음과 같이 작성된 것처럼 취급해야 한다.
Widget makeWidget(Widget w)
{
   ...
   
   return std::move(w);		// w를 오른값으로 취급한다.
}
```


### 정리

- 함수가 지역 객체를 값으로 반환하는 경우, 그 지역 객체에 std::move를 적용한다고 해서 컴파일러에게 도움이 되지 않는다  
-- 복사 제거를 할 수 없는 상황이면 어차피 그 지역 객체를 오른값으로 취급하므로  
- 오히려 컴파일러를 방해할 수 있다(반환값 최적화를 무효화해서).
- 지역 객체에 std::move를 적용하는 것이 합당한 상황도 있지만 반환값 최적화가 적용될 수 있는 return 문이나 반환값 최적화의 대상이 아닌 값 전달 방식의 
매개변수를 돌려주는 return 문에서 std::move를 적용하는 것은 그런 상황에 해당하지 않는다.



# 기억해 둘 사항들

- 오른값 참조나 보편 참조가 마지막으로 쓰이는 지점에서, 오른값 참조에는 std::move를, 보편 참조에는 std::forward를 적용하라.
- 결과를 값 전달 방식으로 돌려주는 함수가 오른값 참조나 보편 참조를 돌려줄 때에도 각각 std::move나 std::forward를 적용하라.
- 반환값 최적화의 대상이 될 수 있는 지역 객체에는 절대로 std::move나 std::forward를 적용하지 말아야 한다.



# 추가 내용

[[C++] Return value optimization (RVO)](http://sweeper.egloos.com/1942099)  
[Copy Elision(복사 생략)](http://sweeper.egloos.com/3204454)  
[RVO V.S. std::move](https://www.ibm.com/developerworks/community/blogs/5894415f-be62-4bc0-81c5-3956e82276f3/entry/RVO_V_S_std_move?lang=en)  
[Copy elision - cppreference](https://en.cppreference.com/w/cpp/language/copy_elision)  
***
