<div align="center">
<img width="453" alt="스크린샷 2021-05-05 오후 11 41 13" src="https://user-images.githubusercontent.com/17706039/117159637-694d4400-adfb-11eb-89cf-7a1f8f8e692d.png">
</div>

---

<img width="1251" alt="스크린샷 2021-05-05 오후 11 55 20" src="https://user-images.githubusercontent.com/17706039/117165150-33f72500-ae00-11eb-9dcd-deca715c74a4.png">


시뮬레이션 씬(scene)은 위 그림에서 초록색으로 강조된 부분입니다.  
**Renderer** 객체는 이 씬을 구성하는 요소(배경 및 오브젝트 등)를 그려냅니다.  
또한 사용자가 자유롭게 시점을 이동할 수 있도록 카메라 조작 인터페이스를 지원합니다.  
  
시뮬레이션 씬 렌더 시 *전용 프레임 버퍼*(텍스처 버퍼가 바인드 돼있음)를 바인드하고  
전체 윈도우 렌더 시 *기본(default) 프레임 버퍼*를 바인드합니다.  
이렇게 하는 이유는,  
매 프레임의 시뮬레이션 씬을 단순 텍스처로 export 하여  
이를 GUI 라이브러리(Dear ImGui)가 GUI 컴포넌트로서 렌더하기 위함입니다.  