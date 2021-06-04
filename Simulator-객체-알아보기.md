**Simulator** 는 물리 시뮬레이션 컨트롤러 객체입니다.  
강체들의 물리 상태를 업데이트 하거나 **CollisionDetector** 와 **CollisionResolver** 객체를 이용해 충돌을 감지 및 처리합니다.  
  
### 물리 시뮬레이션 파이프라인  
  
<img alt="playground - Page 2" src="https://user-images.githubusercontent.com/17706039/120755533-0c9f8f00-c549-11eb-9ae5-343c37efe427.jpeg" width="500" />  

시뮬레이션은 세 가지 과정으로 이루어집니다.  
1. 모든 강체의 물리 상태(위치, 방향, ...) 업데이트 하기  
2. 강체 간 충돌 검사하기  
3. 검출된 충돌 처리하기  

---

다음 글을 통해 위 과정에 대해 자세히 알아보세요.  

- [강체(RigidBody) 모델링 하기](https://github.com/JmirY/Playground/wiki/강체(RigidBody)-모델링-하기)  
- [충돌 검사하기](https://github.com/JmirY/Playground/wiki/충돌-검사하기)  
- [충돌 처리하기](https://github.com/JmirY/Playground/wiki/충돌-처리하기)  