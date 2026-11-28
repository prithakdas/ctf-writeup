# Candy Shop Overflow

## 1. Challenge Overview

| Field | Details |
|---|---|
| Platform / Lab | L3m0nCTF beginner challenge lab |
| Category | Misc — Integer Overflow |
| Difficulty | Not stated by the challenge |
| Points |  Not available in the conversation |
| Author | Not available in the conversation |

## 2. Challenge Description

The challenge presents a candy shop with a wallet balance and a menu. The objective is to obtain the **Golden Flag Bar**, whose listed price is far higher than the initial wallet balance.

The hosted lab displayed an initial wallet balance of **2,146,967,396 coins** during the successful run and accepted a quantity of **2,148** Golden Flag Bars after the price calculation overflowed.

## 3. Objectives

- Inspect how the application calculates the purchase total.
- Identify the integer-width mismatch in the arithmetic.
- Supply a quantity that causes the signed 32-bit product to wrap to a negative value.
- Complete the purchase and retrieve the challenge flag.

## 4. Tools and Technologies Used

- L3m0nCTF hosted challenge interface
- C source-code review
- Signed 32-bit integer arithmetic

No external exploitation framework or network-scanning tool was needed for the demonstrated solution.

## 5. Initial Enumeration and Analysis

The supplied challenge logic included a menu entry for the Golden Flag Bar priced at **1,000,000** coins. The relevant calculation was:

```c
int total = menu[choice - 1].price * qty;
if (total > wallet) {
    // insufficient funds
}
wallet -= total;
if (choice == 4) {
    // print the flag
}
```

The important detail is that `total` is an `int`. On the challenge's 32-bit signed integer calculation, multiplication can overflow before the affordability comparison is made.

## 6. Step-by-Step Exploitation / Solution

### Step 1 — Select the Golden Flag Bar

The Golden Flag Bar was menu choice **4**, with a unit price of **1,000,000** coins.

### Step 2 — Use a quantity that overflows the product

The successful hosted-lab input was:

```text
Choice: 4
Quantity: 2148
```

The multiplication is:

```text
1,000,000 * 2,148 = 2,148,000,000
```

That mathematical result is larger than the maximum signed 32-bit integer value (2,147,483,647). In the challenge's 32-bit signed arithmetic, it wrapped to:

```text
-2,146,967,296
```

### Step 3 — Pass the affordability check

The program checks:

```c
if (total > wallet)
```

Because `total` became negative, the comparison did not reject the purchase. Subtracting the negative total increased the wallet instead of decreasing it.

The hosted lab showed the resulting wallet balance as:

```text
2,146,967,396
```

### Step 4 — Retrieve the flag

The purchase path for menu choice 4 reached the flag-printing branch. The hosted challenge displayed the flag recorded below.

## 7. Commands and Payloads

The successful interaction was performed through the hosted challenge interface, not through a local command-line exploit. The confirmed input values were:

```text
Menu choice: 4
Quantity:    2148
```

The equivalent arithmetic demonstration is:

```text
1,000,000 * 2148 = 2,148,000,000
32-bit signed result = -2,146,967,296
```

No additional shell command or standalone exploit script is documented here because none was present in the confirmed solution transcript.

## 8. Technical Explanation

This is an **integer overflow leading to an incorrect business-logic decision**.

A signed 32-bit integer can represent values from -2,147,483,648 through 2,147,483,647. The intended product, 2,148,000,000, is outside that range. The challenge's multiplication therefore produced a negative result in its 32-bit arithmetic model.

The application then trusted the overflowed value in its affordability check. Since a negative total is not greater than the wallet balance, the insufficient-funds branch was bypassed. The later subtraction, `wallet -= total`, increased the wallet because subtracting a negative number is equivalent to addition.

The root issue is not the menu selection itself: it is performing value-sensitive arithmetic in a type/range that cannot safely represent the product and then using the potentially overflowed result for authorization/business logic.

## 9. Important Findings and Lessons Learned

- Validate quantities against business limits before performing the multiplication.
- Use checked arithmetic or a sufficiently wide type for intermediate calculations.
- Check for overflow before comparing a calculated total with an account balance.
- Reject negative quantities and totals where they are not meaningful.
- Do not rely on a post-overflow comparison to enforce payment or authorization rules.

## 10. Final Flag

```text
L3m0n{ce9a10a23c2e29a7a001d321d177f668}
```

This is the flag shown by the hosted challenge after the successful purchase.

## 11. Conclusion

The challenge demonstrates how integer overflow can turn an unaffordable purchase into a negative total and bypass a naïve balance check. Reviewing the data types and the order of arithmetic and validation was sufficient to identify and exploit the flaw.

---

*Write-up based on the challenge source and successful hosted-lab output captured during the solve. Challenge points and author were not provided in the available session.*
