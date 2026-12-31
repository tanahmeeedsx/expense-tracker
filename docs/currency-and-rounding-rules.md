# Currency Precision and Rounding Rules

## Storage
Represent monetary values using integer minor units or a fixed-precision decimal type. Never use binary floating-point for financial calculations.

## Currency metadata
Associate each amount with an ISO currency code and the currency's supported minor-unit precision. Do not assume every currency has two decimal places.

## Rounding
Choose and document a rounding mode at each business boundary, such as tax calculation or settlement. Avoid repeated intermediate rounding.

## Tests
Cover fractional calculations, zero- and three-decimal currencies, negative adjustments, large values, and serialization. Ensure API and UI formatting does not change the stored amount.