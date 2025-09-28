# Finance Calculator

This is a Python program that allows the user to:

- **Calculate the amount of interest earned on an investment**  
  (with a choice between *simple* or *compound* interest), or  
- **Calculate the monthly repayment amount on a bond (home loan)**.  

It is designed to take user input, validate it, and provide clear financial calculations with easy-to-understand results.

---

## Features

- User-friendly interface with input prompts and error handling.
- Supports **two financial calculations**:
  - **Investment Calculator**:
    - Choose between *simple* or *compound* interest.
    - Calculates the final amount after a given number of years.
  - **Bond Calculator**:
    - Calculates the fixed monthly repayment for a home loan.
- Input validation to ensure the program only accepts valid numbers and choices.
- Outputs results rounded to **2 decimal places** for readability.

---

## How It Works

1. The user is greeted and asked to choose between:
   - `investment` → Calculate investment interest.
   - `bond` → Calculate home loan repayments.

2. Depending on the choice:
   - **Investment**:
     - Enter deposit amount, interest rate, time period (years).
     - Choose between *simple* or *compound* interest.
     - Program calculates and displays the final amount.
   - **Bond**:
     - Enter the property value, annual interest rate, and repayment period (months).
     - Program calculates and displays the fixed monthly repayment.

---

## Formulae Used

- **Simple Interest**:  
  \[
  A = P \times (1 + r \times t)
  \]  
- **Compound Interest**:  
  \[
  A = P \times (1 + r)^t
  \]  
- **Bond Repayment**:  
  \[
  \text{Repayment} = \frac{i \times P}{1 - (1 + i)^{-n}}
  \]  

Where:
- \( A \) = Final amount after interest  
- \( P \) = Principal (initial amount)  
- \( r \) = Interest rate (as a decimal)  
- \( t \) = Time period in years  
- \( i \) = Monthly interest rate  
- \( n \) = Number of months  

---

## Requirements

- Python **3.7+**

No external libraries are required.

---

## How to Run

1. Clone the repository or download the `.py` file.
2. Open a terminal/command prompt in the project directory.
3. Run the script:

```bash
python finance_calculator.py
