## Sample Output Requirements

```
mat0299@faculty:~/csce3600/sp16/major1Dir$ ls
a.out batch1 batch2 file1 file2 makefile shell.c
.........................................................................................................................
mat0299@faculty:~/csce3600/sp16/major1Dir$ make
gcc -o shell -Wall -g shell.c 
.........................................................................................................................
mat0299@faculty:~/csce3600/sp16/major1Dir$ ls
a.out batch1 batch2 file1 file2 makefile shell shell.c 
.........................................................................................................................
mat0299@faculty:~/csce3600/sp16/major1Dir$ more batch1
ls
/bin/ls
ls -l
ls -l; cat file1
ls -l; cat file1; grep Dallas file2 
.........................................................................................................................
mat0299@faculty:~/csce3600/sp16/major1Dir$ ./shell batch1 
*** batch mode ***
--> file: batch1

batch line> ls
a.out batch1 batch2 file1

batch line> /bin/ls
a.out batch1 batch2 file1

batch line> ls -l
total 68
-rwx------ 1 mat0299 mat0299 12580 Mar 20 16:40 a.out    
-rw------- 1 mat0299 mat0299    70 Mar 20 15:20 batch1
-rw------- 1 mat0299 mat0299   116 Mar 20 15:20 batch2
-rw------- 1 mat0299 mat0299    83 Mar 20 15:20 file1
-rw------- 1 mat0299 mat0299   213 Mar 20 15:20 file2
-rw------- 1 mat0299 mat0299   473 Mar 20 16:40 makefile
-rwx------ 1 mat0299 mat0299 16836 Mar 20 16:17 shell
-rw------- 1 mat0299 mat0299  8690 Mar 20 16:15 shell.c

batch line> ls -l; cat file1
a.out
file1
mat2_file
mat_file
minor1.c
myfile
newFile
sample
sec001
sysbuf.c
test
total 68
-rwx------ 1 mat0299 mat0299 12580 Mar 20 16:40 a.out    
-rw------- 1 mat0299 mat0299    70 Mar 20 15:20 batch1
-rw------- 1 mat0299 mat0299   116 Mar 20 15:20 batch2
-rw------- 1 mat0299 mat0299    83 Mar 20 15:20 file1
-rw------- 1 mat0299 mat0299   213 Mar 20 15:20 file2
-rw------- 1 mat0299 mat0299   473 Mar 20 16:40 makefile
-rwx------ 1 mat0299 mat0299 16836 Mar 20 16:17 shell
-rw------- 1 mat0299 mat0299  8690 Mar 20 16:15 shell.c

batch line> ls -l; cat file1; grep Dallas file2
a.out
file1
mat2_file
mat_file
minor1.c
myfile
newFile
sample
sec001
sysbuf.c
test
*********** file2: Dallas **********
file2 is used to grep the string Dallas inside this file 
*********** file2: Dallas **********
total 68
-rwx------ 1 mat0299 mat0299 12580 Mar 20 16:40 a.out    
-rw------- 1 mat0299 mat0299    70 Mar 20 15:20 batch1
-rw------- 1 mat0299 mat0299   116 Mar 20 15:20 batch2
-rw------- 1 mat0299 mat0299    83 Mar 20 15:20 file1
-rw------- 1 mat0299 mat0299   213 Mar 20 15:20 file2
-rw------- 1 mat0299 mat0299   473 Mar 20 16:40 makefile
-rwx------ 1 mat0299 mat0299 16836 Mar 20 16:17 shell
-rw------- 1 mat0299 mat0299  8690 Mar 20 16:15 shell.c
.........................................................................................................................
mat0299@faculty:~/csce3600/sp16/major1Dir$ more batch2
; cat file1 ; grep Dallas file2
cat file1 ; ; grep Dallas file2
cat file1 ; ls -l ;
cat file1 ;;;; ls -l
;; ls -l
;
.........................................................................................................................
mat0299@faculty:~/csce3600/sp16/major1Dir$ ./shell batch2 
*** batch mode ***
--> file: batch2

batch line> ; cat file1 ; grep Dallas file2
a.out
file1
mat2_file
mat_file
minor1.c
myfile
newFile
sample
sec001
sysbuf.c
test
*********** file2: Dallas **********
file2 is used to grep the string Dallas inside this file 
*********** file2: Dallas **********

batch line> cat file1 ; ; grep Dallas file2
a.out
file1
mat2_file
mat_file
minor1.c
myfile
newFile
sample
sec001
sysbuf.c
test
*********** file2: Dallas **********
file2 is used to grep the string Dallas inside this file 
*********** file2: Dallas **********

batch line> cat file1 ; ls -l ;
a.out
file1
mat2_file
mat_file
minor1.c
myfile
newFile
sample
sec001
sysbuf.c
test
total 68
-rwx------ 1 mat0299 mat0299 12580 Mar 20 16:40 a.out    
-rw------- 1 mat0299 mat0299    70 Mar 20 15:20 batch1
-rw------- 1 mat0299 mat0299   116 Mar 20 15:20 batch2
-rw------- 1 mat0299 mat0299    83 Mar 20 15:20 file1
-rw------- 1 mat0299 mat0299   213 Mar 20 15:20 file2
-rw------- 1 mat0299 mat0299   473 Mar 20 16:40 makefile
-rwx------ 1 mat0299 mat0299 16836 Mar 20 16:17 shell
-rw------- 1 mat0299 mat0299  8690 Mar 20 16:15 shell.c

batch line> cat file1 ;;;; ls -l
a.out 
file1 
mat2_file 
mat_file 
minor1.c 
myfile 
newFile 
sample 
sec001 
sysbuf.c
test
total 68
-rwx------ 1 mat0299 mat0299 12580 Mar 20 16:40 a.out    
-rw------- 1 mat0299 mat0299    70 Mar 20 15:20 batch1
-rw------- 1 mat0299 mat0299   116 Mar 20 15:20 batch2
-rw------- 1 mat0299 mat0299    83 Mar 20 15:20 file1
-rw------- 1 mat0299 mat0299   213 Mar 20 15:20 file2
-rw------- 1 mat0299 mat0299   473 Mar 20 16:40 makefile
-rwx------ 1 mat0299 mat0299 16836 Mar 20 16:17 shell
-rw------- 1 mat0299 mat0299  8690 Mar 20 16:15 shell.c

batch line> ;; ls -l
total 68
-rwx------ 1 mat0299 mat0299 12580 Mar 20 16:40 a.out    
-rw------- 1 mat0299 mat0299    70 Mar 20 15:20 batch1
-rw------- 1 mat0299 mat0299   116 Mar 20 15:20 batch2
-rw------- 1 mat0299 mat0299    83 Mar 20 15:20 file1
-rw------- 1 mat0299 mat0299   213 Mar 20 15:20 file2
-rw------- 1 mat0299 mat0299   473 Mar 20 16:40 makefile
-rwx------ 1 mat0299 mat0299 16836 Mar 20 16:17 shell
-rw------- 1 mat0299 mat0299  8690 Mar 20 16:15 shell.c

batch line> ;
.........................................................................................................................
mat0299@faculty:~/csce3600/sp16/major1Dir$ ./shell 
*** interactive mode ***
--> type "prompt" at any time to change prompt
--> type "history" at any time to display history 

prompt> ls -al; ps; whoami
mat0299
  PID TTY          TIME CMD
25164 pts/1    00:00:00 bash
26480 pts/1    00:00:00 shell
26483 pts/1    00:00:00 ls
26484 pts/1    00:00:00 shell
26486 pts/1    00:00:00 sh <defunct>
26487 pts/1    00:00:00 sh <defunct>
26492 pts/1    00:00:00 sh
26493 pts/1    00:00:00 ps
total 76
drwx------ 2 mat0299 mat0299  4096 Mar 20 16:17 .
drwx------ 5 mat0299 mat0299  4096 Mar 20 16:17 ..
-rwx------ 1 mat0299 mat0299 12580 Mar 20 16:40 a.out    
-rw------- 1 mat0299 mat0299    70 Mar 20 15:20 batch1
-rw------- 1 mat0299 mat0299   116 Mar 20 15:20 batch2
-rw------- 1 mat0299 mat0299    83 Mar 20 15:20 file1
-rw------- 1 mat0299 mat0299   213 Mar 20 15:20 file2
-rw------- 1 mat0299 mat0299    19 Mar 20 16:18 .history
-rw------- 1 mat0299 mat0299   473 Mar 20 16:40 makefile
-rwx------ 1 mat0299 mat0299 16836 Mar 20 16:17 shell
-rw------- 1 mat0299 mat0299  8690 Mar 20 16:15 shell.c

prompt> prompt
enter new prompt:
this is my new prompt$
prompt set...

this is my new prompt$ history
ls -al; ps; whom
prompt

this is my new prompt$ cd ..

this is my new prompt$ pwd
/home/mat0299/csce3600/sp16

this is my new prompt$ ls; who; cat sample1
brb0164 pts/0 2016-01-15 17:26 (mac16662.cse.unt.edu) 
mat0299 pts/1 2016-03-20 15:20 (pool-173-74-42- 228.dllstx.fios.verizon.net)
phs0004 pts/2 2016-03-04 10:48 (prius.cse.unt.edu)
account.txt  fileCLIEx1.c     INPUT      minor5sol.c  newFile
a.out        fprintfEx1.c     major1Dir  mybytes      old    swatch 
batch1       freadwriteEx1.c  mat2_file  myfile       sample 
batch2       fscanfEx1.c      mat_file   myfile1      sample1 
chklogin     getcharEx1.c     minor1.c   myfile2      scores.txt
whatever
i
type
goes
in
sample1
file1        goodshell.c      minor3.sh  myseq        sec001    
file2        hello.c          minor5.c   new          shell

this is my new prompt$ cd majorDir
error: change directory failed: invalid directory 

this is my new prompt$ pwd 
/home/mat0299/csce3600/sp16

this is my new prompt$ cd major1Dir
this is my new prompt$ pwd 
/home/mat0299/csce3600/sp16/major1Dir

this is my new prompt$ ls -al; history
ls -al; history; whoami
prompt
history
cd ..
pwd
ls; who; cat sample1
cd majorDir
pwd
cd major1Dir
pwd
total 80 
drwx------ 2 mat0299 mat0299  4096 Mar 20 16:17 .
drwx------ 5 mat0299 mat0299  4096 Mar 20 16:17 ..
-rwx------ 1 mat0299 mat0299 12580 Mar 20 16:40 a.out    
-rw------- 1 mat0299 mat0299    70 Mar 20 15:20 batch1
-rw------- 1 mat0299 mat0299   116 Mar 20 15:20 batch2
-rw------- 1 mat0299 mat0299    83 Mar 20 15:20 file1
-rw------- 1 mat0299 mat0299   213 Mar 20 15:20 file2
-rw------- 1 mat0299 mat0299    19 Mar 20 16:18 .history
-rw------- 1 mat0299 mat0299   473 Mar 20 16:40 makefile
-rwx------ 1 mat0299 mat0299 16836 Mar 20 16:17 shell
-rw------- 1 mat0299 mat0299  8690 Mar 20 16:15 shell.c

this is my new prompt$ quit 
mat0299@faculty:~/csce3600/sp16/major1Dir$
```