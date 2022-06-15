# AddTwoNumbers
초기에는 linkedList -> string으로 만든 후에, 더해주고 그다음에 return 하는 ListNode로 만들려고 했으나..
일을 세번 하게 되는거 같아서 더해준뒤 number-> string -> split("") -> array[] -> map( => +string) ...
더하면서 아예 node까지 생성하도록 변경했다.
# CyclicRotation
공책에 써가면서 계산해보니 length === K면 어차피 한바퀴 도는 것이고,
각 array의 index들의 순환을 계산해서 
```
let index = A.length - K;
if (i + index >= A.length) index -= A.length;
```
이런 식이 나오게 되었다