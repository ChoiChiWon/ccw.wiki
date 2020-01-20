# 내용

## 1. 중복적재 / 보편참조 / 값 전달을 이용한 구현 예


```
// 접근방식 1: 왼값과 오른값에 대한 중복적재 버전들을 둔다.
class Widget {
public:
	void addName(const std::string& newName)
	{ names.push_back(newName); }
	
	void addName(std::string&& newName)
	{ names.push_back(std::move(newName)); }
	
	...
	
private:
	std::vector<std::string> names;
};


// 접근방식 2: 보편 참조를 사용한다.
class Widget {
public:
	template<typename T>
	void addName(T&& newName)
	{ names.push_back(std::forward<T>(newName)); }
	
	... 
};


// 접근방식 3: 값으로 전달한다.
class Widget {
public:
	void addName(std::string newName)
	{ names.push_back(std::move(newName)); }

	...
};
```

### 중복적재 구현의 경우

- 호출자가 넘겨준 인수가 왼값이든 오른값이든, 그 인수는 newName이라는 참조에 묶인다.  
- 복사, 이동 연산을 기준으로 한 비용은 없다.
- 함수 본문에서는, 왼값 중복적재에서는 newName이 Widget::names로 복사되고 오른값 중복적재에서는 이동된다.  
- 비용 정리: 왼값의 경우 복사 1회, 오른값의 경우 이동 1회  


### 보편 참조를 이용한 구현의 경우

- 중복적재 구현에서처럼 호출자의 인수는 참조 newName에 묶인다. 이는 비용이 없는 연산이다.  
- 함수 본문에서는, std::forward 때문에 왼값 std::string 인수는 Widget::names에 복사되고 오른값 std::string 인수는 이동된다.  
- std::string 인수에 대한 총비용은 중복적재에서처럼 왼값의 경우 복사 1회, 오른값의 경우 이동 1회이다.  


### 값 전달을 이용한 구현의 경우

- 호출자가 넘겨준 인수가 왼값이든 오른값이든 매개변수 newName이 반드시 생성된다.  
- 인수가 왼값이면 비용은 복사 생성 1회이고 오른값이면 이동 생성 1회이다.  
- 함수 본문에서는, 어떤 경우이든 newName이 항상 Widget::names로 이동된다.  
- 따라서 총비용은 왼값의 경우 복사 1회 더하기 이동 1회이고 오른값의 경우 이동 2회이다.  
-  참조 전달 접근식들에 비해 왼값과 오른값 모두 이동이 하나 더 많다.



## 2. 잘림 문제(slicing problem)


- 참조 전달과는 달리 값 전달에서는 잘림 문제(slicing problem)가 발생할 여지가 있다  
- 함수가 기반 클래스 형식이나 그로부터 파생된 임의의 형식의 매개변수를 받는 경우에는 그 매개변수를 값 전달 방식으로 선언하지 않는 것이 좋다.  
- 만일 그런 매개변수를 값 전달로 선언하면, 파생 형식의 객체가 전달 되었을 때 그 객체의 파생 클래스 부분이 "잘려 나가기(slice off)" 때문이다.  


```
class Widget { ... };		//  기반 클래스

class SpecialWidget : public Widget { .... };		// 파생 클래스

void processWidget(Widget w);		// Widget과 그로부터 파생된 임의의 형식을 받는 함수
					// 잘림 문제가 있다.
									
...

SpecialWidget sw;

...

processWidget(sw);	// processWidget은 이를 SpecialWidget이 아니라 Widget으로 인식한다.
```




## 3. 정리

- 매개변수가 배정을 통해서 복사될 때에는 값 전달 방식의 비용 분석이 복잡해진다.  
- 대체로 가장 실용적인 접근방식은 무죄추정 방침("유죄가 확정될 때까지는 무죄")을 적용하는 것이다.  
- 즉, 필요한 매개변수 형식에 대해 값 전달 방식이 충분히 효율적인 코드를 산출한다는 점이 확실하지 않다면 그냥 중복적재나 보편 참조를 사용하면 된다.  
- "저렴한 이동 1회의 비용만 치르면 된다"는 이유로 값 전달을 사용하는 함수들이 꼬리를 물고 호출되면, 전체적인 호출 연쇄의 비용은 허용할 수 없는 수준으로 높아질 수 있다.  
- 그러나 참조 전달 매개변수를 사용하는 함수들의 호출 연쇄에서는 추가부담이 그런 식으로 누적되지 않는다.  
- c++11에서 달라진 것은 왼값 인수와 오른값 인수가 구분된다는 점이다.  
- 복사 가능 형식의 오른값에 대한 이동 의미론의 장점을 취하도록 함수를 구현하려면 중복적재나 보편 참조를 사용해야 하는데, 둘 다 단점이 있다.  
- 이동이 저렴하고 항상 복사되는 복사 가능한, 그리고 잘림 문제가 발생할 여지가 없는 매개변수의 경우에는 값 전달 접근방식이 참조 전달 접근방식들만큼이나 효율적이면서도 그 접근방식들의 단점이 없는 대안이 된다.




# 기억해 둘 사항들

- 이동이 저렴하고 항상 복사되는 복사 가능 매개변수에 대해서는 값 전달이 참조 전달만큼이나 효율적이고, 구현하기가 더 쉽고, 산출되는 목적 코드의 크기도 더 작다.
- 왼값 인수의 경우 값 전달(즉, 복사 생성) 다음의 이동 배정은 참조 전달 다음의 복사 배정보다 훨씬 비쌀 가능성이 있다.
- 값 전달에서는 잘림 문제가 발생할 수 있으므로, 일반적으로 기반 클래스 매개변수 형식에 대해서는 값 전달이 적합하지 않다.



# 추가 내용

*** 
[What is object slicing? - stackoverflow](https://stackoverflow.com/questions/274626/what-is-object-slicing)  
[Object slicing - wikipedia](https://en.wikipedia.org/wiki/Object_slicing)  
[Object Slicing in C++](https://www.geeksforgeeks.org/object-slicing-in-c/)  
[Object slicing](https://blog.seulgi.kim/2015/02/c-object-slicing.html)  
[Understanding Object Slicing in C++](https://opensourceforu.com/2016/03/understanding-object-slicing-in-c/)  
***
