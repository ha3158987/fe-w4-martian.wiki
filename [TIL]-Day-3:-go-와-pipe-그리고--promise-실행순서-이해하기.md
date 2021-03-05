# 진수변환 메소드 
다음부터는 메소드 검색에 시간 버리지 않기❗️
```js
//문자열 -> 10진수 
문자열.charCodeAt(인덱스)

//10진수 -> 16진수
10진수.toString(16)

//16진수 -> 10진수 
parseInt(16진수, 16)

//10진수 -> 문자열
String.fromCharCode(10진수, 10진수, 10진수...)// -> 한글자씩 인자로 전달하면 각각 변환되어서 합쳐진다. 
```
참고: <a href="https://codingsalon.tistory.com/74#comment12657412">이브의 코딩쌀롱✨</a>

--------

아무래도 함수형 프로그래밍을 하다보면 pipe가 꼭 한번씩 언급되는 것 같다.<br>
제대로 pipe 함수를 써보고 싶기도 하고, 들어는 봤지만 완전히 이해를 못하고 있던 터라 <br>
이브랑 pipe 함수를 어떻게 람다표기법으로 바꿔야할지 얘기해보면서 알게된 go함수와 pipe함수를 정리해야겠다 🌷<br>

---------

# pipe 함수란...? 
유인동님에 의하면 pipe의 추상화된 버전이 reduce이고, <br>
pipe는 "함수들"이라는 배열을 통해서 인자를 연속적으로 적용하고, 최종결과로 축약한 것이라고 볼 수 있다고 한다. <br>
pipe의 실행결과는 "**함수**"이다. 즉, **함수를 리턴하는 함수이다.** 
```js
//파이프 함수 만들기
function pipe() {
  const fns = [...arguments];
  return function(arg) {
    return fns.reduce((arg, fn) => fn(arg), arg);
  }
}
```
이걸 람다 표기법으로 변경하면 아래와 같은 코드가 된다. 
```js
const pipe = (...fns) => arg => fns.reduce((arg, fn) => fn(arg), arg);
```

# go 함수란...?
go함수는 첫번째 인자로 "**인자**"를 받고, 두번째 인자부터 함수들을 받아서 **결과를 바로 만드는 함수**이다. 
마찬가지로 go함수를 람다 표기법으로 만들면 아래와 같은 코드가 된다. 
```js
const go = (arg, ...rest) => rest.reduce((arg, fn) => fn(arg), arg);
```
# pipe함수 vs. go함수
```js
const f1 = n => n + 1;
const f2 = n => n + 2;
const f3 = n => n + 3;

const pipe = (...fns) => arg => fns.reduce((arg, fn) => fn(arg), arg);
const go = (arg, ...rest) => rest.reduce((arg, fn) => fn(arg), arg);

pipe(f1, f2, f3)(5); //11
go(5, f1, f2, f3); //11

```
즉, pipe함수와 go함수의 가장 큰 차이는 **활용방법**에 있다고 생각된다. <br>
(물론 인자를 넘겨주는 모양새도 다르긴 하지만)go함수는 실행된 결과를 바로 반환하는 반면, pipe는 
```js
const pipeLine1 = pipe(f1, f2, f3)(3);
const pipeLine2 = pipe(f3, f4, f5)(4);
```
↑ 이렇게 변수에 담아서 연속되는 함수실행의 패턴을 만들 수가 있는 것이다...!

이번에 이브 덕분에 이 부분에 대해서 정말 많이 배웠다 😊

-------

# Promise 실행순서 이해하기
5초에 한번씩 화성에 신호(문자열)를 보내려면 비동기로 실행해야 하는데<br>
막상 코드로 구현을 하려고 하니 아직 Promise의 실행흐름이 명확히 그려지지를 않아 크롱이 주신 예제를 돌려보았다. 
```js
const firstPromise = new Promise((resolve, reject) => {
   setTimeout(() => resolve(1), 2000);
});


firstPromise
    .then((data2) => {
       console.log('data2:', data2);
       return new Promise((resolve) => {
         console.log('resolve:', resolve);
         setTimeout(() => resolve(data2 + 1), 2000);
      })
    })
    .then((result) => console.log('final:', result));

/* 실행순서
Promise {<pending>}
data2: 1
resolve: ƒ () { [native code] }
final: 2
*/
```
log 순서를 보면 기재된 순서와 똑같이 data2 -> resolve -> final이 출력되었다. <br>
이처럼 Promise는 비동기 함수들의 실행순서를 보장해줌으로써 제어할 수 있게 해준다. <br>
firstPromise의 resolve 콜백함수는 then이 되어 1을 data2로 전달받는다. <br>

위 로직을 응용해서 예제를 만들어보았다. 
```js
function print (str){
    console.log(str);
}

const practice = new Promise((res, rej) => {
    setTimeout(() => res("helloooo"), 2000);
});


practice
  .then((receivedStr) => {
    console.log("뭐 받았니?");
    return new Promise((res) => {
        setTimeout(() => res(`${receivedStr} Dico`), 2000);
    })
})
  .then((result) => console.log("출력결과:", result)); 

/* 실행순서
Promise {<pending>}
뭐 받았니?
출력결과: helloooo Dico
*/
```

유인동님 강의에서 또 다른 예제를 실행해보니 실행순서가 조금 더 잘보인다.
```js
function square(a) {
    return new Promise(function(resolve) {
    setTimeout(function() {
        resolve(a * a);
    }, 1000); 
    });
}

console.log(1);
square(10).then(function(res) {
    console.log(2);
    console.log(res);
}); 
console.log(3);


/* 실행순서
1
3
2
100
*/
```
코드가 작성된 순서대로(위에서 아래로) 실행되는 것이 아니라, 동기코드 → 비동기코드 순서대로 실행이 된다.<br>
그래서 위 예제에서는 3이 2보다 먼저 출력이 되는데, 만약 1 → 2 → 3 순서로 출력을 하고자 한다면 아래와 같이 수정해야 한다. <br>
```js
console.log(1);
square(10)
.then(function(res) {
    console.log(2);
    console.log(res);
})
.then(() => console.log(3))

/* 실행순서
1
2
100
3
*/
```
이제 조금은 끼워맞춰 볼 수 있을 것 같은데..⁉️<br> 
나머지는 후딱 이것저것 넣어보고 실행해보면서 알아봐야겠다 🤔 🪐

--------
# Reference 
https://codingsalon.tistory.com/74#comment12657412
https://www.inflearn.com/course/%ED%95%A8%EC%88%98%ED%98%95-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D/lecture/6781?tab=curriculum
https://www.inflearn.com/course/%ED%95%A8%EC%88%98%ED%98%95-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D/lecture/6798?tab=curriculum&speed=1.25