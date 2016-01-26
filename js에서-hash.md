#### 보통 자바스크립트에서는 key/value 형태의 object가 내장되어있어서, 따로 hash라이브러리가 있다기 보다는 HashTable이라는 객체를 만들거나 HashTable이라는 함수를 직접 짜거나 등등으로 hash 알고리즘을 사용한다고 한다.

#### 아래 글은 '자바스크립트 프로그래밍 언어에 대한 연구'(http://steadypost.net/post/lecture/id/2/)에서 hash 관련 사용 부분만 데리고 온 글이다.

자바스크립트에는 해시테이블 (역주: name/value 형태의 데이터 구조)을 다루기 위한 아주 편리한 표기법이 있다.

    var myHashtable = {};

이 구문은 새로운 해시테이블을 만들고 그것을 새로운 지역변수에 할당한다. 자바스크립트는 데이터타입선언에 있어 느슨한 규칙을 따르기때문에 변수 선언시 데이터타입이름을 사용하지 않는다. 해시테이블의 요소들을 추가, 대체, 가져오기위하여 배열표기법을 사용하면 된다.
 
    myHashtable["name"] = "Carl Hollywood";
 
조금 더 편한 점표기법도 있다.
 
    myHashtable.city = "Anytown";
 
정확한 식별자형태의 문자열 상수를 표시할 경우는 점표기법을 사용하면 된다. 언어 정의상의 에러때문에 예약어는 점표기법을 사용할 수 없지만 이 경우 배열표기법을 사용하면 된다. 

자바스크립트의 해시테이블 표기법은 자바의 객체나 배열 표기법과 아주 비슷하다는 것을 알 수 있을 것이다.  조금 더 나아가서 자바스크립트에서는 객체와 해시테이블이 동일하다. 그래서 이렇게 쓸 수도 있다.
 
    var myHashtable = new Object();
 
결과는 위와 동일하다.
 
for 구문안에는 열거를 할 수 있는 기능이 내장되어 있다.
 
    for (var n in myHashtable) {
        if (myHashtable.hasOwnProperty(n)) {
            document.writeln("<p>" + n + ": " + myHashtable[n] + "</p>");
        }
    }
 
결과는 아래와 같을 것이다.
 
    <p>name: Carl Hollywood</p>
    <p>city: Anytown</p>
 
객체는 이름과 값으로 이루어진 짝들을 담고있는 참조 가능한 용기이다. 이름은 문자열 (또는 문자열로 전환되는 숫자같은 다른 요소들)이다. 값은 다른 객체를 포함하여 어떤 데이터타입도 될 수 있다. 객체는 보통 해시테이블로 구현되지만 해시함수나 다시 해싱하는 메소드같은 해시테이블 본연의 특징들은 모두 숨겨져있다. 

객체는 다른 객체안에 포함될 수 있고, 표현들은 내부 객체안으로 접근이 가능하다. 
 
    this.div = document.body.children[document.body.children.length - 1]; 


객체 간편표기법에서 객체는 중괄호({})안에 콤마(,)로 분리된 이름/값의 짝들의 집합으로 표현된다. 이름은 콜론 앞에 오는 식별자 또는 문자열이다. 언어 정의상의 에러때문에 예약어는 식별자형태로 사용될 수 없지만 문자열 형태로는 사용할 수 있다. 값은 문자열이나 어느 타입의 표현들일 수 있다.
 
    var myObject = {name: "Jack B. Nimble", 'goto': 'Jail', grade: 'A', level: 3};
 
    return {
        event: event,
        op: event.type,
        to: event.srcElement,
        x: event.clientX + document.body.scrollLeft,
        y: event.clientY + document.body.scrollTop};
     
    emptyObject = {};
 
자바스크립트의 객체 간편표기법은 JSON 데이터 교환 포맷의 기초가 된다.

할당을 통해 새로운 맴버를 객체에 언제나 추가할 수 있다.


    myObject.nickname = 'Jackie the Bee'; 


배열과 함수는 객체로 구현된다.


#### 간단한 샘플 프로그램 (챙's를 소개하는 간단한 해시 테이블을 만들어본다. 이때 키는 name/age/boyfriend로 한다.)
~~~
var changTable = {}; // var changTable = new Object(); 라고 해도 됨 
changTable["name"] = "changchang";  // changTable.name = "changchang"; 으로 해도 됨
changTable["age"] = 23;
changTable["boyfriend"] = "lee jong suck";

for(var n in changTable) {
        console.log(n + " : " + changTable[n]);
}
~~~~