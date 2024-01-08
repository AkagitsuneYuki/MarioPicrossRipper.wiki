# Ideas on "Fixing" the Game's Code
While reversing the game's code and developing this tool, I noticed a few things I would have done differently if I were the game's programmer. However, as I elaborated on these ideas of "fixing" the code, I also realized why they probably made the game the way they did in the first place. Let's start with the things they could have done instead and have no explanation as to why they didn't do them.
## Things the Devs Could Have Done but Didn't
### Nested Loops
Nested loops have a bad reputation among software developers today, but I firmly believe there is a place and time when using nested loops can make your code better, or at least less cluttered. _Mario's Picross_ is no exception as the devs used a single loop with repeated instructions to decode the Picross puzzles. This is a pseudocode representation of what the algorithm does when decoding the puzzle:
```
for every byte:
   solutionArray[(nByte * 8)] = data[nByte] >> 7
   solutionArray[(nByte * 8) + 1] = (data[nByte] << 1) >> 7
   solutionArray[(nByte * 8) + 2] = (data[nByte] << 2) >> 7
   solutionArray[(nByte * 8) + 3] = (data[nByte] << 3) >> 7
   solutionArray[(nByte * 8) + 4] = (data[nByte] << 4) >> 7
   solutionArray[(nByte * 8) + 5] = (data[nByte] << 5) >> 7
   solutionArray[(nByte * 8) + 6] = (data[nByte] << 6) >> 7
   solutionArray[(nByte * 8) + 7] = (data[nByte] << 7) >> 7
```
What the devs could have done to save space on the ROM would have been to condense this into two loops like this:
```
for every byte:
   for every bit:
       solutionArray[nBit + (nByte * 8)] = (data[nByte] << nBit) >> 7
```
Perhaps they opted not to do this because it would have been less efficient with z80 assembly. I'm not an expert on programming for the GameBoy (I was taught to make games in Unity while in college, this is just something I do for fun ¯\\\_(ツ)_/¯).
### Wasted Decoding Time
Let's assume that the decoding algorithm is fine, whether it be the unrolled loop as it is in the code or a nested loop like in my suggestion; what else could be done differently? Well, the game doesn't check if what it's decoding is all zeros. This essentially means that when decoding smaller puzzles, we're wasting time on bytes that wouldn't be in the solution matrix anyway.
We fix this in the tool by simply checking the value of the byte we're decoding to make sure it's non-zero:
```
for every byte:
   if byte != 0
      for every bit:
          solutionArray[nBit + (nByte * 8)] = (data[nByte] << nBit) >> 7
```
It's a simple addition, but it can save so much CPU time.