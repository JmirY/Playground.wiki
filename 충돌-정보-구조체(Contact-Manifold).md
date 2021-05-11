## 충돌 정보 구조체(Contact Manifold)  

CollisionDetector 객체가 충돌을 감지했을 때 충돌 처리를 바로 수행하지 않기 때문에,  
충돌 처리를 위한 정보를 어딘가에 저장할 필요가 있다.  
바로 그때 Contact 구조체를 사용한다.  

<img src="https://user-images.githubusercontent.com/17706039/117811283-52936b00-b29b-11eb-8717-23cdca070af5.png" width="400"/>

Contact 구조체는 다음과 같은 정보를 저장한다.  
- 충돌하는 강체들의 포인터 (강체-지면 충돌 시 배열의 두 번째 원소는 nullptr)  
- 충돌 법선 벡터  
- 충돌이 일어난 지점의 좌표  
- 두 오브젝트가 겹친 정도  
- 반발 계수와 마찰 계수  

Playground 객체는 메인 루프 중 한 번의 iteration 을 거치며 생성된 모든 Contact 구조체들을 컨테이너에 저장한다.  
그리고 이들을 CollisionResolver 객체를 통해 처리한다.  