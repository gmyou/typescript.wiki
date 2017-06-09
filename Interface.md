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