# Recursion 

is a technique where a function calls itself to solve a problem. A recursive solution is break a big problem into smaller 
version of the same problem. 

## Two mandatory parts of recursion 
Every recursive function must have: 
- base case\ 
the condition where function stops calling itself. 
- recursive part\ 
the part where the function call itself with a smaller input. 

## simple example 
```javascript 

function sum(n) {
    if (n === 1) {
        return 1
    }

    return n + sum(n - 1)
}
```

## How recursion works 
Function calls (going down) 
```
sum(5) -> waits for sum(4)
sum(4) -> waits for sum(3)
sum(3) -> waits for sum(2)
sum(2) -> waits for sum(1)
sum(1) -> return 1
```
*no calculation happens yet*\
Returns (going up)
```
sum(2) = 2 + 1 = 3 
sum(3) = 3 + 3 = 6 
sum(4) = 4 + 6 = 10 
sum(5) = 5 + 10 = 15 
```

## Key concept 
recursion works in two phase: 
- *going down*: reach the base case 
- *going up*: combine result

## call stack visualization 
Each recursive call is stored in call stack 

```javascript
sum(5)
sum(4)
sum(3)
sum(2)
sum(1)
```
when `sum(1)` returns the stack start unwinding / going up phase



