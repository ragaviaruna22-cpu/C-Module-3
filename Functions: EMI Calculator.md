# Fuctions: EMI Calculator in C (Function Without Return Type With Arguments)

This repository contains a **C program** to calculate the **Equated Monthly Installment (EMI)** using a function that has **no return type but accepts arguments**.

## 🎯 Aim

To write a C program that calculates the EMI for a loan using a function **without return type and with arguments**.

## 📋 Algorithm

1. Start the program.
2. Read input values from the user:
   - Principal amount (`p`)
   - Rate of interest (`r`)
   - Loan duration in months (`t`)
3. Pass these values as arguments to a function.
4. Inside the function, calculate the EMI using the formula:
5. EMI = (p * r * pow(1 + r, t)) / (pow(1 + r, t) - 1)

 Note: Ensure the rate `r` is converted to a monthly rate (i.e., divide annual rate by 12 * 100).

5. Display the EMI result.
6. Stop the program.

## 🧾Program
```python
#include <stdio.h>
#include <math.h>

void calculateEMI(double p, double r, int t) {
    double monthlyRate = r / (12.0 * 100.0);
    double powerTerm = pow(1.0 + monthlyRate, t);
    double emi = (p * monthlyRate * powerTerm) / (powerTerm - 1.0);

    printf("Monthly EMI: %.2f\n", emi);
}

int main() {
    double p, r;
    int t;

    printf("Enter principal amount (p): ");
    scanf("%lf", &p);

    printf("Enter annual rate of interest in %% (r): ");
    scanf("%lf", &r);

    printf("Enter loan duration in months (t): ");
    scanf("%d", &t);

    calculateEMI(p, r, t);

    return 0;
}
```

## Sample Output
```text
Enter principal amount (p): 100000
Enter annual rate of interest in % (r): 12
Enter loan duration in months (t): 12
Monthly EMI: 8884.88
```
## Result
The C program successfully reads the principal amount, annual interest rate, and tenure in months, converts the interest rate to a monthly rate, and calculates the Equated Monthly Installment (EMI) using a function with no return type and arguments.
