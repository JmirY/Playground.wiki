<div align="center">
<img width="709" alt="스크린샷 2021-05-06 오후 4 51 32" src="https://user-images.githubusercontent.com/17706039/117261642-58e4aa00-ae8b-11eb-95f3-214cba60ba1c.png">
</div>

---

**GUI** 객체는 [Dear ImGui](https://github.com/ocornut/imgui) 라이브러리를 이용해 GUI 를 그립니다.  
GUI 는 아래와 같은 컴포넌트로 이루어져 있습니다.  
  
<img width="1251" alt="스크린샷 2021-05-06 오후 5 00 23" src="https://user-images.githubusercontent.com/17706039/117263802-9c401800-ae8d-11eb-806e-ee722198fcc5.png">

1. **Scene**  
시뮬레이션 세계를 보여줍니다.  
**Renderer** 객체가 제공하는 텍스처 이미지를 렌더합니다.  
오브젝트를 클릭하여 선택할 수 있습니다.  
  
2. **Object Palette**  
원하는 모양의 오브젝트 버튼을 눌러 시뮬레이션에 추가합니다.  
  
3. **Simulation Control**  
시뮬레이션 멈춤 & 재개, 오브젝트 삭제와 같은 시뮬레이션 조작 인터페이스를 제공합니다.  

4. **Object List**  
시뮬레이션 중인 모든 오브젝트를 표시합니다.  

5. **Attributes**  
*Global* 탭에서 시뮬레이션 변수를 변경할 수 있고,  
*Object* 탭에서 선택된 오브젝트의 속성을 변경할 수 있습니다.  