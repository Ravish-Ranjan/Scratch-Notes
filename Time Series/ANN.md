# ANN

### Gradient decent

$$
w_i new = w_i + \Delta w_i
$$

$$
\Delta w_i = \Delta w_i + \eta(t-o)x_i
$$

1. Incremental gradient decent : picks (x,y) pair in order from data
  1. E[W] = 1/2 sum_d (t_d - o_d)^2
2. stockaistic gradient decent : pick data randomly from anywhere

### Backpropagation

way of updating the weights in ann from error

given ,

$$
\begin{align*}
(\vec{x},y)
\newline
\eta &\text{ : learning rate}
\newline
n_{in} &\text{ : input nodes in network}
\newline
n_{hidden} &\text{ : hidden nodes in network}
\newline
n_{out} &\text{ : output nodes in network}
\end{align*}
$$

 