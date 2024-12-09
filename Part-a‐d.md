### part a
**Functional Description** <br>
The average function computes the average of the first 'k' elements in an interger array list. If k is larger than the array length it computes the average of all elements in the array. If the array is empty or k is zero, it returns zero.

### part b
**Functional Test Cases** <br>
| k value | list | Expected output |
| ------------- | ------------- | ------------- |
| 3 | {1, 2, 3, 4} | (1 + 2 + 3) / 3 = 2 |
| 5 | {1, 2, 3} | (1 + 2 + 3) / 3 = 2 |
| 0 | {1, 2, 3} | 0 |
| 3 | {} | 0 |
| 2 | {-1, -2, -3} | (-1 + -2) / 2 = -1 |

### part c
**Partition test cases:** <br>
**partition 1:** k is less than the array length <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Ex: k = 2, list = {4,5,6} output = (4+5) / 2 = 4 <br>
**partition 2:** k is greater than or equal to the array length <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Ex: k = 4, list = {7,8,9} output = (7+8+9) / 3 = 8 <br>
**partition 3:** empty array <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Ex: k = 1, list = {} output = 0 <br>
**partition 4:** k is zero <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Ex: k = 0, list = {4,5,6} output = 0 <br>


### part d
**Boundary Value Test Cases:** <br>