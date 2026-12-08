# Digital signature & PKI

### Hashing

1. a function which converts a variable length input to a fixed length output
2. it is a one way function  h(m) = y
  1. given m we can find y
  2. given y we can;t find m
3. strongly collision-free :
  1. very hasrd to find m1, m2 such that h(m1) = h(m2)
4. higher hash length lesser collision (birthday attack)
5. example : md2, md4, md5, sha1. sha256, sha512

### Digital Signature

1. signature to tell who signed it + it is tied to what is signed 
2. since who and what is signed is tied together , same sign can't be copied elsewhere

 