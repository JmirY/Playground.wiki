<div align="center">
<img width="590" alt="simulator" src="https://user-images.githubusercontent.com/17706039/117005727-8e21b880-ad22-11eb-94e1-980e40da75b6.png">
</div>

---

**Simulator** 는 물리 시뮬레이션 시스템의 컨트롤러입니다.  
강체들의 물리 상태를 업데이트 하거나 **CollisionDetector** 와 **CollisionResolver** 객체를 이용해 충돌을 감지 및 처리합니다.  
**Playground** 객체가 물리 연산 결과값을 필요로 하므로 이를 위한 인터페이스를 제공합니다.  
  
### 물리 시뮬레이션 사이클  
  
**Simulator** 의 *simulate()* 함수를 이용해 오브젝트들의 물리 상태 변화를 시뮬레이팅합니다.  
*simulate()* 함수의 코드입니다.  
  
```cxx
void Simulator::simulate(float duration)
{
    /* 물체들을 적분한다 */
    for (auto& body : bodies)
    {
        body.second->integrate(duration);
    }

    /* 물체 간 충돌을 검출한다 */
    detectCollision();

    /* 충돌들을 처리한다 */
    for (auto& contact : contacts)
    {
        resolver.resolveContact(contact);
        delete contact;
    }
    contacts.clear();
}
```

시뮬레이션 사이클은 세 가지 과정으로 이루어져 있습니다.  
1. 모든 강체의 물리 상태(위치, 방향, 속도 등) 업데이트 하기  
2. 강체 간 충돌 검사하기  
3. 검출된 충돌 처리하기  

---

다음 글을 통해 위 과정에 대해 자세히 알아보세요.  

- [강체(RigidBody) 모델링 하기](https://github.com/JmirY/Playground/wiki/강체(RigidBody)-모델링-하기)  
- [충돌 검사하기](https://github.com/JmirY/Playground/wiki/충돌-검사하기)  
- [충돌 처리하기](https://github.com/JmirY/Playground/wiki/충돌-처리하기)  