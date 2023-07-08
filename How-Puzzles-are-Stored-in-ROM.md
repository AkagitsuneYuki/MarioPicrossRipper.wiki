Mario's Picross stores its puzzles in chunks of 32 bytes. This tool decodes those chunks as byte arrays. From here on the array for a puzzle will be referred to as _data[]_, with a range of 0 to 31, inclusive.

data[0] to data[29] contain the actual grid data for the puzzles. How this is done will be shown shortly. data[30] and data[31] contain the width and height of the puzzle. This makes sense in theory since a picross puzzle can be any width and height, but makes less sense because the game is limited to puzzles that are 5x5, 10x10, and 15x15, so these two bytes will always be equal to each other and always equal 5, 10, or 15.

In the game's memory, the solution is stored in a byte matrix 16 bytes wide and 15 bytes tall. This can also be written as a byte array of size 240 like it is in the code for this tool. No matter what the width and height the puzzle is, it will always be stored as a 16x15 matrix.

Each pairs of bytes in data[] represent the filled in tiles per every row in the solution matrix. data[0] and data[1] represent the first row, data[2] and data[3] represent the second row, etc. Every row in the matrix is 16 bytes, and each byte pair is 16 bits, so you can probably already see where this is going. This means that each bit of a byte represents a filled box in the row corresponding to the bit's position in the byte.

To demonstrate this, we'll be decoding this puzzle:

![Puzzle index 9](https://github.com/AkagitsuneYuki/MarioPicrossRipper/blob/main/Resources/sample_puzzle.png?raw=true)

The raw data for this puzzle is `0F 00 0F 80 0F C0 09 C0 08 C0 08 C0 08 80 F9 00 F8 00 F8 00 00 00 00 00 00 00 00 00 00 00 0A 0A`.

We already know that the last two bytes are for determining the length and width of the puzzle, so we can ignore them. So let's look at the rest of the data.

Let's pair off the first 30 bytes to get `0F00 0F80 0FC0 09C0 08C0 08C0 0880 F900 F800 F800 0000 0000 0000 0000 0000`, if we remove the extraneous pairs of 00 bytes we get `0F00 0F80 0FC0 09C0 08C0 08C0 0880 F900 F800 F800`.

Now let's convert their hex values into binary to get `00001111 00000000 00001111 10000000 00001111 11000000 00001001 11000000 00001000 11000000 00001000 11000000 00001000 10000000 11111001 00000000 11111000 00000000 11111000 00000000`.

Finally, if we separate each byte pair into different rows, we get this:

![image](https://github.com/AkagitsuneYuki/MarioPicrossRipper/assets/18540509/da59e575-e44e-4c05-aaa6-1590304043a5)

As you can see, the bits match up perfectly with the solution.

We can decode it using the following algorithm:
![image](https://github.com/AkagitsuneYuki/MarioPicrossRipper/assets/18540509/ef763afc-ef80-4715-ba7b-071aef3d0d2f)

_TODO: add an animation showing how the algorithm works._
