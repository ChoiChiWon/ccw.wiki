
# 내용

## 1. 보편 참조 사용하지 않은 예제


```
std::multiset<std::string> names;	// 전역 자료구조

void logAndAdd(const std::string& name)
{
   auto now = std::chrono::system_click::now();	  // 현재의 시간을 얻는다.
   log(now, "logAndAdd");	                  // 로그를 기록한다.
   names.emplace(name);		                  // 이름을 전역 자료구조에 추가한다.
}


// 다음과 같이 호출 한다고 했을 때
std::string petName("Darla");

a. logAndAdd(petName);			  // 왼값 std::string을 넘겨줌
b. logAndAdd(std::String("Persephone"));  // 오른값 std::string을 넘겨줌
c. logAndAdd("Patty Dog");		  // 문자열 리터럴을 넘겨줌
```

### a. logAndAdd(petName);  
- logAndAdd의 매개변수 name은 변수 petName에 묶인다.
- logAndAdd 안에서 name은 names.emplace으로 전달된다.
- name이 왼값이므로 emplace는 그것을 names에 복사한다. 
- logAndAdd에 전달된 것이 왼값(petName)이므로, 이 복사를 피할 방법은 없다.
  

### b. logAndAdd(std::String("Persephone"));
- 매개변수 name이 오른값("Persephone"로부터 명시적으로 생성되는 임시 std::string 객체)에 묶인다.
- name 자체는 왼값이므로 names에 복사된다. 
- 그러나 원칙적으로, name의 값을 names로 이동하는 것이 가능하다.
- 이 호출에서는 복사 1회의 비용이 발생하나, 그 복사를 피하고 대신 한 번이 이동으로 작업을 완수할 여지가 있다.
  

### c. logAndAdd("Patty Dog");
- 매개변수 name은 오른값에 묶이지만, 이번에는 "Patty Dog"로부터 암묵적으로 생성된 임시 std::string 객체에 묶인다는 점이 다르다.
- 둘째 호출에서처럼 name은 names에 복사되나, 이번에는 애초에 logAndAdd에 전달된 인수가 문자열 리터럴이다.
- 그 문자열 리터럴을 emplace에 직접 전달했다면 emplace는 그것을 이용해서 std::multiset 안에서 직접 std::string 객체를 생성 했을 것이다.
- std::string 복사 1회의 비용을 치르지만, 원칙적으로 복사는커녕 이동 비용을 치를 필요도 없다.



## 2. logAndAdd 함수의 중복적재

- logAndAdd가 요구하는 문자열 형태의 이름을 직접 얻지 못하는 클라이언트가 있을 경우
- 원하는 이름을 가리키는 색인만 알고 있으며, logAndAdd는 그 색인을 이용해서 이름 테이블에 이름을 조회할 경우


```
// 중복적재
std::string nameFromIdx(int idx);	// idx에 해당하는 이름을 돌려준다.

void logAndAdd(int idx)
{
   auto now = std::chrono::system_clock::now();
   log(now, "logAndAdd");
   names.emplace(nameFromIdx(idx));
}

std::string petName("Darla");		// 이전과 동일

logAndAdd(petName);			// 이전과 동일,
logAndAdd(std::String("Persephone"));	// 이들은 모두 T&&를 받는 중복적재를 호출한다.
logAndAdd("Patty Dog");				

logAndAdd(22);				// int 버전을 호출한다.


// short를 logAndAdd에 넘겨주는 중복적재 호출
short nameIdx;
...				// nameIdx에 값을 배정
logAndAdd(nameIdx);		// 오류!
```


- logAndAdd의 중복적재는 두 가지이다. 
- 보편 참조를 받는 버전은 T를 short&로 연역할 수 있으며, 그러면 주어진 인수와 정확히 부합하는 형태가 된다.
- int를 받는 버전은 short 인수를 int로 승격(promotion)해야 호출과 부합한다.
- 보통의 중복적재 해소 규칙에 따라, 정확한 부합이 승격을 통한 부합보다 우선시된다.
- 따라서 보편 참조 중복적재가 호출된다.

- 보편 참조를 받는 중복적재에서 매개변수 name은 주어진 short에 묶인다. 
- 그런 다음 name이 std::forward를 통해서 names(std::multiset<std::String> 객체)의 멤버 함수 emplace에 전달된다. 
- emplace는 그것을 충실하게 std::string 생성자에 전달한다.
- 그런데 std::string의 생성자 중에 short를 받는 버전은 없으므로, logAndAdd 호출 안의 multiset::emplace 호출 안의 std::string 생성자 호출이 실패한다. 
- 이 모든 것은 short 인수에 대해 보편 참조 중복적재가 int 중복적재보다 더 나은 부합이라서 생긴 일이다.


## 3. 보편 참조 중복적재 템플릿 사용 예

- 보편 참조 중복적재는 중복적재를 시도한 개발자가 일반적으로 예상한 것보다 휠씬 많은 인수 형식들을 빨아들인다는 점에서, 보편 참조와 중복적재를 결합하는 것은 거의 항상 나쁜 선택이다.

```
// std::string 또는 색인(std::string 조회에 사용할)을 받는 자유 함수 대신 템플릿 적용
class Person
{
public:
   template<typename T>
   explicit Person(T&& n)		// 완벽 전달 생성자
     : name(std::forward<T>(n)) {}	// 자료 멤버를 초기화한다.
	 
   explicit Person(int idx)		// int를 받는 생성자
     : name(nameFromIdx(idx)) {}
   
   ...

private:
   std::string name;
};   
```

- logAndAdd의 경우와 마찬가지로, int 이외의 정수 형식(이를테면 std::size_t, short, long 등)을 넘겨주면 int를 받는 생성자 대신 보편 참조를 받는 생성자가 호출된다.
- 특정 조건에서 c++은 복사 생성자와 이동 생성자를 자동으로 작성한다.
- 심지어 템플릿화된 생성자가 복사 생성자나 이동 생성자에 해당하는 서명으로 인스턴스화되는 경우에도 그러한 자동 작성이 일어난다.


### 컴파일러가 자동 작성한 경우

```
// 컴파일러가 복사/이동 생성 자동 작성
class Person
{
public:
   template<typename T>
   explicit Person(T&& n)		// 완벽 전달 생성자
     : name(std::forward<T>(n)) {}
	 
   explicit Person(int idx);		// int를 받는 생성자
   
   Person(const Person& rhs);		// 복사 생성자 (컴파일러가 작성함)
   Person(Person&& rhs);		// 이동 생성자 (컴파일러가 작성함)
   
   ...
};   


// 컴파일 오류 발생
Person p("Nancy");

auto cloneOfP(p);	// p로부터 새 Person 생성
			// 컴파일에 실패한다.
```

- 이 코드가 실제로 호출하는 것은 복사 생성자가 아니라 완벽 전달 생성자를 호출한다.
- Person의 std::string 자료 멤버를 Person 객체(p)로 생성하려 하는데, std::string에는 Person을 받는 생성자가 없다.
- cloneOfP는 const가 아닌 왼값(p)으로 초기화되며, 따라서 템플릿화된 생성자를 Person 형식의 비const 왼값을 받는 형태로 인스턴스화할 수 있다.


```
// 컴파일러가 복사 생성자 자동 생성
class Person
{
public:
   explicit Person(Person& n)			// 완벽 전달 템플릿에서 인스턴스화됨
      : name(std::forward<Person&>(n)) {}
	  
	explicit Person(int idx);		// 이전과 동일
	Person(const Person& rhs);		// 복사 생성자 (컴파일러가 작성함)
   ...
};   


// 다음과 같이 호출 했을 때
auto cloneOfP(p);
```


- p는 복사 생성자에 전달될 수도 있고 인스턴스화된 템플릿에 전달될 수도 있다.
- 복사 생성자를 호출하려면 p에 const를 추가해서 인수를 복사 생성자의 매개변수 형식과 부합시켜야 한다.
- 인스턴스화된 템플릿은 아무것도 추가하지 않아도 이미 정확히 부합한다.
- 템플릿에서 인스턴스화된 중복적재가 더 나은 부합이다. 
- 그래서 컴파일러는 중복적재 해소의 규칙에 따라, 더 잘 부합하는 버전을 호출하는 코드를 산출한다.



### 복사할 객체를 const로 변경했을 경우


```
const Person cp("Nancy");	// 객체가 이제는 const
auto cloneOfP(cp);		// 복사 생성자를 호출한다.


// 컴파일러 자동 생성
class Person 
{
public:
   explicit Person(const Person& n);	// 템플릿에서 인스턴스화됨
   Person(const Person& rhs);		// 복사 생성자 (컴파일러가 생성함)
   ...
};
```

- 템플릿화된 생성자 역시 복사 생성자의 동일한 서명으로 인스턴스화될 수 있다.
- 그러나 이 때문에 중복적재 해소 결과가 달라지지는 않는다. 
- c++의 중복적재 해소 규칙 중에는 어떤 함수 호출이 템플릿 인스턴스와 비템플릿 함수(즉 '보통' 함수)에 똑같이 부합한다면 보통 함수를 우선시한다는 규칙이 있기 때문이다.
- 그래서 복사 생성자(보통 함수)가 자신과 같은 서명을 가진 템플릿 인스턴스를 물리치고 호출 대상으로 선택된다.


## 4. 상속이 관여하는 클래스에서의 완벽 전달 


```
class SpecialPerson : public Person
{
public:
   SpecialPerson(const SpecialPerson& rhs)	// 복사 생성자
     : Person(rhs)				// 기반 클래스의 완벽 전달 생성자를 호출
   { }
	 
   SpecialPerson(SpecialPerson&& rhs)	        // 이동 생성자
     : Person(std::move(rhs))			// 기반 클래스의 완벽 전달 생성자를 호출
   { }
};
```

- 파생 클래스의 복사, 이동 생성자들은 해당 기반 클래스의 복사, 이동 생성자들을 호출하는 것이 아니라 기반 클래스의 완벽 전달 생성자를 호출한다.
- 왜 그런지는 파생 클래스 함수들이 SpecialPerson 형식의 인수를 기반 클래스에 넘겨준다는 점에 주목해서 Person 클래스 안에서의 템플릿 인스턴스화와 중복적재 해소 과정을 짚어 보면 이해할 수 있다. 
- 결과적으로, SpecialPerson을 받는 std::string 생성자가 없어서 코드가 컴파일되지 않는다.



# 기억해 둘 사항들

- 보편 참조에 대한 중복적재는 거의 항상 보편 참조 중복적재 버전이 예상보다 자주 호출되는 상황으로 이어진다.
- 완벽 전달 생성자들은 특히나 문제가 많다. 그런 생성자는 대체로 비const 왼값에 대한 복사 생성자보다 더 나은 부합이며,
기반 클래스 복사 및 이동 생성자들에 대한 파생 클래스의 호출들을 가로챌 수 있기 때문이다.



# 추가 내용

[Perfect forwarding and universal references in C++](https://eli.thegreenplace.net/2014/perfect-forwarding-and-universal-references-in-c)  
[Perfect Forwarding - moderncpp](https://www.modernescpp.com/index.php/perfect-forwarding)
***
