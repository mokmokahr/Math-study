[← Number Theory](../number.md)

# Euclidean Algorithm

The Euclidean algorithm finds the greatest common divisor of two integers, **a** and **b**.

## Key idea

1. r = a%b (a>b)
2. The GCD of a and b is the same as GCD of b and r
3. r' = b%r
4. The GCD of b and r is the same as GCD of r and r'
5. Repeat until the remainder is zero. The last nonzero divisor is the GCD.

## Example

```
GCD(14, 18)
```

a = 18  
b = 14

18%14 = 4   
14%4 = 2  
4%2 = 0

The GCD of 14 and 18 is **2**

## Understanding of this algorithm
- This Algorithm's main idea is the concept 'GCD(a,b) = GCD(b,r)'

### Why?  

let G be GCD(a,b). Then a = Gx and b = Gy for some coprime integers x and y.

1. a = bq+r is represented as Gx = Gyq+r
2. r = Gx-Gyq = G(x-yq)
3. As we can see above, G is also a divisor of r
4. Moreover, x-yq and y are coprime (since x ad y are coprime)
5. Therefore, G is the GCD of b and r.


