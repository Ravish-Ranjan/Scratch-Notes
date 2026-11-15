# Non-Negative Matrix Factorization

### Basic starting

```
train_matrix = train_data.pivot(userId,movieId,ratings)
R = train_matrix.fillna(0).to_numpy(dtype=np.float64) 
M = train_matrix.notna().astype(np.float64).tonumpy()
```

### Problem specific

```

observed_R = M*R
observed_ratings = R[M==1]

for iterations:
    WH = W@H

    num_H = W.T @ observed_R
    den_H = W.T @ (M * WH) + epsilon

    H *= num_H / den_H
    H = np.maximum(H,epsilon)

    WH = W@H

    num_W = observed_R @ W.T
    den_W = (M * WH) @ W.T + epsilon

    W *= num_W / den_W
    W = np.maximum(W,epsilon)

    WH = W@H
    predicted_ratings = WH[M==1]

    history.append(
        np.sqrt(np.mean((observed_ratings - predicted_ratings)**2))
    )

W,H,history
```

 

 