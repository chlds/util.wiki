# Welcome to the util wiki!

## CALS.EXE
Calendar  

`CALS [FLAGS] [MONTHS]`  

Flags:  
e Entry of events to be stored at file <event.csv> in directory ~/.cals/  
h Help  
l <FILE> Load a CSV - comma-separated values - file for events  
n Load no file for events  
v Verbose  

Examples:  
`cals ev Coffee with T Feb. 14, 2021, at 15:00`  
`cals e A Happy New Year Jan. 1, every year`  
`cals v 12`  
`cals -6`  
`cals n`  
`cals`  

Remarks:  
Ampersands on the command line should be enclosed in double quotation marks.  
`cals ev Coffee "&" Sandwiches at 12:00`  

## TY.EXE
A console text editor  

Tips:  
Change parameters by adding configuration file **CONFIG.TXT** to directory **~/.TY/** or with command **TY CONFIG_FILE FILE**.  

Configure parameters e.g.,  
`eq display, none` Put no header (operand: default, simple, none)  
`eq frame, right` Put the frame on the right (operand: default, left, center, right)  
`eq eor, 15000` Put 15000 rows in console screen buffer size (range: 8000 to 16384)  
`eq tab, 2` Put two spaces per tab (range: 2 to 8)  
`eq eol, lf` Put LF (0x0A) in the line break (operand: crlf, lf)  

## LK.EXE
Depth-first search

`LK [FLAGS [LETTERS]] <PATH>`  
`LK [FLAGS] <PATH>`  
`LK <PATH>`  

Flags:  
a Attributes  
i Ignore case distinctions  
r Recursion  
u Unlimited (Non Sleep())  
v Verbose  
d Directories  

Letters: Case-sensitive  

Examples:  
`lk uir .C .` Recursively search for ".C" out of the current directory without regard to the case sensitive.  
`lk 3 .c .` Recursively search for ".c" out of the current directory to level 3.  
`lk r .` Recursively list directory contents out of the current directory.  

## Thank you for visiting :)
