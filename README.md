# Linear Regression DLL + SDK (C++, C-ABI)

A Windows x64 dynamic library for **linear regression** (least squares), packaged as an SDK with a written API contract, plus two client apps that consume a teammate's DLL (`AnomalyLib`) using **implicit** (import `.lib`) and **explicit** (`LoadLibrary` / `GetProcAddress`) linking.

> Study project (university course, team assignment — this repository is my part).

## API

```c
int linearRegression(const double* x, const double* y, int n, double* slope, double* intercept);
int predict(double slope, double intercept, double x, double* result);
int rSquared(const double* x, const double* y, int n, double slope, double intercept, double* r2);
int residuals(const double* x, const double* y, int n, double slope, double intercept, double* out);
const char* regressionVersion(void);
const char* regressionErrorMessage(int status);
```

## Design decisions

- **C-ABI** (`extern "C"`, `__cdecl`) — undecorated export names, usable from any language
- Only `int`, `double`, pointers and `const char*` cross the DLL boundary — no classes, STL types or exceptions
- Every function returns a **status code** (0 = OK, 1 null pointer, 2 invalid count, 3 NaN/Inf, 4 degenerate data, 5 overflow); outputs change only on success
- No global state — thread-safe; the library never allocates memory for the caller
- Versioned contract: 1.x keeps signatures and codes stable

## Example

```cpp
double x[] = {1, 2, 3, 4}, y[] = {3, 5, 7, 9};
double a = 0, b = 0;
if (linearRegression(x, y, 4, &a, &b) == REGRESSION_OK) {
    // a == 2, b == 1
}
```

## Structure

| Folder | Content |
|---|---|
| `RegressionLib/` | library source, tests, SDK contract |
| `RegressionSDK/` | packaged SDK: header, import library, contract |
| `ImplicitClient/` | client of the teammate's AnomalyLib, linked through its import library |
| `ExplicitClient/` | client that loads AnomalyLib.dll at runtime using only its contract |

Full contract (in Ukrainian): `RegressionSDK/README.md`.
