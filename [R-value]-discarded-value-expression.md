# discarded-value expression

[Object Oriented Programming With C++](https://books.google.co.kr/books?id=OIWYDwAAQBAJ&pg=PA31&lpg=PA31&dq=discarded-value+expression&source=bl&ots=H_q4IrD1Jt&sig=ACfU3U0vm0pk3sHqcLrOEUXIvMe3akt7oQ&hl=ko&sa=X&ved=2ahUKEwiW55WA37bjAhVE7mEKHb0lD5EQ6AEwB3oECAkQAQ#v=onepage&q=discarded-value%20expression&f=false)  


## void
- Any expression may be converted to an expression of type void;
- this is called a discarded-value expression;
- this may be usefuil to signal explicitly that the value of an expression is not of interest and the the expression is to be evaluated for its side e ects only


```
static_cast<void>(std::printf("Hello, %s!\n", name));   // discard return value
```


# prvalue에서의 temporay object

- prvalue는 지속적이지 않다.
- 이는 prvalue의 expression이 의미하는 object가 특정한 스토리지(레지스터, 메모리?)를 점유하지 않는다는 것이다.
- 만약 메모리에 할당될 필요가 있으면 prvalue는 temporary object를 생성한다.
- 생성된 temporary object는 레퍼런스 변수에 할당되지 않으면 expresison이 끝나고 소멸한다.


# incomplete type

- prvalue는 구체화 될 때 temporary object를 생성한다.
- 그렇기 때문에 컴파일 타임에 expression의 타입을 정확히 알아야 한다.
- 따라서 잔방 선언만 되어 있는 incomplete type인 prvalue는 있을 수 없다.
- 하지만 실행될 일이 없는 decltype 안에 있는 expression의 경우 incomplete type인 prvalue가 있을 수 있다. (무슨 말일까?)

## 불완전한 형식

- 불완전한 형식은 식별자를 설명하지만 식별자 크기를 확인하는 데 필요한 정보는 포함하지 않는 형식입니다. 

- 불완전한 형식은 다음 형식일 수 있습니다.  
-- 아직 멤버를 지정하지 않은 구조체 형식  
-- 아직 멤버를 지정하지 않은 공용 구조체 형식  
-- 아직 차원을 지정하지 않은 배열 형식  

- void 형식은 완료할 수 없는 불완전한 형식입니다. 
- 불완전한 형식을 완료하려면 누락된 정보를 지정합니다. 

- 불완전한 구조체 형식을 만들려면 해당 멤버를 지정하지 않고 구조체 형식을 선언합니다. 이 예에서 ps 포인터는 student라는 불완전한 구조체 형식을 가리킵니다.
```C
struct student *ps;
```

- 불완전한 구조체 형식을 완료하려면 다음과 같이 멤버를 지정하여 나중에 같은 범위에서 동일 구조체 형식을 선언합니다.
```C
struct student
{
    int num;
}                   /* student structure now completed */
```

- 불완전한 배열 형식을 만들려면 해당 반복 횟수를 지정하지 않고 배열 형식을 선언합니다. 예:

```C
char a[];  /* a has incomplete type */
```

- 불완전한 배열 형식을 완료하려면 다음과 같이 반복 횟수를 지정하여 나중에 같은 범위에서 동일한 이름을 선언합니다.
```C
char a[25]; /* a now has complete type */
```

***
[incomplete type - cppreference](https://en.cppreference.com/w/cpp/language/type)  
[불완전한 형식 - microsoft](https://docs.microsoft.com/ko-kr/cpp/c-language/incomplete-types?view=vs-2019)  
[Incomplete type, what does this mean? - stackoverflow](https://stackoverflow.com/questions/13947054/incomplete-type-what-does-this-mean)  