# Persistence

tendency of past values to have long lasting effect

1. Long term memory
  1. acf decays slowly
  2. data appeasrs to clump together
2. short term memory
  1. acf decays quickly
3. tends to have nono-stationarity
4. adj points are highly correlated
5. shocks decay very slowly

but we already have models for time-series, can;t we just aply them on persistent data

1. we can but it will result in much error
2. the differencing removes stationarity but even a simple differencing it way tot much for persistent data
  1. therefore : go fractionary differencing

Persistence vs non-stationary

1. persistence eventually returns to equilibrium
2. non-sationary wanders off indefinetly

Antipersistence

- when the data tries to reverse the effect of shock too quickly and it jumps back to the other end of a level aka `Mean-Reverting`

persistence(P) vs anti-persistence (AP)

1. P carry momentum ,AP carries rebound
2. P is smooth drift, AP is occilations
3. acf in P decays slowly, in AP occilates above and below

#### ARFIMA models

ARMA/ARIMA fails to capture long term dependecy

1. arfima able to capture long term dependecy -> better forecasting

arima had 

$$
|\rho_k| \le CR^k, k= 1,2,3,4\dots

\newline

C \gt 0, 0 \le R \le 1
$$

arfima has

$$
\rho_k \approx Ck^{2d-1} \text{ as }k \rightarrow \infty
\newline
C \gt 0, -0.5 \le d \le 0,5
$$

$$
\phi_p(B)(1-B)^d y_t = \theta_q(B)e_t
$$

Sarima

$$
\Phi_P(B^s) \phi_p(B)(1-B^s)(1-B)^d y_t = \Theta_Q(B^s) \theta_q(B)e_t
$$

iid e_t with mean 0, varience sigma^2

for d > -1 in ARFIMA

$$
\begin{align*}
(1-B)^d &= \sum_{j=0}^{\infty} \pi_j B^j
\newline \newline
\pi_0 &= 1
\newline
\pi_j &= \frac{(j-d-1)}{j} \pi_{j-1}
\newline \newline
\pi_j &= \frac{\Gamma(j-d)}{\Gamma(j+1)\Gamma(-d)}
\newline
\Gamma(i) &= (i-1)! 
\newline 
therefore, 
\newline
\pi_j &= \frac{(j-d-1))!}{(j)! (-d-1)!}
\newline
&= {}^{j-d-1}C_{j}
\end{align*}
$$

in arfima 

$$
\begin{align*}
\phi_p(B)(1-B)^d y_t &= \theta_q(B)e_t

\newline

\text{we can write it for white noise fractional integration} w_t
\newline
w_t = (1-B)^d e_t &= \sum_{j=0}^{\infty} \psi_j e_{t-j}
\newline
\psi_j &= \frac{\Gamma(j+d)}{\Gamma(j+1)\Gamma(d)}
\newline
\psi_j &\approx \frac{1}{\Gamma(d)}j^{d-1}
\newline \text{as }
j \rightarrow \infty 
\end{align*}
$$

### Hurst Exponent

- Captures persistency
- An index of long-range memory dependency

given yt

$$
z_t = y_t - \bar{y_t}
\newline
\bar{y_t} = \frac{1}{n} \sum_{j=1}^{t} y_t
\newline
x_t = \sum_{j=0}^{t} z_t
$$

adjusted range 

$$
R_n = max\{x_1,x_2,x_3\dots\} - min\{x_1,x_2,x_3\dots\}
$$

rescaled adjusted range 

$$
\frac{R_n}{S_n}
\newline
S_n : \text{ standard deviation of } y_t \text{ values}
\newline
E(\frac{R_n}{S_n}) \propto Cn^H, n\rightarrow \infty
$$

H : hurst coeficient

$$
log(\frac{R_n}{S_n}) = \alpha + H log(n)
$$

H : slope of regression

alpha : intercept

$$
0.5 \lt H \lt 1 \newline

h \ge 1 : \text{process has }\infty \text{ varience and non-stationarity} 
\newline
0 \lt H \lt 0.5 : antipersistence
\newline
h = 0.5 : white noise
$$

$$
d > 0.5 : \text{non-stationary}

\newline

\text{to solve this first do discrete differencing to usual way and then do fractional differencing }
$$

use maximum likelihood for parameter estimation