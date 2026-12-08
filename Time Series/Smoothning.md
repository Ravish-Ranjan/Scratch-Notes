# Smoothning

we smoothen data to counter noise in the data

it creats new data (St) from old noisy data (Yt)

Ways to do

1. simple moving avg (avg of past k values)
  1. it gives equal weight to all the past values
    $$
    S_t = \frac{1}{k} \sum_{i=0}^{k-1} y_{t-k}
    $$
2. simple expo. smoothing (when noise around a relative stable level)
  1. when no clear trend or seasonal pattern
    $$
    \begin{align*}
       \hat{y}_{t+1|t} &= \alpha y_t + (1-\alpha)\hat{y}_{t|t-1}
       \newline
    \hat{y}_{t+1|t} &= l_t
    \newline
    \hat{y}_{t|t-1} &= l_{t-1}
    \newline
       l_{t} &= \alpha y_t + (1-\alpha) l_{t-1}
    \end{align*}
    $$
  2. initially l0 can be calculatedmany ways
    1. l0 = y1
    2. l0 = simple avg of initial k values
  3. large weight to more recent value and weight decreases `exponentially` as the lag increases
  4. forecast based on weighted avg of values where weight decreases expo as lag increase
3. holt's method : double expo. smoothing (when noise around a trend)
  1. new value based on level + trend
    $$
    \begin{align*}
    \hat{y}_{t+h|t} &= l_t + hb_t 
    \newline
    \newline
    hb_t &: \text{ trend part} 
    \newline
    l_t &: \text{ level part} 
    \newline
    0 &\le \alpha \le 1
    \newline
    0 &\le \beta^* \le 1
    \newline
    \newline
    l_t &= \alpha y_t + (1-\alpha)(l_{t-1} + b_{t-1})
    \newline
    b_t &= \beta^*(\nabla l_t) + (1-\beta^*)b_{t-1}
    \end{align*}
    $$
  2. damped holt's method cause for long forecast simple holt's method it gives constant increase or decrease in trend
    $$
    \begin{align*}
    \hat{y}_{t+h|t} &= l_t + (\sum_{i=0}^h \phi^i)b_t 
    \newline
    \newline
    0 &\le \phi \le 1
    \newline
    \newline
    l_t &= \alpha y_t + (1-\alpha)(l_{t-1} + \phi b_{t-1})
    \newline
    b_t &= \beta^*(\nabla l_t) + (1-\beta^*)\phi b_{t-1}
    \end{align*}
    $$
  3. initial l0 similar as above
  4. initial b0
    $$
    b0 = \frac{y_k - y_1}{k-1}
    $$
4. holt's whinter method : tripple expo. smoothing (when noise around trend + seasonality)

$$
\begin{align*}
\hat{y}_{t+h|t} &= l_t + hb_t + s_{t+h-m(k+1)}
\newline
\newline
k &= \lfloor \frac{h-1}{m} \rfloor
\newline
hb_t &: \text{ trend part} 
\newline
l_t &: \text{ level part} 
\newline
0 &\le \alpha \le 1
\newline
0 &\le \beta^* \le 1
\newline
\newline
b_t &= \beta^*(\nabla l_t) + (1-\beta^*)b_{t-1}
\end{align*}
$$

1. Additive : when varience remains constant over time (homoscedasticity)

$$
l_t = \alpha(y_t - s_{t-m}) + (1-\alpha)(l_{t-1} + b_{t-1})
\newline
s_t = \gamma(y_t - l_{t-1} + b_{t-1}) + (1-\gamma)s_{t-m}
$$

2. multiplicative : when varience changes over time (hetroscedasticity)

$$
l_t = \alpha(\frac{y_t}{s_{t-m}}) + (1-\alpha)(l_{t-1} + b_{t-1})
\newline
s_t = \gamma(\frac{y_t}{(l_{t-1}+b_{t-1})}) + (1-\gamma)s_{t-m}
$$

for damped version of each 

$$

hb_{t} =\rightarrow (\sum_{i=0}^h \phi^i)b_t

\newline

b_{t-1} \rightarrow \phi b_{t-1}

$$