# 내용

## 1. const_iterator - c++98

- const_iterator는 const를 가리키는 포인터의 STL 버전이다.  
- const_iterator는 수정하면 안 되는 값들을 가리킨다.  
- 반복자가 가리키는 것을 수정할 필요가 없을 때에는 항상 const_iterator를 사용하는 것이 바람직하다.  
- const_iterator를 insert에 그대로 넘겨주면 컴파일이 되지 않는다.


```
void Test()
{
   typedef std::vector<int>::iterator IterT;
   typedef std::vector<int>::const_iterator ConstIterT;

   std::vector<int> values;

   ConstIterT ci = 
      std::find(static_cast<ConstITerT>(values.begin()),
                static_cast<ConstIterT>(values.end()),
	        1983);

   // c++17 컴파일 오류
   // error C2440: 'static_cast': 'ConstIterT'에서 'IterT'(으)로 변환할 수 없습니다.
   values.insert(static_cast<IterT>(ci), 1998);
}
```


## 2. const_iterator - c++11


- 컨테이너 멤버 함수 cbegin과 cend는 const_iterator를 돌려준다.
- 삽입/삭제 위치를 지정하는 목적으로 반복자를 사용하는 STL 멤버 함수들(이를테면 insert와 erase)은 실제로 const_iterator를 사용한다.

```
void Test()
{
   std::vector<int> values;
   
   // cbegin과 cend를 사용
   auto it = std::find(values.cbegin(), values.cend(), 1983);
   
   values.insert(it, 1998);
}
```


- 검색 및 삽입 코드를 findAndInsert라는 하나의 템플릿으로 일반화한 예
- 이 템플릿은 c++14에서는 잘 작동하지만, 안타깝게도 c++11에서는 그렇지 않다.  
- c++11 표준화 과정에서  비멤버 함수 begin과 end는 표준에 추가했지만, cbegin과 cend, rbegin, rend, crbegin, crend는 빼먹고 추가하지 않았기 때문이다.  


```
// container에서 targetVal의 첫 출현을 찾고, 그 위치에 insertVal을 삽입한다.
template<typename C, typename V>
void findAndInsert(C& container,
		      const V& targetVal,
		      const V& insertVal)
{
   using std::cbegin;
   using std::cend;
   
   auto it = std::find(cbegin(container),	// 비멤버 cbegin
		       cend(container), 	// 비멤버 cend
		       targetVal);
	
	container.insert(it, insertVal);
}
```


## 3. 비멤버 cbegin 구현

```
template <class C>
auto cbegin(const C& container) ->decltype(std::begin(container))
{
   return std::begin(container);
}
```

p.94  

- 비멤버 cbegin이 멤버 cbegin을 호출하지 않는다는 점에 놀란 독자도 있을 텐데, 사실 처음엔 나도 놀랐다.
이 cbegin 템플릿은 컨테이너 같은 자료구조를 대표하는 임의의 인수 형식 C를 받고, 해당 const 참조 매개변수
container를 통해서 그 자료구조에 접근한다. 만일 C가 통상적인 컨테이너형식(이를테면 std::vector<int>)이면
container는 그 컨테이너의 const 버전에 대한 참조(이를테면 const std::vector<int>&)가 된다.
그러한 const 컨테이너에 대해 비멤버 begin 함수(c++11이 제공하는)를 호출하면 const_iterator 형식의 반복자가 반환된다.
이 템플릿이 돌려주는 것이 바로 그 반복자이다. 이런 구현 방식의 장점은, begin 멤버 함수를 제공하지만
cbegin 멤버 함수는 제공하지 않는 컨테이너에 대해서도 작동한다는 것이다.
즉, begin만 직접적으로 제공하는 컨테이너에 대해서도 이 비멤버 cbegin을 사용할 수 있다.



## 4. 내장 배열 형식 일 때에도 작동한다.

- 그런 경우 container는 const 배열에 대한 참조가 된다.  
- c++11은 내장 배열에 특화된 버전의 비멤버 begin을 제공한다.  
- 그 버전은 주어진 배열의 첫 원소를 가리키는 포인터를 돌려준다.  
- const 배열의 원소들은 const이므로, const 배열에 대해 비멤버 begin이 돌려주는 포인터는 const를 가리키는 포인터이다.  
- const를 가리키는 포인터는 곧 배열의 const_iterator이다.  

# 기억해 둘 사항들

- iterator보다 const_iterator를 선호하라.
- 최대한 일반적인 코드에서는 begin, end, rbegin 등의 비멤버 버전들을 해당 멤버 함수들보다 선호하라.