
Command Name : tailf


Description:


       tailf  will print out the last 10 lines of the given file and then wait
       for this file to grow.  It is similar to tail -f but  does  not  access
       the  file  when  it  is  not  growing.  This has the side effect of not
       updating the access time for the file, so a filesystem flush  does  not
       occur periodically when no log activity is happening.

       tailf  is  extremely  useful  for monitoring log files on a laptop when
       logging is infrequent and the user desires that the hard disk spin down
       to conserve battery life.

https://github.com/venkteshmutalik/Unix-and-shell-progrmming-16CS33/blob/master/Screenshot%20(3).png


Explanation 
The following steps have been followed 
1.Created a newfile.txt file 
2.inserted the content in the newfile.txt file
3.Using the tailf command the last 10 lines of newfile.txt file have been listed






