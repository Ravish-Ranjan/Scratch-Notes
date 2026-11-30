# Evaluation

1. SSE

$$
\sum_{i=1}^N (y_i - \hat{y_i})^2
$$

2. MSE

$$
\frac{1}{N}\sum_{i=1}^N (y_i - \hat{y_i})^2
$$

3. RMSE

    $$
    \sqrt{\frac{1}{N}\sum_{i=1}^N (y_i - \hat{y_i})^2}
    $$

4. MAE

    $$
    \frac{1}{N}\sum_{i=1}^N |y_i - \hat{y_i}|
    $$

5. MAPE

    $$
    \frac{1}{N} \sum_{i=1}^N |\frac{y_i - \hat{y_i}}{y_i}|
    $$

6. sMAPE

    $$
    \frac{2}{N} \sum_{i=1}^N \frac{|y_i - \hat{y_i}|}{|y_i| + |\hat{y_i}|}
    $$

7. R2 score = 1 - (sum of square error / sum of square deviation)

    $$
    R^2 = 1 - \frac{\sum(y_i - \hat{y_i})^2}{\sum(y_i - \bar{y})^2}
    $$

8. Adjusted R2 score based on degree of freedom

    $$
    R_adj = 1- (1-R^2)\frac{T-1}{T-1-k}
    $$

9. the lower the better
    $$
    AIC = Tlog (MSE) + 2(k+2)
    $$
    $$
    AIC_C = AIC + \frac{2*(k+2)*(k+3)}{T-k-3}
    $$
10. the lower the better
    $$
    BIC = Tlog(MSE) + (k+2) logT
    $$
