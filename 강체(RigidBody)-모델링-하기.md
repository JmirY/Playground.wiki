**강체** 란 형태가 변치 않는 물체를 의미한다.  
강체의 속성에 대해 생각해 보고, 이를 코드로 구현하자.  

## 질량  
물체는 질량을 갖는다. 이는 float 자료형으로 나타낸다.  
```cxx
class RigidBody
{
  float mass;
}
```

## 위치  
강체의 위치는 3차원 좌표로 표현할 수 있다.  
3차원 좌표는 3차원 벡터 자료형을 통해 표현한다.  
```cxx
struct Vector3
{
  float x, y, z;
}
```
벡터 자료형을 이용해 강체의 위치를 다음과 같이 구현한다.  
```cxx
class RigidBody
{
  float mass;
  Vector3 position;
}
```

## 속도와 가속도  
속도는 시간의 변화에 따라 위치를,  
가속도는 시간의 변화에 따라 속도를 변화시킨다.  
두 속성은 벡터 자료형으로 표현 가능하다.  
```cxx
class RigidBody
{
  float mass;
  Vector3 position;
  Vector3 velocity;
  Vector3 acceleration;
}
```

## 방향  
강체의 방향은 [오일러 각](https://ko.wikipedia.org/wiki/오일러_각) 으로 표현할 수 있지만 [김벌 락(gimbal lock)](https://en.wikipedia.org/wiki/Gimbal_lock) 이 발생할 수 있다.  
이에 대한 대안으로 단위 [사원수(quaternion)](https://ko.wikipedia.org/wiki/사원수) 를 이용한다.  
아래는 사원수로 나타낸 물체의 방향이다.  

<img width="348" alt="스크린샷 2021-05-09 오후 9 03 17" src="https://user-images.githubusercontent.com/17706039/117571547-006f1000-b10a-11eb-811a-cf48fc391b66.png">  
  
이때 x, y, z 가 회전축 그리고 theta 가 회전각이다.  
단위 사원수만이 물체의 방향을 표현하므로 크기는 1 이다.  
사원수 자료형과 강체의 방향은 아래와 같이 구현한다.  

```cxx
struct Quaternion
{
  float w, a, b, c;
}

class RigidBody
{
  float mass;              // 질량
  Vector3 position;        // 위치
  Vector3 velocity;        // 속도
  Vector3 acceleration;    // 가속도
  Quaternion orientation;  // 방향
}
```

## 각속도  
