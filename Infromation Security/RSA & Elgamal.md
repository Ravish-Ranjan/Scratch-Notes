# RSA & Elgamal

### RSA

based on prime producion factorization problem

each user has 2 sets

public : {e,n}

private : {p,q,d}

```
e : public key
n : p*q
d : private key
p,q : chose primes
```

```
n = p*q
phi(n) = (p-1)*(q-1)
1 <= e <= phi(n),  gcd(e,phi(n)) = 1
e.d + phi(n).x = 1 => e.d = 1(mod phi(n))
```

```
c = m^e (mod n)
m = c^d (mod n)
```

this works because of euler's theorem

$$
a^{\phi(n)} = 1(\% n) \newline
gcd(a,n) = 1
$$

given

$$
\begin{align*}
cd &= 1(\% \phi(n)) \newline
cd &= 1 + k\phi(n) \newline
\newline
c &= m^e (\% n) \newline
c^d &= (m^e)^d (\% n) \newline
c^d &= (m^{ed}) (\% n) \newline
c^d &= (m^{1 + k\phi(n)}) (\% n) \newline
c^d &= m * (m^{\phi(n)^k}) {\% n} \newline
c^d &= (m * 1) {\% n} ; gcd(m,n) = 1 \text{ cause n is multiple of primes}\newline
c^d &= m(\% n)
\end{align*}
$$

### Elgamal

based on discrete log problem

1. take prime p
2. take primitive root og p : g
  1.  
    $$
    g^i (\% p) \in {1, 2, 3 \dots p-1}
    $$
     
3. take 1 < d < p-1 as private no.
4. calculate public no. 
  1.  
    $$
    e = g^d (\% p)
    $$
5. private : {d}
6. public : {p,g,e}

```
encryption:
    b = random no. < p, gcd(b,p-1) = 1
    c1 = g^b (mpd p)
    c2 = m*(e^b) (mod p)
    encrypted : {c1,c2}
```

```
decryption:
    x = c1^d (mod p)
    m = c2*(x^p-2) (mod p)
    decrypted : m
```

 