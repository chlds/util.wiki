# Welcome to the util wiki!

## CUTE.EXE
Check whether a file is a text file encoded in UTF-8 format.  

`CUTE <FILE>`  

## CRE.EXE
Create a file.  

`CRE <FILE>`  

## APPD.EXE
Append content of files to a new file.  

`APPD <NEW_FILE> <OLD_FILE> [..]`  

## JD.EXE
Jot down.  

`JD [FLAG] <FILE> ..`  

Flag:  
\- No record of date and time  

Examples:  
`JD - ./cba.txt Hi there!`  
`JD abc.txt Hi there!`  

## LIT.EXE
Display part of the content in UTF-8.  

`LIT <FILE> [OFFSET [..]]`  

Examples:  
`LIT cba.txt` Read from offset 0  
`LIT cba.txt 1k` Read from offset 1000  
`LIT cba.txt 1K` Read from offset 1024  
`LIT cba.txt 1K 1K` Read from offset 2048  
`LIT cba.txt 1K 1K 1K` Read from offset 3072  

## CALS.EXE
Your personal calendar  

`CALS [FLAGS] [MONTHS]`  

Flags:  
c Colour the events  
e Entry of events to be stored at file <event.csv> in directory ~/.cals/  
h Help  
l <FILE> Load a CSV - comma-separated values - file for events  
m Display in the 12-hour clock  
n Load no file for events  
v Verbose  

Examples:  
`cals ev Conference second Tue. of every month, Sep. 2021, at 14:00`  
`cals ev 20-minute workout Sep. 1, at 5:50, every day`  
`cals ev Afternoon tea party Feb. 14, 2021, at 15:30`  
`cals e A Happy New Year Jan. 1, every year`  
`cals v 12`  
`cals -6`  
`cals n`  
`cals`  

Remarks:  
Ampersands on the command line should be enclosed in double quotation marks.  
`cals ev Coffee "&" Sandwiches at 12:00`  

## PIN.EXE
Pin it to your clipboard  

Syntax:  
`pin ..`  

Example:  
`pin Hi there!`  

Remarks:  
Ampersands on the command line should be enclosed in double quotation marks.  
`pin Coffee "&" Sandwiches`  

## DEPIN.EXE
Output clipboard text.  

Syntax:  
`depin a <FILE>`  
`depin o <NEW_FILE>`  
`depin`  

Flags:  
a Append clipboard text to the content of the FILE.  
o Store clipboard text on the NEW_FILE.  

## UNPIN.EXE
Unpin it to your clipboard  

## SCHED.EXE
Schedule.  

Syntax:  
`sched <APP> <TIME>`  

Example:  
`sched notepad.exe 15:00`  

Remarks:  
Pressing any key cancels the schedule.  
Enclose the entire path in double quotation marks if the path contains spaces.  

## TY.EXE
A console text editor  

`Ctrl-A` to go ahead  
`Ctrl-B` to go backward  
`Ctrl-D` to delete  
`Ctrl-E` to go to the edge  
`Ctrl-F` to go forward  
`Ctrl-G` to leap forward  
`Ctrl-H` to delete backward  
`Ctrl-I` to indent  
`Ctrl-J` to delete backward  
`Ctrl-K` to delete forward  
`Ctrl-L` to leap backward  
`Ctrl-M` to input a line break  
`Ctrl-N` to go down  
`Ctrl-O` to copy contents to the clipboard  
`Ctrl-P` to paste the clipboard content  
`Ctrl-Q` to quit  
`Ctrl-S` to save  
`Ctrl-T` to go to the top  
`Ctrl-U` to go up  
`Ctrl-W` to search  
`Ctrl-X` to delete ahead  
`Ctrl-Y` to go to the bottom  
`Ctrl-Z` to relatively leap to row -n/n  
`Ctrl-[` to quit  
`Ctrl-\` to input a middle dot  
`Ctrl-]` to display the information  
`Ctrl-^` to redo  
`Ctrl-_` to undo  

Tips:  
Change parameters by adding configuration file **CONFIG.TXT** to directory **~/.TY/** or with command **TY CONFIG_FILE FILE**.  

Configure parameters e.g.,  
`eq display, none` Put no header (operand: default, simple, none)  
`eq frame, right` Put the frame on the right (operand: default, left, center, right)  
`eq eor, 15000` Put 15000 rows in console screen buffer size (range: 8000 to 16384)  
`eq tab, 2` Put two spaces per tab (range: 2 to 8)  
`eq eol, lf` Put LF (0x0A) in the line break (operand: crlf, lf)  

Remarks:  
Currently not supported on virtual terminals  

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
