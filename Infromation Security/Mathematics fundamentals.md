# Mathematics fundamentals

1. if

$$
a,b,c \in Z \newline
b != 0 \text{ and } a/b=c
\newline
\therefore b|a
$$

2. if

$$
a = b(mod n) \text{ and } c = d(mod n)
\newline
\therefore a+c = b+d(mod n) \newline
ac = bd(mod n)
$$

3. if

$$
a = b (mod n) 
\newline
am = bm(modn)
$$

4. Prime no. theorem
  1. Wilson theorem : if p is prime -> (p-1)! = -1(mod p)
  2. Fermat theorem : if p is prime and gcd(p,a) = 1-> a^{p-1} = 1(mod p)
5. primitive root of a prime p : b is primitive root of p if b^n is congurence class of (mod p) except 0
  1. p = 7, b = 3 -> 1,3,2,6,4,5
6. groups : set with a operator with following properties
  1. identity : operator identity value should be in set
  2. inverse : inverse of each element should be in set
  3. closer : applying operator on element should result in element from set
  4. associativity : a op (b op c) = (a op b) op c
7. cyclic group : when a generator can generate all elements of a group
  1. generator : one element of the set on which applying the operator gives other elements
8. sub-group : when generator can only generate some elements of a set
9. non-cyclic group : when any element can't generate others element of the set
  1. Theorem 1 : no. of generators of <Z_n,n>
    $$
    phi(n) = n\prod_{gcd(p,n) = 1, p<n}(1-\frac{1}{p})
    $$
  2. Theorem 2 : g is a generator for <Z_n,n> if 
  3.  
    $$
    g^{\frac{n-1}{k}} \ne 1 (mod n)
    \newline
    k : \text{ prime}
    \newline
    gcd(n-1,k) \ne 1
    $$
     
10. group isomorphism
  1. take 2 groups, say G = <A,^>, H = <B,;>
  2. both groups are called isomorphic when there is a bijective(one-one, and onto) function from G->H
  3. f(a^b) = f(a) ; f(b)        a,b is in G's set
11. abelian group : { 
  1. group : { 
    1. monoid : { 
      1. semi-group : { 
        1. groupoid : closure 
        2. } + associativity 
      2. } + identity 
    2. } + invertability 
  2. } + commutativity
12. Ring : a set with 2 operators (+,*) such that
  1. set is `abelian group` over addition
  2. set is `monoid` over multiplication + distributive with addition (a*(b+c) = a*b + a*c)
13. Field : ring + abelian group over mulitplication (excluding 0 cause infinity is not good)
  1. finite fields : field with finite elements
  2. no. of elements in a field is always a prime no. or power of prime no.

 