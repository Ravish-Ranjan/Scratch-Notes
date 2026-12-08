# Spectral Analysis

any time domain data can be converted to frequency domain data 

$$
f = \frac{1}{T}
$$

any time series can se written as combination of superimposed sinosodial waves

#### Spectral density function

$$
S(f) = \lim_{T \to \infty} (\sum_{t=0}^{T-1} y_t e^{-i\pi2ft})^2
$$

the range of requencies if

$$
f \in [0,0.5]
\newline
\lambda = 2\pi f
\newline
\lambda \in [-\pi,\pi]
$$

#### Periodogram

$$
I(f) = \frac{1}{T} (\sum_{t=0}^{T-1} y_t e^{-i\pi2ft})^2
$$

geweke and porter-hudak estimator for periodogram

use log periodogram

$$
\lambda = 2\pi f, compute
\newline
log(I(\lambda_k)) = a + b(log(\lambda_k)) + e_t
\newline
b = -2d
\newline
d = \text{fractional difference}
$$

that how we can get d value