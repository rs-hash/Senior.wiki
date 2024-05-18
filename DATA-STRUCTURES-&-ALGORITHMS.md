## BIG O
how runtime of an algorithm grows when input grows

* linear - O(n)
* quadratic - O(n^2)
* constant - O(1)

# SORTING

### Default - JS sorting

sorts alphabets
```jsx
I/p : ['Z', 'D', 'Q', 'I', 'P']
O/p : ['D', 'I', 'P', 'Q', 'Z']

```

doesnt sort number ( sorted according to Unicode value)
```jsx
I/p : [55, 8, 92, 11, 5]
O/p : [11, 5, 55, 8, 92]
```

```jsx
if a - b = negative value, a comes first,  b comes next
if a - b = positive value, b comes first, then a


arr.sort((a,b) => a-b) // [5, 8, 11, 55, 92]
arr.sort((a,b) => b-a) // [92, 55, 11, 8, 5]

const students = [
  { name: "Alex", grade: 15 },
  { name: "Devlin", grade: 15 },
  { name: "Eagle", grade: 13 },
  { name: "Sam", grade: 14 },
];

students.sort((firstItem, secondItem) => firstItem.grade - secondItem.grade);

Output: 

[
  { name: "Eagle", grade: 13 },
  { name: "Sam", grade: 14 },
  { name: "Alex", grade: 15 }, // original maintained for similar grade (stable sorting)
  { name: "Devlin", grade: 15 }, // original maintained for similar grade (stable sorting)
]; 
```
## Less efficient - Bubble, Insertion, Selection

### 1. Bubble - largest value bubbles to the top in first iteration ( compare item & swap )
```jsx
// Optimized BubbleSort with noSwaps
function bubbleSort(arr){
  var noSwaps;
  for(var i = arr.length; i > 0; i--){
    noSwaps = true;
    for(var j = 0; j < i - 1; j++){
      if(arr[j] > arr[j+1]){
        var temp = arr[j];
        arr[j] = arr[j+1];
        arr[j+1] = temp;
        noSwaps = false;         
      }
    }
    if(noSwaps) break;
  }
  return arr;
}

bubbleSort([8,1,2,3,4,5,6,7]);

```
### 2. Insertion- small value in sorted position  ( swap smallest element to the beginning )
```jsx
// Optimized BubbleSort with noSwaps
function bubbleSort(arr){
  var noSwaps;
  for(var i = arr.length; i > 0; i--){
    noSwaps = true;
    for(var j = 0; j < i - 1; j++){
      if(arr[j] > arr[j+1]){
        var temp = arr[j];
        arr[j] = arr[j+1];
        arr[j+1] = temp;
        noSwaps = false;         
      }
    }
    if(noSwaps) break;
  }
  return arr;
}

bubbleSort([8,1,2,3,4,5,6,7]);

```

