## Table of Contents
<a href='#overview'>Overview</a><br>
<a href='#writing-autograders'>Writing Autograders</a><br>
<a href='#installing-autograded-labs'>Installing Autograded Labs</a><br>
<a href='#an-example-autograded-lab'>An Example Autograded Lab</a><br>

<h2>Overview</h2>
This guide explains how to create autograded programming assignments (labs) for the Autolab system. 

<h2>Writing Autograders</h2>

An <i>autograder</i> is a program that takes a student's work as input, and generates some quantitative evaluation of that work as output. The student's work consists of one or more source files written in an arbitrary programming language. 
The autograder processes these files and generates arbitrary text lines on stdout. The last text line on stdout must be a JSON string, called an <i>autoresult</i>, that assigns an autograded score to one or more problems, and optionally, generates the scoreboard entries for this submission.

The JSON autoresult is a "scores" hash that assigns a numerical score to one or more problems, and an optional "scoreboard" array that provides the scoreboard entries for this submission. For example, 
<pre>
{"scores": {"Prob1": 10, "Prob2": 5}}
</pre>
assigns 10 points to "Prob1" and 5 points to "Prob2" for this submission. The names of the problems must exactly match the names of the problems for this lab on the Autolab web site. Not all problems need to be autograded. For example, there might be a problem for this assessment called "Style" that you grade manually after the due date. 

<p>
If you used the Autolab web site to configure a scoreboard for this lab with three columns called "Prob1", "Prob2", and "Total", then the autoresult might be: 
<pre>
{"scores": {"Prob1": 10, "Prob2": 5}, "scoreboard": [10, 5, 15]}
</pre>
By convention, an autograder accepts an optional "-A" command line argument that tells it to emit the JSON autoresult. So if you run the autograder outside of the context of Autolab, you can hide the JSON autoresult by calling the autograder without the "-A" argument.

<p>
One of the nice properties of Autolab autograders is that they can be written and tested offline, without requiring any interaction with Autolab. Writing autograders is not easy, but the fact that they can be developed offline allows you to develop and test them in your own familiar computing environment. 

<h2>Installing Autograded Labs</h2>
After you've written and tested the autograder, you then use the Autolab web site to create the autograded lab. Autolab supports creating new labs from scratch, or reusing labs from previous semesters. We'll describe each of these in turn.

<h4>Creating an Autograded Lab from Scratch</h4>

<b>Step 1: Create the new lab.</b> 
<p>
Create a new lab by clicking the "Install Assessment" button and choosing "Option 1: Create a New Assessment from Scratch." For assessment <i>foo</i>, this will create a <i>lab directory</i> in the Autolab file hierarchy called <kbd>courses/foo</kbd>. This initial directory contains a couple of text files and a <kbd>handin</kbd>. You should never modify any of these. 

<b>Step 2: Configure the lab for autograding.</b>
<ul>
<li>Using the "Edit Assessment" page, turn on autograding for this lab by selecting "Add Autograder." You will be asked for the name of the image to be used for autograding this lab. Depending on how Autolab was installed, this will be either a Docker image (default) or an AWS image. Autolab is distributed with a default Docker image for Ubuntu that contains many commonly used packages. If your class needs different software, then you will need to update the default image or create a new one. 

<li>If you want a scoreboard, you should select "Add Scoreboard,", which will allow you to specify the number of columns and their names. The "Add Scoreboard" page contains a tutorial on how to do this. 

<li>You'll also need to define the names and point values for all the problems in this lab, including the autograded ones. 

<li>Each student submission is a single file, either a text source file or an archive file containing multiple files and directories. You'll also need to specify the <i>base name</i> for the student submission files (e.g., <kbd>mm.c</kbd>, <kbd>handin.tar</kbd>).
</ul>

<b>Step 3: Add the files required for autograding.</b>
<p>
For an autograded lab, Autolab expects the following two files in the lab directory: 
<ul>
<li><kbd>autograde-Makefile</kbd>: runs the autograder on a student submission
<li><kbd>autograde.tar</kbd>: contains all of the files (except for the student handin file) that are needed for autograding. 
</ul>

<p>
Each time a student submits their work or an instructor requests a regrade, Autolab (1) copies the student handin file, along with these two files, to an autograding instance, (2) renames the student handin file to <i>base name</i>, (3) renames <kbd>autograde-Makefile</kbd> to <kbd>Makefile</kbd>, (4) executes the command <kbd>make</kbd> on the instance, and (5) captures the <kbd>stdout</kbd> generated by the autograder, and parses the resulting JSON autoresult to determine the autograded scores. 

<h4>Importing an Autograded Lab from a Previous Semester</h4>

If you've created a lab for a course in a previous semester and have access to the lab directory (as we do at CMU via AFS), you can import the lab into your current course by (1) copying the lab directory from the previous course to the current course, (2) cleaning out the <kbd>handin</kbd> directory, and then visiting the "Install Assessment" page and selecting "Option 2: Import an existing assessment from the file system." Autolab will give you a list of all of the directories that appear to be uninstalled lab directories, from which you can select your particular lab. 
<p>
If you don't have access to the lab directory, another option is to import a lab from a tarball that was created by running "Export assessment" in an instance of a lab from a previous semester. Visit the "Install Assessment" page and select "Option 3: Import an existing assessment from tarball.</kbd>. This will upload the tarball, create a new lab directory by expanding the tarball, and then import the directory.

<h2>Example Autograded Lab</h2>
The <i>Malloc Lab</i> was developed for the CMU course "15-213: Introduction to Computer Systems." In this lab, students are asked to design and implement their own storage allocator. They submit a source file whose base name is <kbd>mm.c</kbd> and which contains implementations of the <kbd>malloc</kbd> and <kbd>free</kbd> functions. The autograder, which is a C program called <kbd>mdriver</kbd>, performs a trace-driven emulation of the functions in <kbd>mm.c</kbd> to measure the memory efficiency and throughput of the allocator. The autograder assigns a score between 0 and 100 using a linear combination of the memory efficiency and throughput. 
<h4>Lab directory structure</h4>
<p>
Autolab expects to find the <kbd>autograde-Makefile</kbd> and <kbd>autograde.tar</kbd> files in the lab directory, but otherwise places no constraints on the contents and organization of this directory. However, based on our experience, we strongly recommend using the following organization:
<pre>
Makefile                Main lab makefile and README
README            
autograde-Makefile      Autograding makefile
autograde.tar           All of the files needed for autograding (except the student's submission)
handin/                 Student handins (created and managed by Autolab)
log.txt                 Log of autograded submissions (created by Autolab)
malloclab-handout/      Starter code downloaded by students. Created 
malloclab-handout.tar       by the main lab makefile from files in src/.
malloclab.rb            Config files (created by Autolab, don't touch)
malloclab.yml           
src/                    Contains all source code for the lab
test-autograder/        Directory for testing the autograder 
writeup/                Lab writeup downloaded by students
</pre>

<p>
The key idea with this directory structure is to place <b>all</b> code for the lab in the <kbd>src</kbd> directory, including the autograding code and any starter code handed out to students in the handout directory (<kbd>malloclab-handout</kbd> in this example). The main makefile creates <kbd>malloclab-handout</kbd> by copying files from <kbd>src</kbd>. Filenames are disambiguated by appending <kbd>-handout</kbd>. For example, <kbd>src/mm.c</kbd> is the instructor's solution file, and <kbd>src/mm.c-handout</kbd> is the starter code that is given to the students in <kbd>malloclab-handout/mm.c</kbd>. And <kbd>src/README></kbd> is the README for the src directory and <kbd>src/README-handout</kbd> is the README that is handed out to students in <kbd>malloclab-handout/README</kbd>.

<h4>Handout directory</h4>
Here are the files in the handout directory <kbd>malloclab-handout</kbd> that is given to the students:
<pre>
Makefile  clock.h      fcyc.c	fsecs.h   mdriver.c  mm-naive.c     mm.h
README	  config.h     fcyc.h	ftimer.c  memlib.c   mm-textbook.c  traces/
clock.c   contracts.h  fsecs.c	ftimer.h  memlib.h   mm.c
</pre>
Students use the following makefile to build the autograder. Notice that their solution is in <kbd>mm.c</kbd>:
<pre>
# Makefile for the malloc lab driver
CC = gcc
CFLAGS = -Wall -Wextra -Werror -O3 -g -DDRIVER -std=gnu99 -Wno-unused-function -Wno-unused-parameter

OBJS = mdriver.o mm.o memlib.o fsecs.o fcyc.o clock.o ftimer.o 

all: mdriver

mdriver: $(OBJS)
	$(CC) $(CFLAGS) -o mdriver $(OBJS)

mdriver.o: mdriver.c fsecs.h fcyc.h clock.h memlib.h config.h mm.h
memlib.o: memlib.c memlib.h
mm.o: mm.c mm.h memlib.h
fsecs.o: fsecs.c fsecs.h config.h
fcyc.o: fcyc.c fcyc.h
ftimer.o: ftimer.c ftimer.h config.h
clock.o: clock.c clock.h

clean:
	rm -f *~ *.o mdriver
</pre>

<p>
Students use the makefile to link their solution into the autograder:
<pre>
linux> make clean
rm -f *~ *.o mdriver
bash:makoshark> make
gcc -Wall -Wextra -Werror -O3 -g -std=gnu99 -DDRIVER -Wno-unused-function -Wno-unused-parameter -Wno-unused-but-set-variable   -c -o mdriver.o mdriver.c
gcc -Wall -Wextra -Werror -O3 -g -std=gnu99 -DDRIVER -Wno-unused-function -Wno-unused-parameter -Wno-unused-but-set-variable   -c -o mm.o mm.c

[... some lines elided]

gcc -Wall -Wextra -Werror -O3 -g -std=gnu99 -DDRIVER -Wno-unused-function -Wno-unused-parameter -Wno-unused-but-set-variable -o mdriver mdriver.o mm.o memlib.o fsecs.o fcyc.o clock.o ftimer.o 
linux>
</pre>

<p>
Students test their solutions by manually running the autograder:
<pre>
linux> ./mdriver -A
Using default tracefiles in ./traces/
Measuring performance with a cycle counter.
Processor clock rate ~= 2261.0 MHz

Results for mm malloc:
  valid  util   ops    secs     Kops  trace
   yes    87%  100000  0.005182 19296 ./traces/alaska.rep
 * yes    99%    4805  0.000326 14757 ./traces/amptjp.rep
 * yes    88%    4162  0.000232 17923 ./traces/bash.rep

[...some lines elided]

 p yes     --    6495  0.000662  9809 ./traces/seglist.rep
   yes    99%      12  0.000002  6138 ./traces/short2.rep
18 17     92%  153836  0.009039 17019

Perf index = 61 (util) & 39 (thru) = 100/100
{"scores": {"Autograded Score": 100}, "scoreboard": [100, 100, 17019, 92]}
</pre>

<h4>Autograding files</h4>

For this particular example, <kbd>autograde.tar</kbd> is simply a copy of the <kbd>malloclab-handout.tar</kbd> file that is handed out to students. And here is <kbd>autograde-Makefile</kbd>:
<pre>
all:
	tar -mxf autograde.tar
	cp mm.c malloclab-handout
	cd malloclab-handout; make; ./mdriver -Al

clean:
	rm -rf malloclab-handout
</pre>
Recall that when a student submits their <kbd>mm.c</kbd> solution file, Autolab copies <kbd>mm.c</kbd>, <kbd>autograde-Makefile</kbd>, and <kbd>autograde.tar</kbd> to the autograding instance, renames <kbd>autograde-Makefile</kbd> to <kbd>Makefile</kbd>, and remotely executes the <kbd>make</kbd> command. The makefile expands <kbd>autograde.tar</kbd> into <kbd>malloclab-handout</kbd>, copies <kbd>mm.c</kbd> into <kbd>malloclab-handout</kbd>, changes directory to <kbd>malloclab-handout</kbd>, builds the autograder, and then runs it. 

<h4>Test directory</h4>
For our labs, we like setup a test directory (called <kbd>test-autograder</kbd> in this example), that allows us to test our <kbd>autograde-Makefile</kbd> and <kbd>autograde-tar</kbd> files by simulating Autolab's behavior on the autograding instance. The <kbd>test-autograder</kbd> directory has the following form:
<pre>
linux> ls -l
total 26
lrwxr-xr-x 1 158399611 users    21 Apr 21  2015 Makefile -> ../autograde-Makefile
-rw-rw-r-- 1 158399611 users    57 Apr 22  2015 README
lrwxr-xr-x 1 158399611 users    16 Apr 21  2015 autograde.tar -> ../autograde.tar
-rw-rw-r-- 1 158399611 users 23346 Dec  7  2015 mm.c
</pre>
To simulate Autolab's behavior on an autograding instance, type
<pre>
linux> cd test-autograder
linux> make clean; make
</pre>