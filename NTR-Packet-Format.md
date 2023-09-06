# General Layout

The Header is 84 bytes in total, comprised of 21 (unsigned) 32-bit integers.

The individual fields are as follows:
1. magic number (should always be 0x12345678)
2. currentSeq / seq
3. type
4. command
5. arguments. Each argument is an unsigned 32-bit int, and there are 16 of them.
6. dataLen. Size of the Data Section, in bytes.

Following the Header is the Data Section.
The size can be an arbitrary number of bytes, and is indicated by the dataLen field in the Header.
