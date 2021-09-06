**강체** 란 형태가 변치 않는 물체를 의미합니다.  
강체의 속성에 대해 생각해 보고, 이를 코드로 표현해보겠습니다.  

## 질량  
물체는 질량을 갖습니다. 이는 float 자료형으로 나타냅니다.  
보통은 질량의 역수를 저장하는데요, 여러 공식에서 질량의 역수가 쓰이기 때문입니다.
```cxx
class RigidBody
{
  float inverseMass;
}
```

## 위치  
강체의 위치는 3차원 좌표로 표현합니다.  
3차원 좌표는 3차원 벡터 자료형을 통해 표현합니다.  
```cxx
struct Vector3
{
  float x, y, z;
}
```
벡터 자료형을 이용해 강체의 위치를 다음과 같이 구현합니다.  
```cxx
class RigidBody
{
  float inverseMass;
  Vector3 position;
}
```

## 속도와 가속도  
속도는 시간의 변화에 따라 위치를,  
가속도는 시간의 변화에 따라 속도를 변화시킵니다.  
대개 가속도 속성에는 중력 가속도만을 저장합니다.  
두 속성은 벡터 자료형으로 표현합니다.  
```cxx
class RigidBody
{
  float inverseMass;
  Vector3 position;
  Vector3 velocity;
  Vector3 acceleration;
}
```

## 방향  
강체의 방향은 [오일러 각](https://ko.wikipedia.org/wiki/오일러_각) 으로 표현할 수 있지만 [김벌 락(gimbal lock)](https://en.wikipedia.org/wiki/Gimbal_lock) 이 발생할 수 있습니다.  
이에 대한 대안으로 단위 [사원수(quaternion)](https://ko.wikipedia.org/wiki/사원수) 를 이용합니다.  
아래는 사원수로 나타낸 물체의 방향입니다.  

<img width="348" alt="스크린샷 2021-05-09 오후 9 03 17" src="https://user-images.githubusercontent.com/17706039/117571547-006f1000-b10a-11eb-811a-cf48fc391b66.png">  
  
이때 x, y, z 가 회전축 그리고 theta 가 회전각입니다.  
단위 사원수만이 물체의 방향을 표현하므로 크기는 언제나 1 입니다.  
사원수 자료형과 강체의 방향은 아래와 같이 구현합니다.  

```cxx
struct Quaternion
{
  float w, a, b, c;
}

class RigidBody
{
  float inverseMass;       // 질량
  Vector3 position;        // 위치
  Vector3 velocity;        // 속도
  Vector3 acceleration;    // 가속도
  Quaternion orientation;  // 방향
}
```

## 각속도  
각속도는 회전축(벡터)과 회전 속력(스칼라)의 곱으로 표현합니다.  
이때 회전축 벡터는 정규화되어야 합니다.  
```cxx
class RigidBody
{
  float inverseMass;       // 질량
  Vector3 position;        // 위치
  Vector3 velocity;        // 속도
  Vector3 acceleration;    // 가속도
  Quaternion orientation;  // 방향
  Vector3 rotation;        // 각속도
}
```

## 관성 모멘트  
[관성 모멘트(Moment of inertia)](https://ko.wikipedia.org/wiki/관성_모멘트) 는 물체가 회전 운동을 유지하려는 정도입니다.  
이는 선 운동에서의 질량에 대응되는 물리량입니다.  
물체가 회전 운동할 때, 회전축과 관성 모멘트를 측정하는 기준축에 따라 그 값이 달라집니다.  
그러한 관성 모멘트들을 하나의 자료형으로 표현하기 위해 [관성 모멘트 텐서(moment of inertia tensor)](https://en.wikipedia.org/wiki/Moment_of_inertia#Inertia_tensor) 를 사용합니다.  

<img width="185" alt="스크린샷 2021-05-10 오후 2 52 11" src="https://user-images.githubusercontent.com/17706039/117611943-55109a80-b19f-11eb-9322-dae4e7046676.png">

위의 그림이 관성 모멘트 텐서이며
<img width="48" alt="스크린샷 2021-05-10 오후 2 55 03" src="https://user-images.githubusercontent.com/17706039/117612180-b6d10480-b19f-11eb-80fd-eb123ab9a2e4.png">
원소의 의미는 '물체가 x축을 기준으로 회전할 때 y축에 대한 관성 모멘트' 입니다.  
관성 모멘트 텐서는 3 X 3 행렬로 표현 가능합니다.  
관성 모멘트 텐서 또한 질량과 같은 이유로 역행렬로 저장합니다.  

```cxx
struct Matrix3
{
  // 1행 1열, 1행 2열, 1행 3열, ...
  // 위 순서대로 원소를 저장
  float entries[9];
}

class RigidBody
{
  float inverseMass;             // 질량
  Vector3 position;              // 위치
  Vector3 velocity;              // 속도
  Vector3 acceleration;          // 가속도
  Quaternion orientation;        // 방향
  Vector3 rotation;              // 각속도
  Matrix3 inverseInertiaTensor;  // 관성 모멘트
}
```

## 힘과 돌림힘(토크)  
단위 시간당 물체에 적용된 힘과 [돌림힘](https://ko.wikipedia.org/wiki/돌림힘)은 객체의 속성에 축적됩니다.  

```cxx
class RigidBody
{
  float inverseMass;             // 질량
  Vector3 position;              // 위치
  Vector3 velocity;              // 속도
  Vector3 acceleration;          // 가속도
  Quaternion orientation;        // 방향
  Vector3 rotation;              // 각속도
  Matrix3 inverseInertiaTensor;  // 관성 모멘트
  Vector3 force;                 // 힘
  Vector3 torque;                // 돌림힘
}
```

## 강체 적분하기  
운동하는 물체는 시간이 지남에 따라 물리적 상태가 변화합니다.  
이를 수행하는 함수 *integrate()* 을 강체 객체에 정의합니다. 
 
```cxx
class RigidBody
{
  float inverseMass;             // 질량
  Vector3 position;              // 위치
  Vector3 velocity;              // 속도
  Vector3 acceleration;          // 가속도
  Quaternion orientation;        // 방향
  Vector3 rotation;              // 각속도
  Matrix3 inverseInertiaTensor;  // 관성 모멘트
  Vector3 force;                 // 힘
  Vector3 torque;                // 돌림힘

  void integrate(float deltaTime);
}
```

*integrate()* 함수 내에선 아래의 순서로 강체의 상태를 업데이트합니다.  
1. 힘과 돌림힘으로부터 가속도와 각가속도 계산하기.  
2. 가속도와 각가속도를 이용해 속도과 각속도를 업데이트하기.  
3. 속도와 각속도를 이용해 위치와 방향을 업데이트하기.  

각 순서에 대해 자세히 알아보겠습니다.  
### 1. 힘과 돌림힘으로부터 가속도와 각가속도 계산하기  

<img width="285" alt="스크린샷 2021-05-10 오후 3 33 57" src="https://user-images.githubusercontent.com/17706039/117615759-25649100-b1a5-11eb-910a-ec18c6f58448.png">  

[뉴턴의 제 2 법칙](https://ko.wikipedia.org/wiki/뉴턴_운동_법칙#제2법칙:_가속도의_법칙)으로부터 가속도와 각가속도를 계산해내는 식을 만들 수 있습니다.  

```cxx
// 일러두기: Vector3, Matrix3, Quaternion 클래스는 연산자 오버로딩이 완료돼 있습니다.

void RigidBody::integrate(float deltaTime)
{
  // 가속도 계산
  Vector3 acc = acceleration;
  acc += force * inverseMass;
  // 각가속도 계산
  Vector3 angularAcc = torque * inverseInertiaTensor;
}
```

## 2. 속도와 각속도 업데이트하기  
가속도와 각가속도를 이용해 주어진 시간(*t*)이 흐른 뒤의 속도와 각속도를 계산합니다.  

<img width="210" alt="스크린샷 2021-05-10 오후 4 05 01" src="https://user-images.githubusercontent.com/17706039/117618828-7b3b3800-b1a9-11eb-8c63-ab9e7df3f54a.png">

```cxx
// 일러두기: Vector3, Matrix3, Quaternion 클래스는 연산자 오버로딩이 완료돼 있습니다.

void RigidBody::integrate(float deltaTime)
{
  // 가속도 계산
  Vector3 acc = acceleration;
  acc += force * inverseMass;
  // 각가속도 계산
  Vector3 angularAcc = torque * inverseInertiaTensor;

  // 속도 & 각속도 업데이트
  velocity += acc * deltaTime;
  rotation += angularAcc * deltaTime;
}
```

## 3. 위치와 방향 업데이트하기  
속도와 각속도를 이용해 주어진 시간(*t*)이 흐른 뒤의 위치와 방향을 계산합니다.  
새로운 위치(*p'*)를 계산하는 식은 아래와 같습니다.  

<img width="136" alt="스크린샷 2021-05-10 오후 9 39 00" src="https://user-images.githubusercontent.com/17706039/117660450-2367f580-b1d8-11eb-87a6-a2c51177eec9.png">  

방향을 계산하기 위해 3차원 벡터로 표현된 각속도를 사원수로 변환합니다.  
사원수의 *w* 부분만 0 이고 나머지 원소 *x*, *y*, *z* 는 벡터로부터 그대로 복사하면 됩니다.  

<img width="343" alt="스크린샷 2021-05-10 오후 9 45 06" src="https://user-images.githubusercontent.com/17706039/117661172-fd8f2080-b1d8-11eb-8139-4e44ff7cbc40.png">

사원수로 변환 후, 아래의 식을 통해 새로운 방향을 계산합니다.(변수 아래의 꺽쇠 기호는 그 변수가 사원수임을 의미)  

<img width="136" alt="스크린샷 2021-05-10 오후 9 37 44" src="https://user-images.githubusercontent.com/17706039/117660303-f6b3de00-b1d7-11eb-936f-e9af0be6da3f.png">

theta 가 방향, omega 가 각속도를 의미합니다.  

```cxx
// 일러두기: Vector3, Matrix3, Quaternion 클래스는 연산자 오버로딩이 완료돼 있습니다.

struct Quaternion
{
  float w, a, b, c;
  
  Quaternion rotateByScaledVector(Vector3 vec, float scale)
  {
    return *this * Quaternion(0.0f, vec.x * scale, vec.y * scale, vec.z * scale);
  }
}

void RigidBody::integrate(float deltaTime)
{
  // 가속도 계산
  Vector3 acc = acceleration;
  acc += force * inverseMass;
  // 각가속도 계산
  Vector3 angularAcc = torque * inverseInertiaTensor;

  // 속도 & 각속도 업데이트
  velocity += acc * deltaTime;
  rotation += angularAcc * deltaTime;

  // 위치 & 방향 업데이트
  position += velocity * deltaTime;
  orientation += orientation.rotateByScaledVector(rotation, duration * 0.5f);
}
```
