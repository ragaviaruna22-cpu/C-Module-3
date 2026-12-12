# Arrays: Replace Odd Elements with 'O' in an Array

This repository contains a **C program** that reads a one-dimensional array of integers and **replaces all odd elements with the character `'O'`** when displaying the output.

## 🧠 Aim

To write a C program that replaces all odd elements of an array with `'O'`.

## 📋 Algorithm

1. Declare integer variables: `i`, `n` and an array `a[100]`.
2. Read the value of `n` (number of elements in the array) from the user.
3. Read `n` integers into the array `a`.
4. Loop through each element of the array:
   - If the element is odd (`a[i] % 2 != 0`), print `'O'`.
   - Otherwise, print the element itself.
5. Print each result separated by a space.

## 🧾Program
```python
#include <stdio.h>

int main() {
    int i, n, a[100];

    printf("Enter the number of elements: ");
    scanf("%d", &n);

    printf("Enter %d integers:\n", n);
    for (i = 0; i < n; i++) {
        scanf("%d", &a[i]);
    }

    printf("Modified array elements:\n");
    for (i = 0; i < n; i++) {
        if (a[i] % 2 != 0) {
            printf("O ");
        } else {
            printf("%d ", a[i]);
        }
    }

    return 0;
}
```

## Sample Output
```text
Enter the number of elements: 5
Enter 5 integers:
10 15 22 33 40
Modified array elements:
10 O 22 O 40
```

## Result
The C program successfully reads n integers into the array a and prints 'O' in place of every odd element while keeping even elements unchanged.
