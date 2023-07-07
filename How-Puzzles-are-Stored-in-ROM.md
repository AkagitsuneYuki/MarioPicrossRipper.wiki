Mario's Picross stores its puzzles in chunks of 32 bytes. This tool decodes those chunks as byte arrays. From hereon the array for a puzzle will be referred to as _data[]_, with a range of 0 to 31, inclusive.

data[0] to data[29] contain the actual grid data for the puzzles. How this is done will be shown shortly. data[30] and data[31] contain the width and height of the puzzle. This makes sense in theory since a picross puzzle can be any width and height, but makes less sense because the game is limited to puzzles that are 5x5, 10x10, and 15x15, so these two bytes will always be equal to each other and always equal 5, 10, or 15.

In the game's memory, the solution is stored in a byte matrix 16 bytes wide and 15 bytes tall. This can also be written as a byte array of size 240 like it is in the code for this tool. No matter what the width and height the puzzle is, it will always be stored as a 16x15 matrix.

In this example, we'll be decoding this puzzle
