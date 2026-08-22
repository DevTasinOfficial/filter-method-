# 🔎 JavaScript `filter()` Method Practice

## 📌 Description
This project demonstrates how to use the **`filter()` method** in JavaScript to create new arrays based on specific conditions.  
I practiced with three examples: numbers, ages, and words.

---

## 🧑‍💻 Examples

### 1️⃣ Even & Odd Numbers
```js
let numbers = [1,2,3,4,5,6,7];
let evenNums = numbers.filter(isEven);
let oddNums = numbers.filter(isOdd);

console.log(evenNums); // [2,4,6]
console.log(oddNums);  // [1,3,5,7]

function isEven(element){
    return element % 2 === 0;
};

function isOdd(element){
    return element % 2 !== 0;
};

2️⃣ Adults & Children (Age Filter)
 
const ages = [16,17,18,18,19,20,60];
const adults = ages.filter(isAdult);
const child = ages.filter(isChild);

console.log(adults); // [18,18,19,20,60]
console.log(child);  // [16,17]

function isAdult(element){
    return element >= 18;
};

function isChild(element){
    return element < 18;
};

3️⃣ Short & Long Words

const words = ['apple', 'orange', 'banana', 'kiwi', 'coconut'];
const shortWords = words.filter(getShortWords);
const longWords = words.filter(getLongWords);

console.log(shortWords); // ['apple','orange','banana','kiwi']
console.log(longWords);  // ['coconut']

function getShortWords(element){
    return element.length <= 6;
};

function getLongWords(element){
    return element.length >= 7;
};
