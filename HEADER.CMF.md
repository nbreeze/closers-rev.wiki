This file contains all of the headers of the .CMF files (despite the .CMF files still having their headers). It is most likely used as a way to quickly locate and verify assets across .CMF files.

Upon launching the game, the game will uncompress this file into a separate file called `UNC_HEADER.CMF` with standard INFLATE.

At the beginning of the file is an `int32`, specifying the amount of .CMF headers the file has stored. After that are the archive headers themselves.

After each .CMF header are two `int32` values: a CRC32 checksum and the index number of the .CMF. The CRC32 checksum is calculated from the .CMF file itself. For example, an index value of 0 refers to `DAT0.CMF`.