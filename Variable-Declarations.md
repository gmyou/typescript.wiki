[Variable Declarations](https://www.typescriptlang.org/docs/handbook/variable-declarations.html)

## let
```javascript
for (var i = 0; i < 10; i++) {
    setTimeout(function() { console.log(i); }, 100 * i);
}
```

```javascript
for (var i = 0; i < 10; i++) {
    (function(i) {
        setTimeout(function() { console.log(i); }, 100 * i);
    })(i);
}
```

```javascript
for (let i = 0; i < 10; i++) {
    setTimeout(function() { console.log(i); }, 100 * i);
}
```

* https://github.com/gmyou/typescript/commit/cf4d1ce7ee97c26367fb0e4431b67b3f4d0e2e79
* https://github.com/gmyou/typescript/blob/e2f8504a0af14cb8004040c875c23505879e830d/variable-declarations/capturing-quirks.ts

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