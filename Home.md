Welcome to the Sensors-Radio wiki!
This is initiated because I came to acknowledge well there is something called windows programming in C which was very important to open a serial Port. So I started writing this just to smoothen my progress of learning while doing the project

The initial pages are documented from the link https://en.wikibooks.org/wiki/Windows_Programming/Handles_and_Data_Types
# # # **Windows Programming**

***
1.## ## ##  **Defining DWORD, WORD, BYTE** 
***
These words are very common for the 32 bit compiler but not for the 64 bit compiler 
Header file used is 

`````#include <stdint.h>`````


`````typedef uint8_t BYTE;`````
`````typedef uint16_t WORD;`````
`````typedef uint32_t DWORD;`````
`````typedef uint64_t QWORD;`````

* * * * * BYTE is defined as "b"
* * * * * Word is defined as "w"
* * * * * DWORD is defined as "dw"
* * * * * QWORD is defined as "qw"


2.## ## ##  **LONG, INT, SHORT, CHAR** (Not really important for us) 
They let the host machine decide the size of the datatype 
`````typedef long LONG;`````
`````typedef unsigned long ULONG;`````
`````typedef int INT;`````
`````typedef unsigned int UINT;`````
`````typedef short SHORT;`````
`````typedef unsigned short USHORT;`````
`````typedef char CHAR;`````
`````typedef unsigned char UCHAR;`````

