# Stencil Python — Cálculo Numérico

**Aluno:** Guilherme Bento Ramos · **RA:** `185226` · **UNIFESP SJC**

Guia de consulta rápida em Python para Cálculo Numérico, dividido em dois blocos: fundamentos da linguagem e bibliotecas numéricas, seguidos pelos snippets dos métodos da disciplina.

---

## Parte 1 — Python Base, `math`, `numpy` e `matplotlib`

### Bibliotecas e constantes

```python
import math
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import scipy.linalg as la
from scipy.interpolate import BarycentricInterpolator, CubicSpline, interp1d
```

### Tipos, operadores e f-strings

```python
# Aritméticos: +  -  *  /  // (div. int)  % (resto)  ** (potência)
# Lógicos / comparação: ==  !=  >  <  >=  <=  and  or  not
int(x); float(x); str(x); list(x)
float("inf"); float("nan"); None

v, t = 3.1415926, "raiz"
f"{v:.4f}"    # '3.1416' (4 casas decimais)
f"{v:.3e}"    # '3.142e+00' (notação científica)
f"{0.125:.2%}"# '12.50%' (percentual)
f"{t:<10}"    # alinhado à esquerda (10 chars)
```

### Funções, controle de fluxo e erros

```python
def f(x):
    return x**2 - 2

g = lambda x, a=1: x + a

if x > 0:
    ...
elif x == 0:
    ...
else:
    ...

for i in range(0, n, 1):
    ...
while err > tol:
    ...

try:
    q = a / b
except ZeroDivisionError:
    q = float("nan")
```

### Coleções e funções nativas

```python
lista = [1, 2, 3]; lista.append(4)
lista[1:-1:2]                  # slicing [início:fim:passo]
quad = [x**2 for x in range(5)]
tupla = (1, 2)
dic = {"k": 10}
for k, v in dic.items(): ...
conj = {1, 2, 3}; conj.add(4)

abs(x); round(x, 4); pow(x, y); len(lista); sum(lista)
min(a, b); max(a, b); sorted(lista)
for i, v in enumerate(lista): ...
for x, y in zip(xs, ys): ...
```

### Módulo `math`

```python
math.pi; math.e
math.sqrt(x); math.exp(x); math.log(x); math.log10(x)
math.sin(x); math.cos(x); math.tan(x)
math.floor(x); math.ceil(x); math.trunc(x); math.factorial(n)
math.isclose(a, b, rel_tol=1e-9, abs_tol=1e-12)
```

### `numpy`: arrays, matrizes e ponto flutuante

```python
a = np.array([1.0, 2.0, 3.0], dtype=np.float64)
x = np.linspace(0, 1, 101)     # 101 pontos em [0, 1]
r = np.arange(0, 10, 0.5)      # passo 0.5 (sem incluir 10)
Z = np.zeros((3, 3)); U = np.ones(5); I = np.eye(3)
B = A.copy()                   # evita alias de memória

A @ x; A.T                     # produto matricial e transposta
np.mean(x); np.std(x); np.sum(x); np.min(x); np.max(x); np.abs(x)
np.finfo(np.float64).eps       # ~2.22e-16 (float32: ~1.19e-7)
```

### `matplotlib` e `pandas`: gráficos e tabelas

```python
plt.figure(figsize=(8, 4))
plt.plot(x, y, label="f(x)")
plt.scatter(xi, yi, label="nós")
plt.semilogy(iters, erros, marker="o")  # ou plt.loglog(...)
plt.axhline(0.0, color="gray", lw=0.8)
plt.xlabel("x"); plt.ylabel("y"); plt.title("Título")
plt.legend(); plt.grid(True); plt.tight_layout(); plt.show()

# Tabelas rápidas com pandas
df = pd.DataFrame({"k": iters, "x": xs, "erro": erros})
print(df.to_string(index=False))
```

---

## Parte 2 — Snippets Rápidos de Cálculo Numérico

### Erros numéricos

```python
ea = abs(x - x_aprox)          # erro absoluto
er = ea / abs(x)               # erro relativo
ep = 100.0 * er                # erro percentual (%)
```

### Zeros de funções ($f(x) = 0$)

```python
# Bisseção (exige f(a) * f(b) < 0)
for _ in range(max_it):
    m = 0.5 * (a + b)
    if abs(f(m)) < tol or 0.5 * (b - a) < tol:
        break
    if f(a) * f(m) < 0:
        b = m
    else:
        a = m

# Ponto fixo: x = g(x)
for _ in range(max_it):
    xn = g(x)
    if abs(xn - x) < tol:
        x = xn; break
    x = xn

# Newton-Raphson (convergência quadrática local)
for _ in range(max_it):
    xn = x - f(x) / df(x)
    if abs(f(xn)) < tol or abs(xn - x) < tol:
        x = xn; break
    x = xn

# Secante (sem derivada analítica)
for _ in range(max_it):
    x2 = x1 - f(x1) * (x1 - x0) / (f(x1) - f(x0))
    if abs(f(x2)) < tol or abs(x2 - x1) < tol:
        x = x2; break
    x0, x1 = x1, x2
```

### Sistemas lineares ($A\mathbf{x} = \mathbf{b}$)

```python
# Métodos diretos e diagnóstico
x = np.linalg.solve(A, b)
res = np.linalg.norm(b - A @ x, np.inf)
cond = np.linalg.cond(A); det = np.linalg.det(A)
P, L, U = la.lu(A)             # decomposição PA = LU
L_chol = np.linalg.cholesky(A) # A simétrica definida positiva

# Gauss-Seidel (w=1.0) e SOR (0 < w < 2)
x = np.zeros(len(b), dtype=float)
for _ in range(max_it):
    x_old = x.copy()
    for i in range(len(b)):
        s = A[i, :i] @ x[:i] + A[i, i+1:] @ x_old[i+1:]
        x[i] = (1 - w) * x[i] + w * (b[i] - s) / A[i, i]
    if np.linalg.norm(x - x_old, np.inf) < tol:
        break
```

### Interpolação e splines

```python
# Ajuste/interpolação polinomial (grau = len(xi) - 1)
c = np.polyfit(xi, yi, len(xi) - 1)
yq = np.polyval(c, xq)

# Lagrange baricêntrico e splines (SciPy)
yq_lag = BarycentricInterpolator(xi, yi)(xq)
yq_lin = interp1d(xi, yi, kind="linear")(xq)
yq_cub = CubicSpline(xi, yi, bc_type="natural")(xq)
```

### Integração numérica (malha uniforme $h = (b - a) / n$)

```python
x = np.linspace(a, b, n + 1); y = f(x); h = (b - a) / n

# Ponto médio (n subintervalos)
xm = 0.5 * (x[:-1] + x[1:])
I_pm = h * f(xm).sum()

# Trapézios composta (ou np.trapezoid(y, x) / np.trapz)
I_tr = h * (0.5 * y[0] + y[1:-1].sum() + 0.5 * y[-1])

# Simpson 1/3 composta (exige n par)
I_sp = (h / 3.0) * (y[0] + 4 * y[1:-1:2].sum() + 2 * y[2:-2:2].sum() + y[-1])
```
