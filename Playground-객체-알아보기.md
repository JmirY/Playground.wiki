<div align="center">
<img width="505" alt="스크린샷 2021-05-06 오후 8 16 00" src="https://user-images.githubusercontent.com/17706039/117289750-efbf5f80-aea7-11eb-97f0-a7acd58728a7.png">
</div>

---

**Playground** 객체는 Simulator, Renderer, GUI 객체를 속성으로 지니며 이들을 이용해 앱의 메인 로직을 수행합니다.  
*run()* 함수를 통해 자세히 살펴보겠습니다.  

```cxx
void Playground::run()
{
    /* 프레임 간 시간 계산을 위해 필요 */
    double prevTime = glfwGetTime();
    double curTime, deltaTime;

    while (!glfwWindowShouldClose(renderer.getWindow()))
    {
        /* 키보드 입력 처리 */
        handleKeyboardInput();
        
        /* 프레임 간 시간 계산 */
        curTime = glfwGetTime();
        deltaTime = curTime - prevTime;
        prevTime = curTime;

        /* 물리 시뮬레이션 */
        if (isSimulating)
            simulator.simulate(deltaTime, contactInfo);

        /* 배경 렌더 */
        renderer.renderBackground();

        /* 오브젝트 렌더 */
        for (auto& object : objects)
        {
            float modelMatrix[16];
            object.second->body->getTransformMatrix(modelMatrix);
            renderer.renderObject(
                object.second->id,
                object.second->color,
                modelMatrix,
                object.second->isSelected,
                object.second->isFixed
            );
        }

        /* GUI 이벤트 처리 */
        while (!eventQueue.isEmpty())
        {
            handleEvent(eventQueue.pop());
        }

        /* GUI 렌더 */
        userInterface.renderAll(eventQueue, objects, isSimulating, selectedObjectIDs);
    }
}
```

GUI 렌더 인터페이스를 호출할 때 이벤트 큐의 참조를 인자로 넘깁니다.  
GUI 객체는 사용자와의 상호작용으로 발생한 이벤트를 이 참조를 통해 이벤트 큐에 push 합니다.  
이렇게 이벤트의 생산과 처리를 담당하는 객체를 달리하면 멀티 스레딩 적용이 용이해집니다.