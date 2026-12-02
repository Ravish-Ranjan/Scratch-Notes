# ADF

give Xt

$$
\begin{align*}
\tau > \text{critical value at given confidence interval} &\rightarrow H_0
\newline
\text{else} &\rightarrow H_1
\end{align*}
$$

---

$$
\begin{align*}
\tau &= \frac{\hat{\delta}}{SE(\hat{\delta})}
\newline
\end{align*}
$$

---

$$
\begin{align*}
\delta &= \frac{\sum_{t=2}^{N} z_{t-1}\Delta z_t}{\sum_{t=2}^{N} z_{t-1}^2}
\newline

z_t &= X_t - \bar{X}
\newline
\Delta z_t &= \Delta X_t - \bar{\Delta X}
\newline
\Delta X_t &= X_t - X_{t-1}
\newline
\end{align*}
$$

---

$$
\begin{align*}
SE(\delta) &= \sqrt{\frac{s^2}{\sum_{t=2}^{N} z_{t-1}^2}}
\newline

s^2 &= \frac{\sum_{t=2}^{N} e_t^2}{n-2}
\newline
e_t &= \Delta X_t - \hat{\Delta X_t}
\newline
\end{align*}
$$

---

$$
\begin{align*}
\hat{\Delta X_t} &= (\bar{X} - \delta\bar{\Delta X}) + \delta X_{t-1}
 \newline

\bar{\Delta X} &= \sum_{t=2}^{N} \Delta X_t
\newline
\bar{X} &= \sum_{t=2}^{N} X_t
\end{align*}
$$

 