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
  2. large weight to more recent value and weight decreases `exponentially` as the lag increases
  3. forecast based on weighted avg of values where weight decreases expo as lag increase
3. holt's method : double expo. smoothing (when noise around a trend)
4. holt's whinter method : tripple expo. smoothing (when noise around trend + seasonality)

 