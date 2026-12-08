# DES AES

1. symetric key encryption : same key for encryption and decryption
  1. AES,DES,RC4, blowfish,IDEA
2. substituion ciphering : when characters are changed
3. transpositon ciphering : when characters are shuffled
  1. block ciphering : block size input and output

### DES

1. block size : 64
2. key size : 56 (+ 8 discard/parity bits) = 64
3. rounds : 16 (algo is run 16 times reccursivly)
4. feistel structure / function
5. Algo (1 iteration)
  1. data = L(32) + R(32)
  2. L_new(32) = R(32)
  3. R_new(32) = f(R(32), key(48)) xor L(32)
  4. f(data,key) = feistel function
6. feistel function
  1. expansion
    1. converting 32 bit data input to 48 bit data


| 32  | 1   | 2   | 3   | 4   | 5   |
| --- | --- | --- | --- | --- | --- |
| 4   | 5   | 6   | 7   | 8   | 9   |
| 8   | 9   | 10  | 11  | 12  | 13  |
| 12  | 13  | 14  | 15  | 16  | 17  |
| 16  | 17  | 18  | 19  | 20  | 21  |
| 20  | 21  | 22  | 23  | 24  | 25  |
| 24  | 25  | 26  | 27  | 28  | 29  |
| 28  | 29  | 30  | 31  | 32  | 1   |


2. key-mixing
  1. after expansion you got 48 bit data,
  2. xor it with 48 bit key
3. substitution
  1. divide 48 bits into 6 bit blocks
  2. converting 6 bit input to 4 bit output
  3. select row (outer 2 bits out of 6)
  4. select col (inner 4 bits out of 6)
  5. for ith block range(1,8) choose Si substitution block
4. permutation
  1. now you have 32 bits
  2. use p-box table to rearrange the bits based on there position in the table
5. Key generation
  1. 64 bit key input -> 56 bits chosen using PC-1 table
  2. divide into 2 half L(28) R(28)
  3. in each round left shift them by following amount
    1. round 1,2,9,16 : 1 left shift
    2. round 3,4,5,6,7,8,10,11,12,13,14,15 : 2 left shift
  4. now you use 56 bits in each round with pc-2 table to get 48 bits
6. 2-DES not used cause of meet in the middle attack which reduces complexity from 2^112 to 2^57
7. 3-DES is used , 3 times slow, 3 times secure
  1. 3 keys used
    1. std1 : all same
    2. std2 : K1,K3 same
    3. std3 : all different
  2. C = E(D(E(m,K1),K2),K3)
  3. m = D(E(D(c,K3),K2),K1)

### AES

1. block size : 128
2. key size : 128,192,256 variable
  1. expanded key size : blocksize * (numRounds + 1)
3. rounds : 10,12,14 accourding to key size
4. round key size : 128
5. finite field/ galios field arithmatics
  1. addition and aubtraction using xor (both are same with )
  2. multiplication
    1. to multiply a,b 8 bits each and product byte p = 0x00
    2. for i in range(8)
      1. if b&1 = 1 => p = p xor a else do nothing here
      2. if a & 0x80 = 1 => remember it
      3. left shift a by 1
      4. if previously a & 0x80 = 1 => a = a xor 0x1b
      5. right shift b by 1
  3. or use polynomial multiplicaition with modulo substitution

steps

1. get state(128) (16 bytes) (4x4 byte grid)
2. addition
  1. xor state with key(128)
3. substitution
  1. S-box byte substitution
  2. to get the s-box we first get multiplicative inverse of a rijndeal's field no.


| 1   | 0   | 0   | 0   | 1   | 1   | 1   | 1   |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1   | 1   | 0   | 0   | 0   | 1   | 1   | 1   |
| 1   | 1   | 1   | 0   | 0   | 0   | 1   | 1   |
| 1   | 1   | 1   | 1   | 0   | 0   | 0   | 1   |
| 1   | 1   | 1   | 1   | 1   | 0   | 0   | 0   |
| 0   | 1   | 1   | 1   | 1   | 1   | 0   | 0   |
| 0   | 0   | 1   | 1   | 1   | 1   | 1   | 0   |
| 0   | 0   | 0   | 1   | 1   | 1   | 1   | 1   |


1. then aphine cipher that binary polynomial (8 bits) with a = above matrix and b = [1,1,0,0,0,1,1,0]
2. shifting
  1. shift each row by varyying no of bytes
  2. ith row is shifted left i-1 times
  3. but in 256 block size varient only the shifting is 0,1,3,4
3. mix-col
  1. each col is multiplied by fixed polynomial
  2. for encryption its


| 2   | 3   | 1   | 1   |
| --- | --- | --- | --- |
| 1   | 2   | 3   | 1   |
| 1   | 1   | 2   | 3   |
| 3   | 1   | 1   | 2   |


for decryption


| 14  | 11  | 13  | 9   |
| --- | --- | --- | --- |
| 9   | 14  | 11  | 13  |
| 13  | 9   | 14  | 11  |
| 11  | 13  | 9   | 14  |


1. Key generation
  1. variable key sizes(rounds) : 128(11),192(13),256(15)
  2. lets take example for 128 bit key

```
128 bit key -> 16 bytes -> 4x4 byte groud
4x4 bytes -> 4(32 bits) words
```

```
needed rounds = 11
in each 4 (32 bits) words are needed
= 11 * 4 = 44 (32 bits) words
initial 4 words are already calculated when we initailly transformmed then into grid
therefor 40 more key genrations needed
```

```
new word_i = word_i-4 xor temp
if i%4 != 0
    temp = word_i-1
else 
    temp = subword(roteword(word_i-1)) xor rcon
```

```
roteword = left circular shift byte by 8 positions
subword = substitute using s-box 
rcon = word(32) different for different round
       1,2,4,8,16,32,64,126,27,54....
```

mode of operations AES when data is more thatn 128 bits

1. Electronic CodeBlock : each block with same key independently
2. Cipher block chaining : cipher = plaintext xor previous cipher , padding required
3. cipher feedback : cipher = plain xor E(previous cipher), padding not required
4. output feedback : output = E(previous output) ,cipher = plaintext xor current output, padding note required
5. counter mode : cipher = plain xor E(counter_i)
6. galio counter mode : counter mode + authentication + integraty

 