```
utxo:    x A y
sending: A
but:
  |x| < DUST
  |A| + |y| < DUST

one transaction:
  input:  z | x   A y | w   v
  output: z   x | A y   w | v

two transactions:
  input:  x A y | w   v
  output: x A y   w | v
  
  input:  v | x   A y w
  output: v   x | A y w

1. Do it in one transaction if two padding inputs are available.
   Do it in two transactions if two padding inputs are not available.
3. Refuse to do it even if two padding inputs are available.
```