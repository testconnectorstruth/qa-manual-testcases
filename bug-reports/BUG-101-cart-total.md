# BUG-101: Cart total not updating on quantity change

**Severity:** Major  **Env:** staging  **Browser:** Chrome 121

## Steps
1. Add item to cart
2. Change quantity from 1 to 3
3. Observe cart total

**Expected:** Total reflects 3x unit price
**Actual:** Total stays at 1x unit price until page refresh

**Status:** Fixed (verified in build 2.3.1)
