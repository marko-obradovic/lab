# Least and Most Significant Bits

Think of an address as a sequence of binary digits (bits). The important thing is that **the position of a bit determines its significance (its value).**

Imagine you have an 8-bit address:

```
10110110
```

Each position represents a different power of 2:

| Bit position | 8   | 7   | 6   | 5   | 4   | 3   | 2   | 1   |
| ------------ | --- | --- | --- | --- | --- | --- | --- | --- |
| Value        | 128 | 64  | 32  | 16  | 8   | 4   | 2   | 1   |

- The **leftmost bit** has the highest possible value (128).
	- So it is the **Most Significant Bit (MSB)**.
- The **rightmost bit** has the lowest possible value (1).
	- So it is the **Least Significant Bit (LSB)**.

They're called significant because changing them has different effects on the numerical value of the binary number.

For example:

```
10000000 = 128
00000001 =   1
```

The leftmost bit has considerably more influence over the number's value.