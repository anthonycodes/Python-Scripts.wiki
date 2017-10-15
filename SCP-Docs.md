# SCP Documentation  
## What is this about?
SCP is a program used to mock hashing algorithms such as SHA and NTLM.  
It delivers a realistic result, which is unique to every string.  
I wouldn't recommend using this to store passwords or sensitive data, but if you want to, go ahead.  
  
## Usage:  
In 0.3 and below:  
`scp <string to encrypt>`  
In 0.4 and above:  
`scp [--help] [--file|--bytes] source [source...]`
  
## To-Do  
* ~~Accept input of files (could be used as a checksum)~~  
* Make a brute-forcer (shh)  

***

## Changelog:  
### 0.4  
* Instead of loading arguments from sys.argv it's now using the argparse module.  
* Argparse = new arguments.  
* There are now two optional arguments, --file and --byte.  
* Relating to the note above, you can now hash files.  
* So yeah you can compare them as it takes their raw data, and hashes that.  

I also condensed some code.
Threw out old code for new code.
And code.
  
### 0.3  
Fixed some bugs.  
Cleaned some variables.  
New hash origin generator source that's more reliable.  
Verifier now hidden for security. Use the debug executable to reveal it.  
Performance boost, the length of the string generally won't affect the timing.  
  
### 0.2.1  
Bug fixes and improvements.  
  
### 0.2  
Huge security improvements.  
Added an icon.  
  
### 0.1
This is the initial build.