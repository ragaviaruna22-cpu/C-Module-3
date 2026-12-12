# # Fibonacci Series Generator

## 🧠 Aim

To write a program to generate the Fibonacci series for `n` numbers using a function that:
- Has no return type.
- Takes no arguments.

## 📋 Algorithm

1. Define a function `fib()` that calculates the Fibonacci series.
2. Inside `fib()`:
   - Read input value `n` from the user.
   - Initialize two variables: `a = 0`, `b = 1`.
   - Print the first two Fibonacci numbers: `a` and `b`.
   - Use a loop to generate and print the next `n-2` Fibonacci numbers.
3. In the `main()` function:
   - Call the `fib()` function.
   - Return 0 to indicate successful program termination.

## 🧾Program
```python
#include <stdio.h>

void fib() {
    int n, a = 0, b = 1, next, i;

    printf("Enter the number of terms: ");
    scanf("%d", &n);

    if (n <= 0) {
        printf("Please enter a positive integer.\n");
        return;
    }

    if (n == 1) {
        printf("Fibonacci series: %d\n", a);
        return;
    }

    printf("Fibonacci series: %d %d", a, b);

    for (i = 3; i <= n; i++) {
        next = a + b;
        printf(" %d", next);
        a = b;
        b = next;
    }

    printf("\n");
}

int main() {
    fib();
    return 0;
}
```

## Sample Output
```text
Enter the number of terms: 7
Fibonacci series: 0 1 1 2 3 5 8
```
## Result
The C program successfully generates the Fibonacci series for n terms using the fib() function with no return type and no arguments.
