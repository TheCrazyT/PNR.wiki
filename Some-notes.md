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



(N-1)!+1 = A * N

for A ∈ N, N ∈ N.

(also maybe: (N-2)!-1 = A * N ; still need to figure out why)


## Reminder to myself
Need to improve sketch_190223b to visualize negative numbers.

Those seem to have an important impact ...

Created a primitive image just in case i can't remember later ![](https://i.imgur.com/FujA3BW.png)