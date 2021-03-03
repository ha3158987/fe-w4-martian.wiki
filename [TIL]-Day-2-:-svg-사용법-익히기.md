
## viewbox란?
viewBox는 svg요소가 가지는 svg의 요소가 svg요소의 viewport의 경계범위까지 확장 또는 축소, 위치지정 및 분할을 할 수 있게 해주는 속성.<br>
다음의 순서로 4개의 값을 받는다:
> viewBox = "`<min-x>`, `<min-y>`, `<width>`, `<height>`"

`<min-x>`, `<min-y>`는 왼쪽 최상단을 기준으로 한다.<br>
`<width>`, `<height>`는 음수를 적용할 수 없으며, 0일 경우(둘 중 하나의 값이 0이여도) svg의 요소는 화면에 노출되지 않는다.<br>

![image](https://user-images.githubusercontent.com/65105537/109746721-316a2a80-7c19-11eb-9cd8-89b5032c3d6b.png)<br>














----------------------
# Reference 
https://ryujek.tistory.com/entry/viewBox