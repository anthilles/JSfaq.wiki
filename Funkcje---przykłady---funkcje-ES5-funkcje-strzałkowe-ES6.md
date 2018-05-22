### Funkcja Anonimowa ###
nie posiada nazwy. Wywołujemy ją za pomocą IFF (immediately invoked function), wywołujemy ją odrazu przy deklaracji używając na końcu ();

```javascript
(function () {
    console.log('test');
}());
```

### () => (nazwy) ###
```javascript
//dawniej 
function regular () {
    console.log('test');
}
//wywołanie
regular()


//ES6
//aby nadać funkcji strzałkowej nazwę należy przyporządkować ją do zmiennej podczas gdy w dawnych składniach function nie było to wymagane.

let arrow = () =>{
    console.log('test');
}
//wywołanie
arrow()
```

### funkcje z argumentami ###
Argument "a" jest dowolną wartością, którą "wstrzykniemy" do funkcji a ta będzie wykonywała na niej jakieś operacje

```javascript
let val

let multi = function(a) {
    return val=a*2 //return oznacza, że funkcja ma coś zwrócić poza swój zakres, w ty, wypadku do val.
}
//wywołanie funkcji z argumentem a=3
console.log(mutli(3)); //6
console.log(val); //6
```
drugi przykład
```javascript
let el = document.getElementById('element');

let cssMod = function (object) {
    object.style.width = '100px';
}

cssMod(el);
//w tym wypadku przypisujemy dowolny element do zmiennej "el" a następnie wywołujemy funkcję "cssMod" która
//domyślnie zmodyfikuje każdy element DOM przypisany jako argument.
```

***funkcje i () ==> przykłady z argumentami***

**Funkcje (ES5) **
jeden argument
```javascript
let regular = function(a){
    return a/2;
}
//wywołanie
console.log(regular(10));
```
z dwoma argumentami
```javascript
let regular = function(a,b){
    return a*b;
}
//wywołanie
console.log(regular(5,4);
```
**Funkcje strzałkowe (ES6)**
jeden argument
```javascript
let regular = a => a/2;
}
//wywołanie
console.log(regular(2));
```
dwa argumenty
```javascript
let regular = (a,b) => a*b;
//wywołanie
console.log(regular(2,3));
```

***Funkcja jako konstruktor***
**funkcja strzałkowa nie może być użyta jako konstruktor!**
Konstruktor jest to funkcja która nadaje strukturę danych na podstawie której można stworzyć np.obiekt
```javascript
let First = function(word1){ //funkcja będąca konstruktorem
    this.firstPar = word1; //określamy strukturę danych
};
let phrase = new First('testowe zdanie'); //tworzymy nowy obiekt
console.log(phrase.firstPar); // wyświetlamy właściwość obiektu - "testowe zdanie"
```
1. funkcja First przechowuje strukturę obiektu
2. this.firstPar - używamy kontekst firstPar, czyli tworzymy właściwość firstPar a pod jej wartość wstawiamy argument word1
3. Tworzymy obiekt phrase (używając słowa "new" i definiujemy argument dla konstruktora First
4. wywołujemy właściwość firstPar dla obiektu phrase który ma właściwość argumentu word1

***Tworzenie prototypów***
Czym są prototypy? Są to oddzielne funkcje, metody, które mogą operować na obiekcie stworzonym za pomocą konstruktora. Wykonujemy funkcję przy użyciu obiektu.
*funkcje strzałkowe nie nadają się do tworzenia prototypów*

```javascript
let First = function(word1){
    this.firstPar = word1;
};

let phrase = new First('Bedekodzic to '); // Tworzymy konstruktor i obiekt

First.prototype.second = function(word2) { // tworzę prototyp posiadający argument
  return this.firstPar + word2; // funkcja doda nowy argument do kontekstu konstruktora
};

console.log(phrase.second('fajny blog!')); // Wywołuje prototyp - ‘Bedekodzic to fajny blog!’
```
