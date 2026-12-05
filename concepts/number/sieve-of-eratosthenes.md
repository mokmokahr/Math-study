[← Number Theory](../number.md)

# Sieve Of Eratosthenes
Find all prime numbers between a and b more efficiently

## Key idea
Let consider the problem that needs to find all prime numbers between 1 to N

1. Remove 1
2. Find the prime number starting from 2
3. Hold selected prime number, and remove multiple of that prime number.  
4. Repeat this until root(N)

## Example

[1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16]

- We should find all prime numbers in above array.
1. Remove 1
    - [2,3,4,5,6,7,8,9,10,11,12,13,14,15,16]
2. Find the prime number starting from 2, remove multiple of it.
    - 2 -> multiple of 2: [4,6,8,10,12,14,16]
        - remove multiple of 2
        - [2,3,5,7,9,11,13,15]
    - 3 -> multiple of 3: [9,15]
        - remove multiple of 3
        - [2,3,5,7,11,13]

- We don't have to search 1 to end.  
- We can find this more efficiently by searching until just root of the max element.
 - If max number is 16 in this array, we don't have to search more than 4.
    - 5 -> multiple of 5: only 5
    - 7 -> multiple of 7: only 7
    - 11 -> multiple of 11: only 11
    - 13 -> multiple of 13: only 13

=> Prime numbers: [2,3,5,7,11,13]

