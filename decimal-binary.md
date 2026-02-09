## decimal number system

- base 10
- digits: 0 - 9
- each position is power of 10
  exmaple

```math
345 = 3 x 10^2 + 4 x 10^1 + 5 x 10^0 = 300 + 40 + 5
```

## binary number system

- base 2
- digits: 0 and 1
- each position is a power of 2 (right -> left):

```math
1011 = 1 x 2^3 + 0 x 2^2 + 1 x 2^1 + 1 x 2^0 = 8 + 0 + 2 + 1 = 11
```

## binary to decimal (formula)

```math
decimal = \sum(\text{bit } x \text{ } 2^{\text{ position}})
```

example :

```math
1001 = 1 x 2^3 + 0 x 2^2 + 0 x 2^1 + 1 x 2^0 = 8 + 0 + 0 + 1 = 9
```

## decimal to binary

- divide the number by 2
- write down the remainder (0 or 1)
- user the integer result for the next step
- stop when the result becomes 0
- read the remainders from bottom to top

example:

```
6 : 2 = 3 -> 0
3 : 2 = 1 -> 1
1 : 2 = 1 -> 1

110
```

```
7 : 2 = 3 -> 1
3 : 2 = 1 -> 1
1 : 2 = 1 -> 1

111
```

`
