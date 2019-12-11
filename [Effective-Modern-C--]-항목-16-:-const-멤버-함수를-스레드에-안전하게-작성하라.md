
# 내용

## 1. thread에서 const 멤버 함수

```
class Polyomial
{
public:
   using RootsType = std::vector<double>;
   
   RootsType roots() const
   {
      // 캐시가 유효하지 않으면
      if (!rootsAreValid)
	  {
	     // 근들을 계산해서 rootVals에 저장해 둔다.
		 ...
		 
		 rootsAreValid = true;
	  }
	  
	  return rootVals;
   }
   
private:
   mutable bool rootsAreValed { false };
   mutable RootsType rootVals {};
};

// 스레드 1
auto rootsOfp = p.roots();

// 스레드 2
auto valsGivingZero = p.roots();
```

- roots는 const 멤버 함수이다.  
- 여러 스레드가 동기화 없이 읽기 연산을 수행하는 것은 안전한 일이지만 지금의 예에서는 안전하지 않다.  
- roots 안에서 두 스레드 중 하나나 둘 다가 자료 멤버 rootsAreValid와 rootVals를 수중하려 들 수 있다.  
- 이 클라이언트 코드는 서로 다른 스레드들이 같은 메모리를 동기화 없이 읽고 쓰려 할 수 있으며, 그러한 상황은 자료 경쟁(data race)의 정의와 일치한다.  
- 근본적인 문제는, roots가 const로 선언되어 있지만 스레드에 안전하지는 않다는 점이다.  


## 2. std::atomic

```
class Point
{
public:
   double distanceFromOrigin() const noexcept
   {
      ++callCount;
	  
	  return std::hypot(x, y);
   }

private:
   mutable std::atomic<unsigned> callCount {0};
   double x, y;
};
```

- std::mutex처럼 std::atomic도 복사와 이동이 불가능하다.  
- Point에 이 callCount를 도입하면 Point 역시 복사와 이동이 불가능해진다.  
- std::atomic 변수에 대한 연산들이 뮤텍스를 획득하고 해제하는 것보다 비용이 싸다는 점에 현혹되어서 std::atomic을 남용하기 쉬우니 조심하기 바란다.  
- 예를 들어 계산 비용이 큰 int 값을 캐시에 저장하는 클래스라면 뮤텍스 대신 한쌍의 std::atomic 변수들을 사용해볼 만하다.  



## 3. 둘 이상의 변수나 메모리 장소를 하나의 단위(unit)로서 조작해야 할 때에는 뮤텍스를 꺼내는 것이 바람직하다.


```
class Widget
{
public:
   int magicValue() const
   {
      if (cacheValid)
	     return cachedValue;
	  else
	  {
	     auto val1 = expesiveComputation1();
		 auto val2 = expesiveComputation2();
		 cachedValue = val1 + val2;
		 cacheValid = true;
		 return cachedValue;
		 
	  }
   }
   
private:
   mutable std::atomic<bool> cacheValid {false};
   mutable std::atomic<int> cachedValue;
};
```

- 한 스레드가 Widget::magicValue를 호출한다.  
- cacheValid가 false라고 관측하고 비용이 큰 두 계산을 수행한 후 둘의 합을 cacheValue에 배정한다.  
- 그 시점에서 둘째 스레드가 Widget::magicValue를 호출하하는데, 역시 cacheValid가 false라고 관측해서 첫 스레드가 방금 마친 것과 동일한 비싼 계산들을 수행한다.  
- 동기화가 필요한 변수 하나 또는 메모리 장소 하나에 대해서는 std::atomic을 사용하는 것이 적합하지만, 둘 이상의 변수나 메모리 장소를 하나의 단위(unit)로서 조작해야 할 때에는 뮤텍스를 꺼내는 것이 바람직하다.  


## 4. Widget::magicValue를 뮤텍스로 보호한 예제

```
class Widget
{
public:
   int magicValue() const
   {
      // m을 잠근다.
      std::lock_guard<std::mutex> guard(m);
	  
      if (cacheValid)
	     return cachedValue;
	  else
	  {
	     auto val1 = expesiveComputation1();
		 auto val2 = expesiveComputation2();
		 cachedValue = val1 + val2;
		 cacheValid = true;
		 return cachedValue;
		 
	  }
   }       // m을 푼다.
   
private:
   mutable std::mutex m;
   mutable std::atomic<bool> cacheValid {false};
   mutable std::atomic<int> cachedValue;
};
```

- const 멤버 함수가 언제라도 동시적 실행 상황에 처할 것이라고 가정하는 것이 안전하며, 따라서, const 멤버 함수는 항상 스레드에 안전하게 만드는 것이 바람직하다.




# 기억해 둘 사항들

- 동시적 문맥에 쓰이지 않을 것이 확실한 경우가 아니라면, const 멤버 함수는 스레드에 안전하게 작성하라.
- std::atomic 변수는 뮤텍스에 비해 성능상의 이점이 있지만, 하나의 변수 또는 메모리 장소를 다둘 때에만 적합하다.
