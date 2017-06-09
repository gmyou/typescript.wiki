## Indexable 타입

함수 타입을 설명하기 위해 인터페이스를 사용하는 방법과 마찬가지로, `[10]`, 또는 `ageMap[ "daniel"]` 처럼 “인덱스”할 수있는 타입을 정의 할 수 있습니다. 인덱싱 가능 유형에는 인덱싱 할 때 대응되는 리턴 타입과 함께 객체에 대해 인덱싱하는 데 사용할 수있는 타입을 설명하는 _Index signature_ 가 있습니다. 예를 들어 보겠습니다.

```typescript
interface StringArray {
    [index: number]: string;
}
let myArray: StringArray;
myArray = ["Bob", "Fred"];
let myStr: string = myArray[0];
```
위에서 _Index signature_를 갖는 `StringArray` 인터페이스가 있습니다. 이 _Index signature_ 는 `StringArray`가 `number`로 인덱스 될 때 `string`을 리턴한다는 것을 나타냅니다.

지원되는 _Index signature_ 에는 문자열과 숫자의 두 가지 타입이 있습니다. 두 가지 타입의 인덱서를 모두 지원하는 경우에는 숫자 인덱서에서 반환 된 형태는 문자열 인덱서에서 반환 된 형태의 하위 형태이어야 합니다. 이는 `number`를 사용하여 색인을 생성 할 때 JavaScript가 객체로 색인하기 전에 실제로 JavaScript를 문자열로 변환하기 때문입니다. 즉, `100 (number)`로 인덱싱하는 것은 `"100" (string)`으로 인덱싱하는 것과 동일하므로 두 가지가 일관성이 있어야합니다.

```typescript
class Animal {
    name: string;
}
class Dog extends Animal {
    breed: string;
}
// Error: "문자열"로 색인을 생성하면 가끔 "Dog"가 생깁니다.
interface NotOkay {
    [x: number]: Animal;
    [x: string]: Dog;
}
```
문자열 _Index signature_ 은 “Dictionary” 패턴을 설명하는 강력한 방법이지만 모든 프로퍼티가 리턴 타입과 일치 해야 합니다. 이것은 문자열 인덱스 `obj.property`가 `obj["property"]`로 사용 가능하다는 것을 선언되기 때문입니다. 다음 예제에서 `name`의 형식은 문자열 인덱스의 형식과 일치하지 않으며 _Type-checker_ 에서 오류가 발생합니다
```typescript
interface NumberDictionary {
    [index: string]: number;
    length: number;    // ok, length is a number
    name: string;      // error, 'name'의 타입은 인덱서의 하위 타입이 아닙니다.
}
```
마지막으로 인덱스에 할당하지 못하도록 _Index signature_ 을 읽기 전용으로 만들 수 있습니다.
```typescript
interface ReadonlyStringArray {
    readonly [index: number]: string;
}
let myArray: ReadonlyStringArray = ["Alice", "Bob"];
myArray[2] = "Mallory"; // error!
```
_Index signature_ 이 읽기 전용이기 때문에 `myArray[2]`에 값을 설정할 수 없습니다.


[별해1](https://hyunseob.github.io/2016/10/17/typescript-interface/)


JavaScript의 객체는 프로퍼티 접근자(Property accessor)를 두 가지 제공한다. 하나는 점 표기법(Dot notation)이고, 다른 하나는 괄호 표기법(Bracket notation)이다. 기본적으로 점 표기법을 자주 사용하기는 하지만, 동적으로 프로퍼티에 접근하려는 경우 문자열으로 프로퍼티에 접근할 수 있는 괄호 표기법을 사용하기도 한다.

그러나 TypeScript는 괄호 표기법으로 프로퍼티에 접근하려고 하면 애로사항이 꽃 핀다. 다음의 코드를 보자

```typescript
const dict = {
  foo: 1,
  bar: 2
};
Object.keys(dict)
.forEach(k => console.log(dict[k]));
```
예제가 조금 이상하긴 하지만 JavaScript 개발을 조금이라도 해봤다면 동적으로 프로퍼티에 접근하는 상황이 종종 있었을 것이다. JavaScript에서 이 코드는 정상적으로 동작한다. 그러나 TypeScript에서는 dict의 프로퍼티를 동적으로 접근하는 부분(`console.log` 인자 부분)에서 `error: Index signature of object type implicitly has an 'any' type.` 이라는 에러가 나면서 컴파일이 되지 않는다.1 TypeScript가 괄호 표기법을 제공하지 않는 것은 아니지만, 동적인 키 값을 사용하게 되면 에러가 발생한다.

에러 원인은 간단하다. 어떤 타입의 프로퍼티에 접근하는 지 알 수 없기 때문에 리턴 값을 묵시적으로 `any` 타입으로 변환하므로 에러를 띄우는 것이다. 이를 해결하기 위해서는 `noImplicitAny` 값을 `false`로 바꾸던지, 객체 자체를 _Indexable_ 하게 만드는 방법밖에 없다. 객체를 `Indexable` 하게 만드려면 인덱스 시그니처(Index signature)를 사용하면 된다.

```typescript
interface Indexable {
  [key: string]: any;
}
const dict: Indexable = {
  foo: 1,
  bar: 2
};
Object.keys(dict)
.forEach(k => console.log(dict[k])); // OK
```
위에 새로 추가된 인터페이스 내부 `[key: string]: any`라는 문장이 바로 인덱스 시그니처다. 괄호 표현법과 함께 `string`으로 접근하게 되면 `any`타입의 무언가를 돌려줄 것이라는 의미다. 여기서는 묵시적으로 `any` 타입을 리턴하지 않으므로 에러가 발생하지 않는다. 하지만 키 값으로 `number`나 `Symbol` 같은 다른 타입을 넘기게 되면 다시 에러가 발생하기 때문에 마찬가지로 필요하다면 인덱스 시그니처를 정의해야 한다.

[별해2](http://blog.powerumc.kr/497)

Cars 인터페이스가 배열/컬렉션 객체가 아니지만, 마치 배열/컬렉션 객체의 아이템을 가져오는 것처럼, 인덱서를 사용할 수 있다.
```typescript
interface Cars {
    [num: number]: string;
}
 
let cars: Cars;
cars = ["Cadillac", "Benz", "BMW", "Audi"];
 
console.log(cars[0]);
```