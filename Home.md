## PunchList

- [O] 모든 파일이 Template 엔진을 거친다. Static 파일이나 Image 파일 등은 불필요한 과정.
  - To-be : HTML은 Template/Static 둘 다 존재할 수 있으므로 확장자로 구분하지 않고 Template을 우선적으로 탐색 후 파일이 없는 경우에 static 경로에서 탐색하는 로직으로 변경
- [ ] 템플릿 엔진을 거칠 때 Reflection 적용해서 임의의 Class에 대해서 Getter를 호출해서 데이터를 가져오도록 구현한다.
- [ ] Singleton으로 적용한다. 가능하면 @Bean 등록을 따라서 구현해본다.
- [ ] ExceptionHandler와 HandlerException의 로직을 리팩터링해본다. 우선 Handler의 초기화 로직을 개선할 수 있는 방법을 찾아본다. 핸들러 호출마다 invoke되는 로직을 메서드를 저장해서 invoke없이 실행하도록 리팩터링한다.