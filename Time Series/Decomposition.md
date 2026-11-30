# Decomposition

1. Adjustments
  1. Population adjustment
  2. Calendar adjustment
  3. Inflation adjustment
2. Transformation
  1. Mathematical
    1. Power transformation
      $$
      w_t = y_t^p, \quad \text{where } p = \text{power}
      $$
  2. Log transformation
    $$
    w_t = \log(y_t)
    $$
    3. Inverse transformation:
      $$
      w_t = \frac{1}{y_t}
      $$
  3. Box-Cox transformation
    3. Early Box-Cox:
      $$
      w_t = \begin{cases} \log(y_t), & \lambda = 0 \\ \frac{y_t^\lambda - 1}{\lambda}, & \lambda \ne 0 \end{cases}
      $$
      2. Modified Box-Cox:
        $$
        w_t = \begin{cases} \log(y_t), & \lambda = 0 \\ \frac{\text{sign}(y_t) \vert{}y_t\vert{}^\lambda - 1}{\lambda}, & \lambda \ne 0 \end{cases}
        $$
      3. Cases
        $$
        \begin{align*}
        \lambda &= 0 &\text{ : logarithmic transformation}
        \newline
        \lambda &= 1 &\text{ : no transformation, only adjustment by 1}
        \newline
        \lambda &= 1/2 &\text{ : square root + linear transformation}
        \newline
        \lambda &= -1 &\text{ : inverse + 1}
        \end{align*}
        $$
3. Decomposition
  4. General form:
    $$
    Y_t = f(T_t, S_t, C_t, R_t)
    $$
    $$
    \begin{align*}
    Y_t &: \text{time series}
    \newline
    T_t &: \text{trend}
    \newline
    S_t &: \text{seasonality}
    \newline
    C_t &: \text{cyclicity}
    \newline
    R_t &: \text{residual}
    \end{align*}
    $$
  5. Additive decomposition: Used when seasonal fluctuation doesn't vary with the level of the time series:
    $$
    Y_t = T_t + S_t + C_t + R_t
    $$
  6. Multiplicative decomposition: Used when the seasonal pattern varies with the level of the time series:
    $$
    Y_t = T_t \times S_t \times C_t \times R_t
    $$
  7. Seasonally adjusted:
    5. Additive
      $$
      Y_t - S_t
      $$
    6. Multiplicative:
      $$
      \frac{Y_t}{S_t}
      $$
  8. Finding trend:
    6. We can use moving average 
      $$
      \text{m-MA} \text{: order-m moving average, where m is the window size.}
      $$
      7. Odd window size: No worry, use 
        $$
        m\text{-MA}
        $$.
      4. Even window size: Which side to choose more?
        5. Do both and take the average: 
          $$
           2 \times m\text{-MA}
          $$
          $$
          \begin{align*}
          \text{Here, the end points are weighted by : } &\frac{1}{2m} \newline 
          \text{and the middle points are weighted by : } &\frac{1}{m} \newline 
          \text{giving a total weight of : } &2*\frac{1}{2m} + (m-1)*\frac{1}{m} = 1. \newline
          \text{end k points get missing, where : } &m = 2k + 1 \text{ for odd m.}
          \end{align*}
          $$
    8. If $m$ is the size of a season or cycle, it removes that component respectively.
  9. Weighted moving average: A weight is assigned to terms in the window while averaging.
    - Weights are symmetric around the window and sum to 1.

  6. Additive decomposition steps:
    7. Use 
      $$
      m\text{-MA} \text{ to find trend }( 2 \times m\text{-MA} \text{ if m is even}).
      $$
    8. Detrend by removing it from original data
    9. For season:
    10. Take the average of a seasonal point across all repeating seasons.
    11. Now you have a vector of averages of size $m$: mean-center them ($0$ for additive, $1$ for multiplicative).
    12. Remove from trend-adjusted $Y_t$ to get residual (or cycle + residual).

 