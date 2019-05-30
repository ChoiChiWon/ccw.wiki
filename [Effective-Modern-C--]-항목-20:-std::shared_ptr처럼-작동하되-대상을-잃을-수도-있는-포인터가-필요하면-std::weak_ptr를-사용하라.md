# 내용

## 1. std::weak_ptr

- std::shared_ptr와 비슷하되 객체의 참조 횟수에는 영향을 미지지 않는 포인터가 바람직한 경우도 있다.
- 그런 종류의 똑똑한 포인터는 std::shared_ptr에서는 볼 수 없는 문제점, 즉 자신이 가리키는 대상이 이미 파괴되었을 수도 있다는 문제를 극복할 수 있어야 한다.
- 진정으로 똑똑한 포인터는 피지칭 대상을 잃은 상황, 즉 자신이 가리키게 되어 있는 객체가 사실은 더 이상 존재하지 않는 상황을 검출할 수 있어야 한다.
- 표준 라이브러리가 제공하는 똑똑한 포인터의 하나인 std::weak_ptr가 바로 그런 포인터이다.
- std::weak_ptr는 역참조할 수 없으며, 널인지 판정할 수도 있다.
- 대체로 std::weak_ptr는 std::shared_ptr를 이용해서 생성한다.
- std::weak_ptr는 자신을 생성하는 데 쓰인 std::shared_ptr가 가리키는 것과 동일한 객체를 가리키나, 그 객체의 참조 횟수에는 영향을 주지 않는다.

```
// spw가 생성된 후 피지칭 Widget의 참조 횟수는 1이다.
auto spw = std::make_shared<Widget>();

...

std::weak_ptr<Widget> wpw(spw);	  // wpw는 spw와 같은 Widget을 가리킨다.
				  // 횟수는 여전히 1이다.

spw = nullptr;	  // 횟수가 0이 되고 Widget이 파괴된다.
		  // 이제 wpw는 대상을 잃은 상태이다.
					
// 대상을 잃은 std::weak_ptr를 가리켜 만료되었다(expired)라고 말한다. 
// 만료 여부를 다음과 같이 직접 판정할 수 있다.
if ( wpw.expired())	// wpw가 객체를 가리키지 않으면...
```

- expired 호출과 역 참조 사이에서 다른 어떤 스레드가 해당 객체를 가리키는 마지막 std::shared_ptr를 재배정 또는 파괴할 수도 있다.
- 그러면 해당 객체가 파괴되며, 포인터를 역참조하면 미정의 행동이 나온다.


### std::weak_ptr::lock 

- 이 멤버 함수는 std::shared_ptr 객체를 돌려준다. 
- 만일 std::weak_ptr가 만료되어 있었다면, 그 std::shared_ptr는 널이다.


```
std::shared_ptr<Widget> spw1 = wpw.lock();	// wpw가 만료이면 spw1은 nullptr
auto spw2 = wpw.lock();		                // 위와 동일하나 auto를 사용했음
```

- 또 다른 방법은 std::weak_ptr를 인수로 받는 std::shared_ptr 생성자를 사용하는 것이다. 
- 이 경우, 만일 std::weak_ptr가 만료되었다면 예외가 발생한다.

```
std::shared_ptr<Widget> spw3(wpw);	// wpw가 만료되면 std::bad_weak_ptr가 발생
```


## 2. 사용 예

- std::weak_ptr는 객체의 수명을 std::shared_ptr로 관리하는 경우에만 자신이 대상을 잃었음을 감지할 수 있다.

### 팩토리 함수

- 캐시에 있는 포인터들은 자신이 대상을 잃었음을 검출할 수 있어야 한다. 
- 팩토리 함수가 돌려준 객체를 클라이언트가 다 사용하고 나면 그 객체는 파괴되며, 그러면 해당 캐시 항목은 대상을 잃게 될 것이기 때문이다. 
- 따라서 캐시에 저장할 포인터는 자신이 대상을 잃었음을 감지할 수 있는 포인터, 즉 std::weak_ptr이어야 한다. 
- 이는 팩토리 함수의 반환 형식이 반드시 std::shared_ptr이어야 함을 뜻한다.
- std::weak_ptr는 객체의 수명을 std::shared_ptr로 관리하는 경우에만 자신이 대상을 잃었음을 감지할 수 있기 때문이다.

```
std::shared_ptr<const Widget> fastLoadWidget(WidgetID id)
{
   static std::unoredered_map<WidgetId,
		  	     std::weak_ptr<const Widget>> cache;l

   auto objPtr = cache[id].lock();	// objPtr는 캐시에 있는 객체를 가리키는 std::shared_ptr
					// 단 객체가 캐시에 없으면 널

   if (!objPtr)				// 캐시에 없으면 적재하고 캐시에 저장
   {
      objPtr = loadWidget(id);
	  cache[id] = objPtr;
   }
   
   return objPtr;
}
```


### 관찰자(Observer) 설계 패턴

- 이 패턴의 주된 구성 요소는 관찰 대상(subject: 상태가 변할 수 있는 객체)과 관찰자(observer: 상태 변화를 통지받는 객체)이다.
- 대부분의 관찰자 패턴 구현에서, 각 관찰 대상 객체에는 자신의 관찰자들을 가리키는 포인터들을 담은 자료 멤버가 있다.
- 이런 자료 멤버가 있으면 상태 변화를 관찰자들에게 손쉽게 통지할 수 있다. 
- 관찰 대상은 관찰자들의 수명을 제어하는 데에는(즉, 관찰자들의 파괴 시점에는) 관심이 없지만, 자신이 파괴된 관찰자에 접근하는 일이 없도록 보장하는 데에는 관심이 아주 많다. 
- 그러한 관찰 대상에 합당한 설계 하나는, 관찰자들을 가리키는 std::weak_ptr들의 컨테이너를 자료 멤버로 두는 것이다.
- 그러면 먼저 만료 여부(대상을 잃었는지의 여부)를 보고 관찰자가 유효한지 점검한 후에 관찰자에 접근할 수 있다.


### 순환 고리 문제

- 객체 A, B, C로 이루어진 자료구조에서 A와 C가 B의 소유권을 공유하는, 그래서 B를 가리키는 std::shared_ptr를 가지고 있는 상황 인데 B에서 다시 A를 가리키는 포인터가 필요하게 되었을 때

- 생 포인터  
-- 이 접근 방식에서는 만일 C가 여전히 B를 가리키고 있는 상황에서 A가 파괴되면, B가 가진 포인터(A를 가리키는)는 대상을 잃게 되나, B는 그 사실을 알지 못한다.  
-- 따라서 B가 대상을 잃은 포인터를 의도치 않게 역참조해서 미정의 행동이 발생할 수 있다.  

- std::shared_ptr  
-- 이 설계에서 A와 B는 서로를 가리키는 std::shared_ptr들을 가진다. 
-- 그러면 std::shared_ptr들의 순환 고리(cycle: A가 B를 가리키고 B가 A를 가리키는)가 생기며, 결과적으로 A와 B 둘 다 파괴되지 못한다.  
-- 프로그램의 다른 자료구조에서 A와 B에 접근할 수 없게 된다고 해도(이를테면 C가 더 이상 B를 가리키지 않게 되어서), 둘의 참조 횟수는 여전히 1이다.  
-- 그런 일이 생기면, A와 B는 사실상 누수가 일어난 것이라 할 수 있다.  

- std::weak_ptr  
-- 이 경우에는 앞의 두 문제 모두 해결된다.  
-- A가 파괴되면 A를 가리키는 B의 포인터가 대상을 잃지만, B는 그 사실을 알 수 있다.  
-- 더 나아가서, 비록 A와 B가 서로를 가리키지만, B의 포인터는 A의 참조 횟수에 영향을 미치지 않으며, 따라서 std::shared_ptr들이 더 이상 A를 가리키지 않게 되면 A가 정상적으로 파괴된다.




# 기억해 둘 사항들

- std::shared_ptr처럼 작동하되 대상을 잃을 수도 있는 포인터가 필요하면 std::weak_ptr를 사용하라.
- std::weak_ptr의 잠재적인 용도로는 캐싱, 관찰자 목록, 그리고 std::shared_ptr 순환 고리 방지가 있다.


# 추가 내용

[std::weak_ptr - cppreference](https://en.cppreference.com/w/cpp/memory/weak_ptr)  
[std::weak_ptr - modernescpp](https://www.modernescpp.com/index.php/std-weak-ptr)  
[std::weak_ptr::lock - cppreference](https://en.cppreference.com/w/cpp/memory/weak_ptr/lock)  
[weak_ptr 클래스 - docs.microsoft](https://docs.microsoft.com/ko-kr/cpp/standard-library/weak-ptr-class?view=vs-2019)  
***
