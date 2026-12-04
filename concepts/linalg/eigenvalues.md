[← Linear Algebra](../linalg.md)

# What is Eigenvalues and Eigenvectors?

Eigen vector is a non-zero vector that a linear transformation maps to a scalar multiple of itself.

$$
A\mathbf v = \lambda\mathbf v
$$


This size called Eigen values.

## 1. How does a matrix transform a vector?

- Explore a simple matrix transformation with a diagram or example.

## 2. What are eigenvalues and eigenvectors?

- Explain the meaning of $A\mathbf v = \lambda\mathbf v$, where $\mathbf v \ne 0$.
- Describe how positive, negative, and zero eigenvalues affect a vector.

## 3. How do we find them?

- Find eigenvalues using $\det(A - \lambda I) = 0$.
- Find eigenvectors by solving $(A - \lambda I)\mathbf v = 0$ for each eigenvalue.
- Work through a small matrix by hand.

## 4. What is an eigenspace?

- Connect the eigenspace to $\ker(A - \lambda I)$.
- Explain why the eigenspace contains the zero vector, but an eigenvector must be nonzero.

## 5. How does this connect to diagonalization?

- Explore when eigenvectors form a basis.
- Explain $A = PDP^{-1}$ and why it simplifies computing powers of $A$.

## 6. Questions and worked examples

- Does a repeated eigenvalue always allow diagonalization?
- Can a real matrix have no real eigenvalues?
- Add worked examples and unresolved questions here.
