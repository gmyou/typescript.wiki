[Variable Declarations](https://www.typescriptlang.org/docs/handbook/variable-declarations.html)

## let
```javascript
for (var i = 0; i < 10; i++) {
    setTimeout(function() { console.log(i); }, 100 * i);
}
```
>코드에서 setTimeout에 전달하는 함수 표현식은 실제로 동일 Scope에서 같은 i를 참조합니다. 그게 무슨 뜻인지 잠시 생각해 봅시다. setTimeout은 몇 밀리초 후에 함수를 실행하지만, for loop가 실행을 멈춘 후에 실행됩니다. for loop가 실행을 마치면 i의 값은 10입니다. 따라서 주어진 함수가 호출 될 때마다 10이 출력됩니다!

```javascript
for (var i = 0; i < 10; i++) {
    (function(i) {
        setTimeout(function() { console.log(i); }, 100 * i);
    })(i);
}
```
>일반적인 해결 방법은 각 반복마다 i를 캡처하는 IIFE(Immediately Invoked Function Expression : 함수를 바로 호출 하는 표현식)를 사용하는 것입니다.
```javascript
for (let i = 0; i < 10; i++) {
    setTimeout(function() { console.log(i); }, 100 * i);
}
```
>let 선언문은 루프의 일부로 선언 될 때 크게 다른 행동을 합니다. 루프 자체에 새로운 환경을 도입하기보다는 이러한 선언은 반복마다 새로운 Scope을 만듭니다. 어쨌든 IIFE를 사용하여이 작업을 수행했던 이전의 setTimeout 예제를 let 선언을 이용하여 변경할 수 있습니다.
* https://github.com/gmyou/typescript/commit/cf4d1ce7ee97c26367fb0e4431b67b3f4d0e2e79

## const
다시 할당은 안되나 참조값은 변경 가능
```javascript
const numLivesForCat = 9;
const kitty = {
    name: "Aurora",
    numLives: numLivesForCat,
}

// Error
kitty = {
    name: "Danielle",
    numLives: numLivesForCat
};

// all "okay"
kitty.name = "Rory";
kitty.name = "Kitty";
kitty.name = "Cat";
kitty.numLives--;
```