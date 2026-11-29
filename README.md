# Models

Mathematical models written in Python by Isabella Borjas.

## Student Loan Repayment (`Student_Loan.ipynb`)

**Type:** Two-variable model

**Question:** How long would it take a borrower to pay off federal student loans under an income-based repayment (IBR) plan?

- **State:** Remaining student loan balance
- **Time step:** One month
- **Key parameters:** $40,467 initial balance, 6.52% annual interest, incomes of $30,000 / $50,000 / $80,000, 10% of discretionary income, 20-year forgiveness period
- **Result:** Borrowers take roughly 10 to 20 years to eliminate their debt, including forgiveness. The $80,000 borrower pays off the loan in about 9.8 years, while the lower-income borrowers rely on forgiveness at year 20.
- **Validation:** Compared against the Federal Student Aid Loan Simulator.

## Tennis Set Simulation (`Tennis.ipynb`)

**Type:** Monte Carlo simulation

**Question:** How do two tennis players' service-point winning probabilities (SPW) affect their chances of winning a set?

- Simulates full sets point by point using standard game, deuce, set, and tiebreak rules (based on the USTA "Friend at Court" handbook)
- Runs 100,000 trials per SPW combination and compares results in a grouped bar chart
- **Result:** The model is highly sensitive to SPW. A 5-point difference in SPW (0.60 vs 0.65) produced about a 34-point difference in set-winning probability.

## Running the notebooks

Requires Python 3 and `matplotlib`:

```
pip install matplotlib jupyter
jupyter notebook
```
