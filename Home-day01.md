# Day 01
## Two Sum
arr 내부 숫자를 더해서 target과 같은 index array를 return하는 문제,
초반에 났던 버그가 [3,2,4] target==6 일때 [0,0]을 return 하는 버그가 나서 
```
if(index01 === index) return false;
```
라인을 추가했다.

## iterations
초반에 문제를 잘 못 이해해서, 이진수를 구하는건가 했는데 1과 1사이 0의 최대 length를 구하는것이였다.
**문제를 잘 읽자**
이진수를 구한 뒤, split("1")하면, 0번째와 마지막 index는 필요 없고 중간에 000..의 length를 구하면 된다고 생각했다.

### example:
* "10000".split("1") => ["", "0000"] => if (length===2) X
* "100001".split("1") => ["", "0000", ""] => arr[1].length
* "100001000".split("1") => ["", "0000", "000"] => arr[1].length
* "100001000".split("1") => ["", "0000", "000", ""] => arr[1 || 2].length
* => index[0], index[last] => X

***