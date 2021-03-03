
## viewbox란?
viewBox는 svg요소가 가지는 svg의 요소가 svg요소의 viewport의 경계범위까지 확장 또는 축소, 위치지정 및 분할을 할 수 있게 해주는 속성.<br>
다음의 순서로 4개의 값을 받는다:
> viewBox = "`<min-x>`, `<min-y>`, `<width>`, `<height>`"

`<min-x>`, `<min-y>`는 왼쪽 최상단을 기준으로 한다.<br>
`<width>`, `<height>`는 음수를 적용할 수 없으며, 0일 경우(둘 중 하나의 값이 0이여도) svg의 요소는 화면에 노출되지 않는다.<br>

![image](https://user-images.githubusercontent.com/65105537/109746721-316a2a80-7c19-11eb-9cd8-89b5032c3d6b.png)<br>


-----
## Figma로 svg만들기 
Figma를 이용해서 원하는 모양을 만든 다음에 svg로 다운로드를 하면, 코드 형태로 저장이 되기 때문에 HTML에 바로 추가할 수가 있다.<br> 

### 사용순서 
1. Figma에서 원하는 그림 만들기 => svg로 저장 <br>
<a href="https://www.figma.com/file/l6LouRKA1r7peNpGwppt4S/translator?node-id=0%3A1" target="_blank">Figma 바로가기</a>

2. VSC에 이미지를 추가하듯 svg파일을 추가<br>
![image](https://user-images.githubusercontent.com/65105537/109817838-b8e58700-7c75-11eb-9f43-b3ec29b2e71e.png)<br>
Figma로 만들어진 svg는 대략 이런 모양이다..😅<br>
![image](https://user-images.githubusercontent.com/65105537/109818109-fb0ec880-7c75-11eb-99b6-e4fc4837af95.png)<br>
아무래도 DOM핸들링을 해야해서 svg태그를 통째로 넣어줬지만 사실 svg를 추가할 수 있는 방법은 여러가지가 있다.<br>
<a href="https://opentutorials.org/course/2418/13666" target="_blank">생활코딩 참고</a> <br>
위 스샷에서 보여지는 `path`태그가 바로 텍스트 요소!<br>

-------

## 회고 
원판을 그리느라 svg를 공부한다고 오전부터 너무나 많은 시간을 보냈다.<br>
이걸로 하면 요소 하나하나를 핸들링 할 수 있는 건지, 텍스트는 어떻게 추가할 수 있는 건지 등등 아무것도 모르는 상태에서 이것저것 해보다보니 시간이 그냥 훅! 갔다. <br>
시행착오가 많을 수밖에 없었지만 그래도 svg가 뭔지는 알게 되었고 또 구글링하면서 아주 탐나는 방법을 하나 발견했다.<br>
https://medium.com/hackernoon/a-simple-pie-chart-in-svg-dbdd653b6936<br>
https://jsfiddle.net/p80v9eow/10/<br>
svg로(정확히는 자바스크립트로) 파이차트를 그리는 코드는 누군가가 올려둔건데, 언젠가 한번쯤은 꼭 만들어보고 싶게 생긴 코드다.<br> 
이걸 좀 더 빨리 발견했다면 CS10에서도 활용할 수 있었을텐데 ㅎㅎ <br>
여튼 제일 시간이 많이 걸릴꺼라고 예상했던 UI가 끝났으니 나머지에 속도를 좀 낼 수 있을꺼라 믿고 남은 시간도 파이팅❗️💪<br>
![image](https://user-images.githubusercontent.com/65105537/109819057-feef1a80-7c76-11eb-9e36-3d99c4f4d126.png)









----------------------
# Reference 
https://ryujek.tistory.com/entry/viewBox<br>
https://medium.com/hackernoon/a-simple-pie-chart-in-svg-dbdd653b6936
https://opentutorials.org/course/2418/13666