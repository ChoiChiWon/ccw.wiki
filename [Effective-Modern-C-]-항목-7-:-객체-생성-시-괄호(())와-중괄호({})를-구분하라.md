# 내용

## 1. 중괄호 초기화(braced initialization : {})는 암묵적 좁히기 변환(narrowing conversion)을 방지한다.

-. 중괄호 사용시 축소변환(narrowing conversion)이 발생할 경우 컴파일 에러 발생

```
void Test()
{
   double x, y, z;
	
   // 컴파일 오류
   // error C2397: 'double'에서 'int'(으)로의 변환에는 축소 변환이 필요합니다.
   int sum { x + y + z };
}
```

## 2. 중괄호 초기화는 구문 해석(most vexing parse)에 자유롭다

-. 인수 없이 Widget의 생성자를 호출하려 하면, 사실은 객체가 아니라 함수를 선언하게 된다.  
-. 그러나 매개 변수 목록을 중괄호로 감싸서 함수를 선언할 수는 없으므로, 중괄호를 이용해서 객체를 기본 생성할 때에는
이런 문제를 겪지 않는다.

```
void Test()
{
   Widget w1(10);	// 인수 10으로 Widget의 생성자를 호출

   Widget w2();	// 기본 생성자 호출이 아닌 Widget를 돌려주는 w2라는 이름의 함수를 선언

   Widget w3{};	// 인수 없이 Widget의 생성자를 호출
}
```

## 3. 중괄호 초기화와 std::initializer_list, 생성자 중복적재 해소 사이의 관계


-. 중괄호 초기화시 std::initializer_list 생성자 호출로 해석될 여지가 조금이라도 있다면 컴파일러는 반드시 그 해석을 선택한다.  
-. auto로 선언된 변수에 대해서는 std::initializer_list 형식으로 연역되는 경우가 많다.  
-. 복사 생성이나 이동 생성이 일어났을 상황에서도 std::initializer_list 생성자가 끼어들어서 기회를 가로챈다.  
-. std::initializer_list 생성자가 가능한 최선의 부합인 경우에도 그 생성자를 호출할 수 없는 상황이 발생하기도 한다.  

```
# 예 1 : std::initializer_list 생성사 사용시
class Widget
{
public:
   Widget(int, bool);	// a
   Widget(int, double);	// b
   Widget(std::initializer_list<long double>);		// c
}

void Test()
{
   // a 호출
   Widget w1(10, true);
	
   // c 호출
   // std::inializer_list 생성자 호출
   // 10과 true가 long double로 변환
   Widget w2{10, true};
	
   // b 호출
   Widget w3(10, 5.0);
	
   // c 호출
   // std::inializer_list 생성자 호출
   // 10과 5.0이 long double로 변환
   Widget w4{10, 5.0};
}
```

```
# 예 2 : 부합하는 생성자가 있더라도 std::initializer_list 생성자 선택
class Widget
{
public:
   Widget(int i, bool b);
   Widget(int i, double d);
   Widget(std::initializer_list<bool> il);
}

void Test()
{
   // 컴파일 오류
   // std::initializer_list<bool> 생성자 호출
   // 5.0을 축소 변환(narrowing conversion)으로 인식
   Widget w{10, 5.0};
}
```

## 4. std::initializer_list 빈 생성자 호출

-. 빈 std::initializer_list로 std::initializer_list 생성자를 호출하고 싶다면
다음처럼 빈 중골호 쌍을 괄호로 감싸거나 빈 중괄호 쌍을 또 다른 중괄호 쌍으로 감싸면 된다.

Widget w4({});	// std::initializer_list 생성자를 빈 초기치 목록으로 호출  
Widget w5{{}};	// 마찬가지


## 5. stl 에서의 std::initializer_list

-. std::vector에는 컨테이너의 초기 크기와 컨테이너의 모든 초기 요소의 값을 지정할 수 있는 
   비 std::initializer_list 생성자가 있다.  
-. 수치 형식의 값들을 담는 std::vector(이를테면 std::vector<int>)를 생성할 때 생성자에 인수 두 개를 
   지정한다면, 그 인수들을 괄호로 감싸느냐 중괄호로 감싸느냐에 따라 아주 다른 결과가 나온다.

```
void Test()
{
   // 비 std::initializer_list 생성자를 사용
   // 모든 요소의 값이 20인, 요소 10개짜리 std::vector가 생성됨
   std::vector<int> v1(10,20);

   // std::initializer_list 생성자를 사용
   // 값이 각각 10과 20인 두 요소를 담은 std::vector가 생성됨
   std::vector<int> v1{10,20};
}
```

# 기억해둘 사항들

1. 중괄호 초기화는 가장 광범위하게 적용할 수 있는 초기화 구문이며, 좁히기 변환을 방지하며, c++의 가장
   성가신 구문 해석에서 자유롭다.
   
2. 생성자 중복적재 해소 과정에서 중괄호 초기화는 가능한 한 std::initializer_list 매개변수가 있는
   생성자와 부합한다. (심지어 겉으로 보기에 그보다 인수들에 더 잘 부합하는 생성자들이 있어도)
   
3. 괄호와 중괄호의 선택이 의미 있는 차이를 만드는 예는 인수 두 개로 std::vector<수치형식>을 생성하는 것이다.

4. 템플릿 안에서 객체를 생성할 때 괄호를 사용할 것인지 중괄호를 사용할 것인지 선택하기 어려울 수도 있다.


# 추가 내용
