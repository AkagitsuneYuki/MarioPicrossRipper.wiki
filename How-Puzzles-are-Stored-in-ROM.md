_Mario's Picross_ stores its puzzles in blocks of 32 bytes. This tool decodes those blocks as byte arrays almost identically to how the game decodes them. From here on the array for a puzzle will be referred to as `data[]`, with a range of 0 to 31 inclusive.

`data[0]` to `data[29]` contain the actual grid data for the puzzles. `data[30]` and `data[31]` contain the width and height of the puzzle respectively. This makes sense in theory since a picross puzzle can be any width and height, but it makes less sense as the game is limited to puzzles that are 5x5, 10x10, and 15x15. These two bytes will _always_ be equal to each other, and _always_ equal 5, 10, or 15. In fact, modifying the ROM to change either the width or height of a puzzle causes the game to glitch when decoding the modified data.

In the game's memory, the solution is stored in a byte matrix 16 bytes wide and 15 bytes tall. However, the code treats this matrix as a byte array 240 bytes long. So no matter what the width and height of a puzzle is, it will always be stored as a 16x15 matrix or an array with 240 elements.

Each pair of bytes in `data[]` represents the filled-in tiles per every row in the solution matrix. `data[0]` and `data[1]` store the first row, `data[2]` and `data[3]` store the second row, and so on. Every row in the matrix is 16 bytes, and each byte pair is 16 bits. This means that each bit of a byte represents a filled box in the row corresponding to the bit's position in the byte.

***

To demonstrate this, we'll be decoding this puzzle:

![Puzzle index 9](https://github.com/AkagitsuneYuki/MarioPicrossRipper/blob/main/Resources/sample_puzzle.png?raw=true)

The raw data for this puzzle is `0F 00 0F 80 0F C0 09 C0 08 C0 08 C0 08 80 F9 00 F8 00 F8 00 00 00 00 00 00 00 00 00 00 00 0A 0A`.

Because the last two bytes are for determining the length and width of the puzzle, we can ignore them.

Pair off the first 30 bytes and we get `0F00 0F80 0FC0 09C0 08C0 08C0 0880 F900 F800 F800 0000 0000 0000 0000 0000`.
If we remove the extraneous pairs of `00` bytes, we get `0F00 0F80 0FC0 09C0 08C0 08C0 0880 F900 F800 F800`.

Convert the hex values into binary and we get `00001111 00000000 00001111 10000000 00001111 11000000 00001001 11000000 00001000 11000000 00001000 11000000 00001000 10000000 11111001 00000000 11111000 00000000 11111000 00000000`.

Finally, if we separate each byte pair into different rows, we get this:
```
00001111 00000000 
00001111 10000000 
00001111 11000000 
00001001 11000000 
00001000 11000000 
00001000 11000000 
00001000 10000000 
11111001 00000000 
11111000 00000000 
11111000 00000000
```
The bits match up perfectly with the solution.

We can decode it using the following algorithm:
```
for every byte:
   for every bit:
       solutionArray[nBit + (nByte * 8)] = (data[nByte] << nBit) >> 7
```
However, the game uses one loop instead of two. So it looks like this in the game's code:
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
Whether or not doing this with one loop is better than using two is beyond me. I'd assume that loops would be better for keeping the ROM size down, but maybe this way is more efficient for the z80 CPU.

One thing that _is_ inefficient about this algorithm is that time is wasted working on bytes whose bits are all zero. This tool skips those bytes to save some time.

_TODO: add an animation showing how the algorithm works._
