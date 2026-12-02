# Stationality

Expected

1. Mean :

$$
\mu = E(X) = \sum_{i = 1}^{N} xi * p(X=xi)
$$

2. Varience :

$$
\sigma^2 = Var(X) = \sum_{i=1}^{N} (xi - \mu)^2 * p(X = xi) = E(X^2) - E(X)^2
$$

3. Standard deviation :

$$
\sigma = \sqrt(\sigma^2)
$$

4. Covarience :

$$
Cov(X,Y) = \sum_{i=1}^{N} (x - \mu)(y-\mu)p(X=x,Y=y) = E(X,Y) - E(X)E(Y)
$$

5. Correlation :

$$
Corr(X,Y) = \frac{Cov(X,Y)}{\sigma_x\sigma_y}
$$

6. Stationary : series whoes properties doesnt depents on the time at which the series is observed
  1. First-order stationary : identicaly if takesn snapshot of series at any point
  2. E(Xt) = constant
7. Type of stationary
  1. weak : constant mean and varience, cov and corr being function of time-diff only

$$
\gamma_k = Y_{t,t+k}
$$

2. mean,variance is constant and cov,corr independent of t for any lag k
3. Zero-mean models
  1. IID noise
  2. binary process
  3. random walk :

$$
S_t = \sum_{i = 1}^{t} X_i 
\newline
S_0 = 0
$$

4. simple symetric random walk : when in random walk Xt is binary
5. ACF
  1. shows autocorrelation as plot over lags 
  2. if series has trend
    1. large +ve values in staring lags and decreasesas lags increase gradually
  3. if series has seasonality
    1. value jump +ve more at the lag value multiple of m where m is seasonal period
6. white nose : uncorrelated over time
  1. E(x) = 0
  2. Vr(x) = const 
  3.  
    $$
    \rho \approx 0
    $$

4. white noise expected values should lie between

 

$$
\pm \frac{1.96}{\sqrt{T}}
\newline
T = \text{ series size}
$$

the use confidence intervale to decide if its white noise or not based on confidence interval

 

 