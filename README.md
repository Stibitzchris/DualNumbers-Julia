# DualNumbers-Julia

This project implements a **Dual Number arithmetic system** in Julia using Pluto.jl to compute **first- and second-order derivatives** via automatic differentiation.

---

## 📌 Objective

The objective is to:
- Design and implement a Dual Number system in Julia
- Implement core algebraic operations and elementary functions
- Compute first- and second-order derivatives using automatic differentiation

---

## 📘 Concept

A dual number is defined as:

D = a + bε, where ε² = 0. 

- `a` → value (primal)
- `b` → derivative (ε coefficient)

---

## ⚙️ Features

- Custom `Dual` type
- Operator overloading:
  - `+`, `-`, `*`, `/`, `^`
- Elementary functions:
  - `sin`, `cos`, `exp`, `sqrt`
- Automatic differentiation:
  - First derivative
  - Second derivative (nested dual numbers)

---

## 🚀 How to Run

### 1) Install Pluto
```julia
using Pkg

Pkg.add("Pluto")
```

### 2) Start Pluto
```julia
using Pluto

Pluto.run()
```
### 3) Open the notebook
In the Pluto web UI, open

Dualnumbers.jl.

---
## 📝 What's Implemented

### 1) Dual Number Type

```Julia
struct Dual{T}
    x::T
    δ::T 
end
```

### 2) Operator Overloading (Multiple Dispatch)
### Multiplication:

```Julia
Base.:*(m, a::Dual) = Dual(m * a.x, m * a.δ)
Base.:*(a::Dual, b::Dual) = Dual(a.x*b.x, a.δ*b.x + a.x*b.δ)
```
### Addition / Subtraction (Dual + Dual):
```Julia
Base.:+(a::Dual, b::Dual) = Dual(a.x + b.x, a.δ + b.δ)
Base.:-(a::Dual, b::Dual) = Dual(a.x - b.x, a.δ - b.δ)
```
### Division:
```Julia
Base.:/(a::Dual, b::Dual) = Dual(a.x / b.x, (b.x * a.δ - a.x * b.δ) / b.x^2)
```
### Integer power:
```Julia
Base.:^(a::Dual, n::Integer) = Dual(a.x^n, n * a.x^(n-1) * a.δ)
```
### 3) Elementary Functions

Implemented for dual numbers:

```Julia
Base.:sin(a::Dual) = Dual(sin(a.x), cos(a.x)*a.δ)
Base.:cos(a::Dual) = Dual(cos(a.x), -sin(a.x)*a.δ)
Base.:exp(a::Dual) = Dual(exp(a.x), exp(a.x)*a.δ)
Base.:sqrt(x::Dual) = Dual(sqrt(x.x), x.δ / (2 * sqrt(x.x)))
```

### 4) Automatic Differentiation (1st and 2nd derivatives)
### First derivative via dual input Dual(x, 1):
```Julia
function derivative(f, x::Number)
    y = f(Dual(x, one(x)))
    return y.δ
end
```
### Second derivative via nested dual numbers:
```Julia
function second_derivative(f, x::Number)
    x1 = Dual(x, one(x))
    x2 = Dual(x1, Dual(one(x), zero(x)))
    y = f(x2)
    return y.δ.δ
end
```

## 🏷️Example Usage
### Example 1: Test function f(x)
```Julia
f(x) = sin(x) * exp(x) + x^3 + sqrt(x)
```
```Julia
x0 = 1.2
```
```Julia
println("f'(x0)  =", derivative(f, x0))
println("f''(x0) =", second_derivative(f, x0))
```

### Example 2: Test function g(x)
```Julia
g(x) = sin(x)*exp(x) + x^2
```
```Julia
x1 = 1.2
```
```Julia
println("g'(x1)  =", derivative(g, x1))
println("g''(x1) =", second_derivative(g, x1))
```

## ✅ Output
```Julia
f'(x)  ≈ 9.0739

f''(x) ≈ 9.4159
```
```Julia
g'(x)  ≈ 6.6975

g''(x) ≈ 4.4061
```
