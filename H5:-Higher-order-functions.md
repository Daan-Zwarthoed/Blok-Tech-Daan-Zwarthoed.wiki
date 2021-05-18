## Hoofdstuk 5 Higher-order functions

Functies die opereren op andere functies heten high-order functions. Dit kan door functies te nemen als argumenten of ze te returnen
Dit is een voorbeeld die true terug geeft
function greaterThan(n){
  return m => m > n;
}
let greaterThan10 = greaterThan(10);
console.log(greaterThan10(11));

DIT TELT DE GETALLEN BIJ ELKAAR OP
function reduce(array, combine, start) {
  let current = start;
  for (let element of array) {
    current = combine(current, element);
  }
  return current;
}

[H13: Javascript and the browser](https://github.com/Daan-Zwarthoed/Blok-Tech-Daan-Zwarthoed/wiki/H13:-Javascript-and-the-browser)

console.log(reduce([1, 2, 3, 4], (a, b) => a + b, 0));
// → 10