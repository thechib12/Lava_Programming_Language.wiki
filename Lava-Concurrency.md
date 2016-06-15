Limited amount cores

We have a limited amount of programs loaded. Strategy: 1 main sprockell, 3 worker sprockell. In the shared memory, for every thread there is a memory address to tell if the sprockell should do its work. When this memory addresss is 1, the sprockell start its task and changes its value to 2. In Lava `fork` tells that this function should be executed remotely. Since we have a fixed number of sprockells, the number of forks in the program is also limited to the number of sprockells - 1. . `join` will wait until all sprockells have finished their job and set their code to 3

Code | Meaning
----- | -----
0    | Do not start yet
1    | Start executing your program
2    | Busy
3    | Done