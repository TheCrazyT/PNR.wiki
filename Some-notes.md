# Some notes:

(N+X) mod (N-X) = (2\*N) mod (N-X)

for 2< X < N ... but why?

**Because:** (2\*N) / (N-X) = (N+X)/(N-X) + (N-X)/(N-X) = (N+X+N-X)/(N-X)


also:

(N+2\*X) mod (N-X) = (3\*N) mod (N-X)

and also:
(N-X)-((N-3\*X) mod (N-X)) = (2\*N) mod (N-X)



## General rule

(N+V\*X) mod (N-X) = ((V+1)*N) mod (N-X)

(N+V\*X) mod (N-X) = (V\*N+N) mod (N-X)

(N-X)-((N-(V+1)\*X) mod (N-X)) = (V\*N) mod (N-X)

for V ∈ N, N ∈ N, X ∈ N.

***

(N-1)!+1 = A * N

for A ∈ N, N ∈ N.

(also maybe: (N-2)!-1 = A * N ; still need to figure out why)


***


![](https://render.githubusercontent.com/render/math?math=\lfloor%20N/2%20%2b%201\rfloor!^2\mod%20N%20=%20\lfloor(N%20%2B%201)/4\rfloor)

(where \[ and \] stands for "floor")


## Reminder to myself
Need to improve sketch_190223b to visualize negative numbers.

Those seem to have an important impact ...

Created a primitive image just in case i can't remember later ![](https://i.imgur.com/FujA3BW.png)


## Wolframalpha research

[#1](https://www.wolframalpha.com/input/?i=table%5B%7Bx%2C%28Floor%5Bx%2F2%2B1%5D%21%5E2%29+mod+x%2CFloor%28%28x%2B1%29%2F4%29%7D+%2C%7Bx%2C1%2B320*0%2C320%2B320*0%7D%5D)

[#2](https://www.wolframalpha.com/input/?i=table%5B%7Bx%2C%28%28x%2F2%2B1%29%21%29%5E2+mod+x%2C%28%28x%2B1%29%2F4%29%7D+%2C%7Bx%2C1%2B19*0%2C19%2B19*0%7D%5D)
* (some weird involvement with pi)
* * but: since floor is used in #1, this may not play any role at all

[#1 & #2](https://www.wolframalpha.com/input/?i=table%5B%7Bx%2C%28floor%28x%2F2%2B1%29%21%29%5E2+mod+x%2Cfloor%28%28x%2B1%29%2F4%29%2C%28%28x%2F2%2B1%29%21%29%5E2+mod+x%2C%28%28x%2B1%29%2F4%29%7D+%2C%7Bx%2C1%2B19*0%2C19%2B19*0%7D%5D)

[#3](https://www.wolframalpha.com/input/?i=Table%5B%7Bx%2C%28floor%28x%2F2%29%21%29%5E2+mod+x%7D%2C%7Bx%2C1%2C20%7D%5D)

[#4](https://www.wolframalpha.com/input/?i=floor%28x%2F2%29%21%5E2+mod+x+%3E+0+)

[#5](https://www.wolframalpha.com/input/?i=Table%5B%7Bx%2C%28%28x%2F2%2B1%2F2%29%21%29%5E2+mod+x%7D%2C%7Bx%2C1%2C20%7D%5D)

[#6_1](https://www.wolframalpha.com/input/?i=Table%5B%7Bx%2C%28%28x%2F2%2B1%2F2%29%21%29%5E2+mod+x%2C%28x-1%29%2F4%7D%2C%7Bx%2C1%2C40%2C4%7D%5D) [#6_2](https://www.wolframalpha.com/input/?i=Table%5B%7Bx%2C%28%28x%2F2%2B1%2F2%29%21%29%5E2+mod+x%2C%28x%2B1%29%2F4%7D%2C%7Bx%2C3%2C40%2C4%7D%5D)

[#7](https://www.wolframalpha.com/input?i=Table%5B%7Bcos%28%CF%80%2Fp%29+%2Ccos%28%28%CF%80+%CE%93%28p%29%29%2Fp%29%7D%2C%7Bp%2C+3%2C19%7D%5D) cos(π/p) = -cos((π Γ(p))/p)

[#8](https://www.wolframalpha.com/input?i=%28%28+%CE%93%28p%29%29%2Fp%29+mod+1%3D+%28%28p-1%29%29%2Fp)

***


The function:

$x = \frac{n!}{2*(n!)}$

contains factorisation numbers with all prime factors in a specific range (none contains a modulo of 0):

[#9](https://www.google.com/url?q=https%3A%2F%2Fwww.wolframalpha.com%2Finput%3Fi%3DTable%255BFactorInteger%255B%2528x*2%2529%2521%252Fx%2521%255D%252C%257Bx%252C40%252C50%257D%255D)