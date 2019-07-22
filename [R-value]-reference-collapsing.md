# reference collapsing

## 질문
- 템플릿 인자 T의 타입추론에서 어떻게 타입 T로부터 넘어온 인자가 lvalue인지 rvalue인지 알 수 있을까?
- 레퍼런스에 대한 레퍼런스를 그냥 레퍼런스로 만들어주는 상황은 어떤 것들이 있을까?


***

- c++은 레퍼런스에 대한 레퍼런스를 허용하지 않는다.
- 컴파일러는 레퍼런스에 대한 레퍼런스가 발생했을 때 reference collapsing이라는 특정한 규칙에 의해 그냥 레퍼런스로 만들어버린다.

```
template<typename T>
void func(T&& param);

Widget Make();

Widget w;

func(w);        // T = Widget&
func(Make());   // T = Widget
```

```
void func(Widget& && param);
void func(Widget && param);
```


## 정리
- 둘 중 하나라도 lvalue reference 면 lvalue reference 이다.
- 그 외의 경우는 rvalue reference 이다.

```
T& & = T&
T& && = T&
T&& & = T&
T&& && = T&&
```