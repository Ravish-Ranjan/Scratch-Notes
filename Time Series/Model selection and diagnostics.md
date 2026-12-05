# Model selection and diagnostics

#### How can we estimate the order and parameters of a model ?

order : to tell dependecy till what

parameters : how much those n-order values affect current value

1. Method of parameter estimation
  1. method of moments
    1. yale-walker estimation : estimate population moments based on sample moments
      1. works for AR on large value of n
      2. not efficient
      3.  
        $$
        \mu = \frac{1}{n-1} \sum_{i=1}^{n} (y_t )
        \newline
        \sigma_y^2 = \frac{1}{n-1} \sum_{i=1}^{n} (y_t - \hat{y})^2
        $$
  ```
  example
  AR(1) : params are phi and et: and in et we need signma_e^2 cause E(et) = 0
  ---
  rho_1 = phi
  therefore
  estimate of phi_1 = estimate of rho
  estimate of rho = sum(yt - y_bar)(yt-1 - y_bar)  / sum(yt - y_bar)^2
  ---
  we know that 
  sigma_y^2 = sigma_e^2 / 1-phi^2
  therefore sigma_e^2 = sigma_y^2(1-phi^2)
  here [hi is estimated from above
  ```
  1. least square estimation
    1. create equation of error and do its derivation to find phi where it whould be least
  2. maximum likelyhood
    1. Instead of asking how likely new data is given a fixed model, you treat the data as fixed and slide the model parameters until the fit is strongest.

## Diagnostics

we started with some assumtions

1. for error
  1. iid which follows normal distribution
  2. no auto-corrr
  3. constant varience

### How to check Normal distribution

1. histogram method
  1. plot standardized error values in histogram and check if it shows bell curve with symetricity aka show same as normal distribution
2. q-q plot
  1. plot quartiles of observed distribution against theoretical distribution, if the plot is y=x, we can say that it follows the same distribution
3. tukey's 5 number summary + skewness + kurtosis + excessive kurtosis
  1. 5 numbers
    1. min
    2. Q1
    3. Q2
    4. Q4
    5. max
  2. skewness = 0 ; for normal dist
  3. kurtosis = 3 ; for normal dist
  4. excessive kurtosis = 0 ; for normal dist
4. jarq-bera test
  1. h0 : residula  dist is normal
  2. h1 : residual dist is no normal
    $$
    JB = \frac{n}{2} (\beta_1 + \frac{(\beta_2 - 3)^2}{4})
    \newline
    JB > \chi_{\alpha,2}^2 \rightarrow H1
    \newline
    else \rightarrow h0
    $$
     
5. Shapiro wilk test
  1. h0 : residula  dist is normal
  2. h1 : residual dist is no normal

### how to detect serial-autocorr

1. ACf,PACF plot shows some significant autocorrelation in lags > 0 
2. box-pierce test
  1. H0 : independent
  2. H1 : autocorr
    $$
    Q_{BP} = n \sum_{k=1}^{h} \hat{\rho_k}^2
    \newline
    Q_{BP} > \chi_{1-\alpha,2}^2 \rightarrow h1
    \newline
    else  \rightarrow h0
    $$
     
3. ljung-box modified test
  1. H0 : independent
  2. H1 : autocorr  
      
    $$
    Q_{LQ} = n \sum_{k=1}^{h} \frac{\hat{\rho_k}^2}{n-k}
    \newline
    Q_{LQ} > \chi_{1-\alpha,m-p-q}^2 \rightarrow h1
    \newline
    else  \rightarrow h0
    $$

### How to check constant vaience

Meet hetroscedasticity : means varience of error changes over time

$$
Var(e_t) = \sigma_t^2
$$

carience plot over time can show funnel like shape due to

1. unbias but inefficient parameter estimators
2. How to detect?
  1. ACF,PACF plot of residual^2
  2. white general test
    1. h0 : const varience
    2. h1 : non-const varience
    3. construct a artificial regression for error term of data terms and fit it and coefficients should be 0
  3. breusch pagan test
    1. h0 : const varience
    2. h1 : non-const vaience
    3. construct a artificial linear regression for error term of data terms and fit it and coefficients should be 0

 