JavaScript는 일반적으로 클라이언트 측 (웹 브라우저 내)에서 실행되는 웹 페이지에서 사용되는 스크립팅 언어입니다. 웹 페이지의 요소와 상호 작용하고 사용자가 시작한 작업에 응답하기위한 많은 기본 기능을 갖춘 범용 언어입니다.

자바 스크립트의 이름에는 "자바"가 있지만 자바와 비슷한 것 외의 다른 것은 아닙니다. JavaScript의 공식 이름은 ECMAScript입니다 (ECMA는 표준 컴퓨터 단체 인 유럽 컴퓨터 제조업체 협회입니다). 그것은 Netscape Communications에 의해 처음 만들어졌습니다. ([위키 피 디아 : 자바 스크립트] (http://en.wikipedia.org/wiki/JavaScript))


# `<script>` tag

자바 스크립트는 일반적으로 HTML의 "헤드"섹션에 포함되어 있지만 `<script>` 태그를 사용하여 지정되지만 HTML 문서 내의 어느 위치 에나 배치 할 수 있습니다.

```html
<html>              
  <head>              
    <script type="text/javascript">              
      //JavaScript goes here

    </script>
  </head>              
</html>              
```
	
HTML 외부의 파일에 JavaScript를 작성하고 스크립트 태그에서 해당 파일을 가리킬 수도 있습니다.

```html
<script type="text/javascript" src="myscript.js"></script>
```


# Console

가장 먼저 배울 점은 디버깅 출력을 얻는 방법입니다. 내장 된 console.log 메소드를 사용하여 콘솔에 쓸 수 있습니다.
```javascript
console.log("hello");
```
Chrome에서 콘솔을 보려면 '보기'> '개발자'> '자바 스크립트 콘솔'을 선택합니다. 자주 사용하십시오!

# 변수

변수는 나중에 프로그램에서 사용할 수 있도록 메모리에 값을 저장합니다. 변수는 단일 프로그램 내에서 여러 번 사용할 수 있으며 프로그램 실행 중에 값을 쉽게 변경할 수 있습니다.

변수를 사용하는 주된 이유는 코드에서 반복하지 않기 위해서입니다. 같은 번호를 두 번 이상 입력하는 경우 코드를보다 일반화되고 업데이트하기 쉽도록 변수로 만드는 것을 고려하십시오.

## 데이터 유형

JavaScript는 "느슨하게 입력 된"또는 "동적 인"언어이므로 미리 변수 유형을 선언 할 필요가 없습니다. 유형은 프로그램이 처리되는 동안 자동으로 결정됩니다. Java와 같은 다른 언어는 엄격하게 입력되며 각 변수는 포함 할 데이터의 유형을 선언해야합니다. 형식을 선언 할 필요는 없지만 JavaScript에는 다른 데이터 형식이 있습니다.

### 번호

소수점이있는 숫자. 다른 언어에서는 이것을 보통 float이라고 부릅니다. 소수점의 유무와 상관없이 쓸 수 있으며, 프로세서는 부동 소수점 수로 해석합니다.

```javascript
var x = 5;
var y = 1.223;
var z = -300;
```

### 문자열

일련의 문자들은 작은 따옴표 나 큰 따옴표로 정의 할 수 있습니다.

```javascript
var x = 'hello';
var y = "maybe tomorrow";
```

문자열을 조작 할 수있는 여러 내장 JavaScript 속성 및 메서드가 있습니다. 가장 일반적으로 사용되는 몇 가지 항목을 모두 [여기] (http://www.w3schools.com/js/js_string_methods.asp)에서 볼 수 있습니다.
**길이**

문자열의 길이를 지정합니다.

```javascript
var str = "I like to eat pickles."
console.log(str.length); // 22
```

** indexOf (str) **

캐릭터 라인 내에서 지정된 텍스트가 최초로 나타나는 (위치의) 인덱스를 돌려줍니다. 검색 문자열을 찾을 수없는 경우 -1을 반환합니다.

```javascript
var str = "I like to eat apples.";
var pos = str.indexOf("eat");
console.log(pos); // 10
pos = str.indexOf("pears");
console.log(pos); // -1 
```

** substring (시작, 끝) **

문자열의 일부를 추출하여 추출한 부분을 새 문자열로 반환합니다. 이 메서드는 시작 매개 변수와 종료 매개 변수의 두 가지 매개 변수를 사용합니다.

```javascript
var str = "I like to eat apples.";
var newStr = str.substring(2, 6);
console.log(newStr); // "like"
```

** toLowerCase (), toUpperCase () **

이 함수는 문자열을 모두 대문자 또는 모두 소문자로 변환합니다.

```javascript
var str = "I like to eat apples.";
var lowerStr = str.toLowerCase();
console.log(lowerStr); // "i like to eat apples."
var upperStr = str.toUpperCase();
console.log(upperStr); // "I LIKE TO EAT APPLES."
```

### Boolean

"참"또는 "거짓"값. 부울 변수는 조건부 테스트 및 상태 추적에 자주 사용됩니다.

```javascript
var n = false;
var m = true;
```

### 개체

객체는 속성 모음으로 생각할 수 있습니다. 이러한 속성은 다른 개체를 포함하여 모든 유형의 값이 될 수 있으므로 복잡한 데이터 구조를 만들 수 있습니다. 배열은 특별한 유형의 객체입니다. 나중에 자세히 설명합니다.
* [배열 정보] (https://github.com/processing/p5.js/wiki/JavaScript-basics#arrays)
* [객체에 대한 자세한 내용] (https://github.com/processing/p5.js/wiki/JavaScript-basics#objects)

### null 및 undefined

값이 없는 변수의 값은 정의되지 않습니다. 값을 null로 설정하면 변수를 비울 수 있습니다.

```javascript
var cars;              // value is undefined
var person = null;     // value is null
```

## 대입

변수가 선언되면 변수에 값을 할당 한 다음 조작에 변수를 사용할 수 있습니다.

```javascript
var x = 5;
x = 5 + 5;
x = "cat";
var y = 5.5;
y = x;
```

# 연산자

### 대입
*`=`

수학
*`+`추가
*`-`빼기
*`*`곱셈
*`/`구분
* '%'나머지값얻기
*`++ '1을 더합니다
*`--`1을 뺍니다.

### 관계형
*`> =`보다 크거나 같음
*`<=`보다 작거나 같음
*`==`평등
*`! =`불평등
*`===`타입 체크와 동등
*`! ==`타입 검사와 비항 등

### 논리적
*`||`논리적 OR
*`&&`논리 AND
*`! '논리적 NOT

# 조건부

조건문을 사용하면 프로그램에서 관계형 또는 논리 (부울) 연산자를 사용하는 식의 결과를 기반으로 코드 블록을 실행할 수 있습니다.

**만약**

```javascript
var x = 1;
if (x> 0) {
  // 일부 코드를 실행합니다.
}
```

**다른 경우라면**

```javascript
var x = 1;
if (x> 0) {
  // 일부 코드를 실행합니다.
} else {
  // 다른 코드를 실행합니다.
}
```

** if, else if, else **

```javascript
var x = 1;
if (x> 5) {
  // 일부 코드를 실행합니다.
} else if (x <-5) {
  // 다른 코드를 실행합니다.
} else {
  // 다른 다른 코드를 실행합니다.
}
```

** 여러 조건 **
```javascript
var x = 1;
if (x> -5 && x <5) {
  // 일부 코드를 실행합니다!
}
```

```javascript
var x = "puddings";
if (x.length === 8 || x.indexOf ( "ding") === -1) {
  // 일부 코드를 실행합니다!
}
```
# 반복문

### While

조건부 (if / else) 문과 마찬가지로 while 루프는 부울 테스트를 사용합니다. 부울 테스트는 중괄호로 묶인 명령이 실행될 수 있도록 true로 평가되어야합니다. 차이점은 테스트 조건이 거짓이 될 때까지 명령이 계속 실행된다는 것입니다.

```javascript
var x = 0;
while (x <10) {
  console.log (x);
  x ++;
}
```

###

이것은 루프의 일반적인 사용 (변수 만들기, 값 확인 및 특정 양만큼 증가) 때문에 위의 작업을 훨씬 빠르게 수행 할 수있는 방법이 모두 한 단계에 있습니다. 변수 x를 만들고 0을 설정하고 x는 10보다 작 으면 다음을 수행하십시오. 마지막에 x를 1 씩 증가시킵니다.

```javascript
for (var x = 0; x <10; x ++) {
  console.log (x);
}
```

# 함수들

함수는 재사용 가능한 코드 블록입니다. 재사용 할 수 있으므로 여러 번 실행하면 유용합니다. 함수는 또한 코드를 구조화하고 구성하는 데 도움이됩니다.

함수를 만들려면 함수 이름 뒤에 함수 이름, 괄호 집합 및 중괄호 집합을 씁니다. 중괄호 안에는 함수가 실행될 때 실행될 코드가 있습니다.

```javascript
function doSomething () {
  // 여기에서 무엇인가 발생합니다.
}
doSomething (); // 함수를 호출합니다.
```

```javascript
function sayHello () {
  console.log ( "hello");
}
sayHello (); // 함수를 호출합니다.
```

```javascript
// with p5.js
function changeBackground () {
  background(random(255), random(255), random(255));
}
```

### 함수 매개 변수

함수는 인수 또는 매개 변수로 알려진 값을 입력으로 사용할 수도 있습니다. 이 경우 매개 변수 (값을 나타내는 이름)는 함수의 괄호 안에 쉼표로 구분하여 나열됩니다. 이 매개 변수는 프로그램의 실제 변수 이름이 아니며 함수의 범위로 제한된 변수입니다. 함수가 실행될 때 함수가 실행을 완료 할 때까지 전달 된 값이 함수에 정의 된 매개 변수에 임시로 지정됩니다.

```javascript
function sayHello(person) {
  console.log("hello "+person);
}
sayHello("jenny");
```

```javascript
function addNumbers (a, b) {
  var c = a + b;
  console.log (c);
}
addNumbers (3, -10);
```

```javascript
// with p5.js
function drawEllipse(x, y) {
  ellipse(x, y, 50, 50);
}
drawEllipse(mouseX, mouseY);
```

### 값 반환하기

위의 함수는 어떤 동작을 취하거나 프로그램의 상태를 변경하지만 값을 반환하지는 않습니다. 함수가 값을 리턴하게하려면, 함수의 마지막 행으로 리턴 할 값이있는`return`으로 시작하는 행을 포함 시키십시오.

```javascript
function addNumbers(a, b) {
  var c = a + b;
  return c;
}
var result = addNumbers(3, -10);
console.log(result); // -7
```

```javascript
var name = "jenny";
function makeSuper(person) {
  return "super "+person;
}
var name = makeSuper(name);
console.log(name); // "super jenny"
```
```javascript
// p5.js에는 다음과 같은 내장 함수가 있습니다.
var x = random(100);
console.log (x);

// p5.js 함수를 사용하여 직접 작성할 수도 있습니다.
function addJitter(x) {
  var y = x + random (-1, 1); // +1 또는 -1이 더해집니다.
  y를 반환;
}
var result = addJitter (10);
console.log (result); // 10.3 또는 9.8 or ...
```


# 변수 범위

함수 내에서 선언 한 변수는 해당 함수에 대해 로컬입니다. 함수 외부에서 선언 된 변수는 "전역 변수"라고하며 프로그램의 어느 곳에서나 액세스 할 수 있습니다.

내가 blah와 blah라는 함수를 가지고 있다면 "counter"라는 변수를 선언합니다. 함수 외부의 카운터를 참조 할 수 없습니다. 함수 외부에서 카운터의 값을 사용하려는 경우 함수 외부에서 카운터를 선언하거나 값을 반환해야합니다.

```javascript
var xGlobal = "global";
	
function globalLocalTest() {
  var xLocal = "local";
  console.log("inside function global: " + xGlobal);
  console.log("inside function local: " + xLocal);		
}
	
globalLocalTest();
	
console.log("outside function global: " + xGlobal);
console.log("outside function local: " + xLocal);
```

### 경고

기존 전역 변수를 다시 초기화하는 것에주의하십시오. 오류는 보이지 않지만 혼란 스러울 수 있습니다.

```javascript
var a = 10;
function doStuff () {
  var a = "cats"; // 오류는 안 나지만 하지 않는게 맞습니다.
  console.log (a);
}
console.log (a);
```

# 배열

배열은 여러 객체 또는 값을 하나의 변수에 저장하는 데 사용됩니다. 배열을 만들려면 대괄호를 사용하고 쉼표로 구분하여 여러 항목을 배치하십시오.

```javascript
var arr = []; // 빈 배열
var fruits = [ "apple", "dragonfruit", "banana", "starfruit"];
var age = [10, 21, 89, 3, 68];

var misc = ["pumpkin", 10.4, "dog", false, -1];
// 배열은 다른 데이터 유형의 항목을 가질 수 있습니다.

var more_misc = [ "dustpan", "k", fruits, misc];
// 배열은 다른 배열을 포함 할 수 있습니다.
```

배열의 항목을 인덱스별로 배치하거나 액세스 할 수 있습니다. 배열의 첫 번째 항목에는 인덱스 0이 있습니다.

```javascript
var arr = [];
arr[0] = "moss";
arr[1] = "sludge";
arr[2] = "mold";
console.log(arr); // ["moss", "sludge", "mold"]
console.log(arr[1]); // "sludge"
```
for 루프를 사용하여 배열을 반복 할 수 있습니다.

```javascript
var arr = ["mushrooms", "cheerios", "sparkling water"];
for (var i=0; i<3; i++) {
  arr[i] = "I love "+arr[i];
}
console.log(arr); 
// ["I love mushrooms","I love cheerios", "I love sparking water"]
```

문자열과 마찬가지로 배열에는 몇 가지 내장 된 편리한 속성과 메서드가 있습니다. [MDN 배열 참조] (https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array#Methods)에서이 모든 것을 볼 수 있습니다. 일반적인 것들 중 몇 가지가 있습니다.

**길이**

배열의 길이 (항목 수)를 지정합니다. 이것은 배열을 반복 할 때 유용 할 수 있습니다.

```javascript
var arr = [3, 5, 19];
for (var i = 0; i <arr.length; i ++) {
  arr [i] * = 2;
}
console.log (arr.length); // 3
console.log (arr); // [6, 10, 38]
```

**푸시()**

새 요소를 배열의 끝에 추가하여 배열의 길이를 1 씩 늘립니다.

```javascript
var arr = [30, 10, 0];
arr.push (true);
console.log (arr.length); // 4
console.log (arr); // [30, 10, 0, true]
```

** indexOf (elt) **

지정된 요소의 인덱스를 반환하거나, 발견되지 않으면 -1을 반환합니다.

```javascript
var array = [2, 5, 9];
var index = array.indexOf (2); // 0
index = array.indexOf (7); // -1
index = array.indexOf (9, 2); // 2
index = array.indexOf (2, -1); // -1
index = array.indexOf (2, -3); // 0
```

# 사물

JavaScript에는 Java 또는 C ++과 같은 "클래스"문이 없으며 함수를 클래스로 사용하기 만합니다. 클래스 정의는 함수 정의만큼 쉽습니다.

```javascript
function Cat () {

}
```

위의 코드는 Cat 객체에 대한 생성자 함수를 만듭니다. 속성이나 메서드가없는 매우 간단한 개체입니다.
## 새 인스턴스 만들기

생성자를 사용하여 객체의 새 인스턴스를 만들려면 "new"다음에 클래스 이름과 괄호 집합을 작성합니다.

```javascript
var cat0 = new Cat();
```

이 객체를 콘솔에 기록하면 빈 중괄호 세트가 출력된다는 것을 알 수 있습니다.

```javascript
console.log(cat0); // Cat {}
```

 이것이 정말로이 모든 대상이며, 다음과 같이 쓰면 똑같은 것을 만들 수 있습니다 :

```javascript
var cat0 = {};
```

그러나 생성자 함수를 만드는 것은 특히 객체의 속성이나 메서드를 설정 한 경우 객체의 인스턴스를 두 개 이상 만들 때 유용합니다.

```javascript
var cat0 = {};
var cat1 = {};
var cat2 = {};
```

## 속성 추가하기

속성은 객체 내의 변수입니다. 그들은`this.propertyName = propertyValue; '형식으로 라인을 포함함으로써 생성자에서 설정 될 수 있습니다. 객체 생성자 함수 내에서 생성되는 새 인스턴스를 항상 참조하는 특수 변수 "this"가 있습니다. 따라서 함수가`this.propertyName = propertyValue; '를 포함 할 때 인스턴스화시 모든 새로운 인스턴스에 주어진 속성과 값이 자동으로 할당된다는 것을 의미합니다.

```javascript
function Cat() {
  this.name = "Margot";
  this.age = 8;
  this.color = "Black";
}
```

Cat 객체를 생성하고 로그하는 경우, 빈 인스턴스 대신에 새로운 인스턴스가 속성을 갖게됩니다.

```javascript
var cat0 = new Cat();
console.log(cat0); // Cat {name: "Margot", age: 8, color: "Black"}
}
```

`.propertyName`을 사용하여 이러한 속성에 직접 액세스하고 수정할 수 있습니다.

```javascript
console.log(cat0.name); // "마고"
cat0.name = "Sam"; // 이름을 Sam으로 변경합니다.
console.log(cat0.name);  // "Sam"

cat0.age ++; // 연령을 1 씩 증가시킵니다.
console.log (cat0.age); // 9

console.log (cat0.color); // "Black"
```

## 메소드 추가하기

속성은 객체 내의 변수와 비슷하지만 메서드는 객체 내의 함수와 같습니다. 그들은 동일한 방식으로 설정되고 접근됩니다.
```javascript
function Cat () {
  // 몇 가지 속성을 설정하십시오.
  this.name = "Margot";
  this.age = 8;
  this.color = "Black";

  // 몇 가지 메소드를 설정한다.
  this.greet = function () {
    console.log ( "Hello, I'm " + this.name);
  }
```

위의 생성자 함수는 Cat의 일부 속성을 설정 한 다음 "greet"메서드를 하나 추가합니다. 이 줄은 일종의 함수 정의처럼 보이지만 약간 다른 형식입니다. 정상적인 함수를 사용하면 다음과 같이 사용할 수 있습니다.

```javascript
function doSomething () {
  console.log ( "저는 뭔가하고 있습니다!");
}
```

그러나 위의 함수가 다음과 같이 다시 작성 될 수 있다는 것을 아는 것이 중요합니다.

```javascript
var doSomething = function () {
  console.log ( "저는 뭔가하고 있습니다!");
};
```

이 두 정의는 동일하며, 다르게 작성되었습니다. 두 경우 모두 함수가 정의되고 사용자가 선택한 변수 이름에 할당된다는 것입니다. JS에서 변수는 문자열, 숫자, 부울 등 어떤 것도 될 수 있지만 함수가 될 수 있음을 기억하십시오.

첫 번째 경우에는이 변수 이름이 function이라는 단어 다음에 붙어 있습니다. 두 번째 경우에는 변수가 먼저 명시 적으로 명시된 다음 함수가 할당됩니다. 그것들은 똑같은 것을 의미하므로 두 형식을 모두 보는데 익숙해 져야합니다.

메서드 선언으로 되돌아 가면 더 익숙해지기 시작합니다. 방금 본 새로운 함수 정의 형식과 매우 유사하지만`var functionName =`은`this.functionName =`으로 대체됩니다. 이는 속성과 마찬가지로 'this'를 사용하여 메서드가 생성되는 개체에 속한다고 말하기 때문입니다.

```javascript
this.greet = function () {
  console.log ("Hello, I'm " + this.name);
}
```

인스턴스의이 메서드를 호출하면 속성에 액세스하는 것과 비슷합니다.

```javascript
var cat0 = new Cat();
cat0.greet (); // "안녕하세요, 마고입니다."

cat0.name = "Sam";
cat0.greet (); // "안녕하세요, 샘입니다.";
```

## 매개 변수 사용하기

생성자 함수에 매개 변수를 전달할 수도 있습니다. 매개 변수는 모든 함수에 전달됩니다. 인수는 쉼표로 구분 된 생성자 함수의 괄호 안에 나열됩니다.

```javascript 
function Cat(name, age) {
  this.name = name;
  this.age = age;
  this.color = "Black";

  this.greet = function() {
    console.log("Hello, I'm " + this.name);
  }
}

var cat0 = new Cat("Joanie", 10);
var cat1 = new Cat("Jay", 2);

cat0.greet(); // "Hello, I'm Joanie"
cat1.greet(); // "Hello, I'm Jay"
```
# 코드 형식 지정

### 주석(Comment)

코드에 주석을 추가하여 일을 기억하고 일이 잘못 될 때 디버깅하는 것이 좋습니다. 주석 달기는 코드 덩어리를 신속하게 제거하거나 추가하는 데 유용 할 수 있습니다 (청크를 삭제하는 것보다 안전합니다). JavaScript의 주석은 Java 또는 C의 주석과 유사합니다.

```javascript
  // 한 줄 주석
```
```javascript
  / *
    여러
    줄
    주석
  * /
```

### 들여 쓰기

중괄호를 도입 할 때마다 내부의 모든 것을 들여 쓰기해야합니다. 두 개의 공백이나 네 개를 사용할 수 있지만 일관성을 유지하십시오. 이렇게하면 나중에 코드를 이해하는 데 도움이됩니다.

```javascript
function doStuff (x) {
  if (x> 0) {
    console.log ( "x는 0보다 큽니다");
  } else {
    console.log ( "x는 0보다 크지 않습니다");
  }
}
```

### 세미콜론

코드 문은 일반적으로 세미콜론으로 끝납니다.

```javascript
var x = 10;
```

그러나 JavaScript에서는 세미콜론이 선택 사항이라고 들었을 수 있습니다. 이것은 사실입니다. 자세한 내용은 [here] (http://www.codecademy.com/blog/78-your-guide-to-semicolons-in-javascript)에서 읽을 수 있지만 일반적으로 혼동을 피하기 위해 세미콜론을 사용하는 것이 좋습니다.