### part a
The average function computes the average of the first 'k' elements in an interger array list. If k is larger than the array length it computes the average of all elements in the array. If the array is empty or k is zero, it returns zero.

### part b

| k value | list | Expected output |
| ------------- | ------------- | ------------- |
| 3 | {1, 2, 3, 4} | (1 + 2 + 3) / 3 = 2 |
| 5 | {1, 2, 3} | (1 + 2 + 3) / 3 = 2 |
| 0 | {1, 2, 3} | 0 |
| 3 | {} | 0 |
| 2 | {-1, -2, -3} | (-1 + -2) / 2 = -1 |
