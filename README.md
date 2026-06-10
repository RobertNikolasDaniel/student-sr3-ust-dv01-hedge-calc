# Student SR3–UST DV01 Hedge Calculator

## Overview

The Student SR3–UST DV01 Hedge Calculator is a simple fixed-income risk management tool designed to convert the interest-rate exposure of a U.S. Treasury futures position into an equivalent SR3 (Three-Month SOFR Futures) hedge.

The purpose of the calculator is not to model CTD selection, financing, repo, delivery optionality, or curve dynamics. Instead, it focuses on a single objective:

**Convert Treasury futures duration risk into an equivalent number of SR3 contracts using DV01.**

This provides a fast and intuitive way to estimate a local duration-neutral hedge between Treasury futures and SOFR futures.

---

## Inputs

### Treasury Futures Contracts

Number of Treasury futures contracts held.

Example:

```text
15
```

### Converted Duration

The Treasury future's converted modified duration.

This is typically:

```text
CTD Modified Duration ÷ Conversion Factor
```

Example:

```text
7.25
```

### Treasury Futures Notional

Contract notional value of the Treasury future.

Examples:

```text
ZT = $200,000
ZF = $100,000
ZN = $100,000
TN = $100,000
ZB = $100,000
UB = $100,000
```

### SR3 DV01 per Contract

DV01 of a single SR3 contract.

Typical approximation:

```text
$25 per basis point
```

---

## Outputs

### Treasury Futures DV01

DV01 of a single Treasury futures contract.

Represents the approximate dollar profit or loss resulting from a one basis point move in yields.

### Treasury Position DV01

Total DV01 exposure of the Treasury futures position.

This is the total rate risk that will be hedged using SR3 futures.

### Required SR3 Contracts

The exact number of SR3 contracts needed to offset the Treasury futures position's DV01 exposure.

### Rounded SR3 Contracts

The nearest whole-number hedge ratio.

This is generally the value used for execution.

---

## Formulas

### Treasury Futures DV01

```text
Treasury DV01
=
Converted Duration × Treasury Notional × 0.0001
```

### Treasury Position DV01

```text
Position DV01
=
Treasury DV01 × Treasury Contracts
```

### SR3 Hedge Ratio

```text
Required SR3 Contracts
=
Position DV01 ÷ SR3 DV01
```

---

## Example

Inputs:

```text
Treasury Contracts = 15

Converted Duration = 7.25

Treasury Notional = $100,000

SR3 DV01 = $25
```

Treasury Futures DV01:

```text
7.25 × 100,000 × 0.0001

= $72.50
```

Position DV01:

```text
72.50 × 15

= $1,087.50
```

Required SR3 Contracts:

```text
1,087.50 ÷ 25

= 43.50
```

Rounded Hedge:

```text
44 SR3 Contracts
```

---

## Logic

Treasury futures and SOFR futures both respond to changes in interest rates.

By expressing both contracts in terms of DV01, their risk can be compared using a common unit of measurement.

The calculator follows a straightforward workflow:

```text
Treasury Futures Position
        ↓
Convert Duration Risk Into DV01
        ↓
Calculate Total Position DV01
        ↓
Divide By SR3 DV01
        ↓
Obtain SR3 Hedge Ratio
```

This approach provides a fast and transparent method for estimating a duration-neutral hedge between Treasury futures and SR3 futures.

---

## Educational Purpose

This project was created as an educational fixed-income risk management tool for students interested in:

* Treasury futures
* SOFR futures
* Interest-rate risk
* DV01 analysis
* Hedge ratio construction
* Fixed-income relative value

The calculator intentionally prioritizes simplicity and speed over market microstructure details, making it useful for understanding the relationship between Treasury futures duration exposure and SOFR futures risk.
