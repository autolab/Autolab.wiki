This guide explains how to create autograded programming assignments (labs) for the Autolab system. 

<h2>Writing Autograders</h2>

An <i>autograder</i> is a program that takes a student's work as input, and generates some quantitative assessment of that work. The student's work consists of one or source files written in an arbitrary programming language. 
The autograder processes these files and generates arbitrary text lines on <kbd>stdout</kbd>. The last text line must be a JSON string, called an <i>autoresult</i>, that assigns an autograded score to one or more problems, and optionally, generates the scoreboard entries for this submission.

The JSON autoresult is a <kbd>scores</kbd> hash that assigns a numerical score to one or more problems, and an optional <kbd>scoreboard</kbd>



<h1> 7/4/16: Please ignore everything below here. It's outdated and currently being updated.</h1>
##Table of Contents
<a href='#what-is-an-autolab?'>What is an Autolab?</a><br>
<a href='#before-you-start'>Before you Start</a><br>
<a href='#writing-your-autograder'>Writing your Autograder</a><br>
<a href='#writing-your-makefile'>Writing your Makefile</a><br>
<a href='#building-your-assessment-configuration-file'>Building your Assessment Configuration File</a><br>
<a href='#handling-unofficial-submissions'>Handling Unofficial Submissions</a><br>
<a href='#installing-your-autolab-into-autolab'>Installing your Autolab into Autolab</a><br>
<a href='#testing-your-autolab'>Testing your Autolab</a><br>
<a href='#debugging-your-autolab'>Debugging your Autolab</a><br>

<h2>What is an Autolab?</h2>
<p>
An <i>autolab</i> is an assignment that contains a computer program capable of
quantatively evaluating students code for correctness and instantly supplying a
grade and feedback.  Instructors love using <i>autolabs</i> because they are fast,
easy, and always consistent in grading.  Students love using <i>autolabs</i> because
they provide instant feedback and allow students to know exactly what they are
doing wrong and correct it.  
</p>
<p>The core of an Autolab is the Autograder. The Autograder (sometimes called
the driver) is an instructor written
program that provides a quantiative evaluation of a student's submission.  This
typically works by running several test cases against the code, which can test
for specific features, or for performance, or that the output of a function is a
correct value. </p>

<h2>Before you Start</h2>
<p>Before you start writing your Autolab, there are a few things you'll want to
keep in mind from the beginning:
<ul>
<li>You'll want to try to modularize student's work into specific areas that you
can test the correctness of individually. Telling a student "Your foo function
is incorrect" is much more useful than just a "No" answer. </li>
<li>It is <strike>impossible</strike> extremely difficult to test code which can
operate on large input sets (like all integers), try to avoid these.  If you do
have problems like these, try to identify the edge cases and test those. </li>
<li>Avoid graphical solutions, these are notoriously difficult to grade. </li>
<li>Consider writing a reference solution, then comparing a students output to
the reference output.  This is a really easy way to show a student the exact
input that failed and to give them the program that generates the correct
behavior/output. </li>
<li>In addition to writing a reference solution, have several slightly-incorrect
solutions available for testing at the same time.  Typically you might run an
assignment once without an autograder and then write the autograder the next
semester, use last semester's submissions as test material.  </li>
<li>Is your lab going to support unofficial submissions?  If you give students a
verification program, this is a really cool way to get more data on how your
students are doing and works really well with our Scoreboard module.  
</ul>
</p>
<p>Always be keeping in mind how you will test for correctness of any aspect of
the assignment</p>

<h2>Writing your Autograder</h2>
<p>
Typically we recommend that Autograders have the following flags and options
available:
<ul>
<li><b>-t</b> : use the specified trace file only. A trace file is a test case,
this allows students to test only a specific case that is failing at once. </li>
<li><b>-n</b> : run this trace a specific number of times.  On assignments that
might have some level of non-determinism, this is useful to allow rapid testing.
</li>
<li><b>-v</b> : run at a specific verbosity level. This is a great way to teach
students good debugging techniques. </li>
<li><b>-A</b> : enable specific autograding output.  You'll need the last line
of your autograder output to be a very specifically formatted string that
includes all scores, this only really needs to be outputed during grading, so
you can disable that output unless this flag is specified. </li>
</ul>
<p>Your autograder can be written in any language, use any libraries, and create
any output that you would like. It is important to ensure that when a student
fails a test case, that there is sufficient output to tell them what case they
failed and how they can re-create the failure on their own end.  </p>

<p>The last line of autograding output needs to be the Autoresult String.  The
Autoresult String is a single specifically formatted line that contains all the
quantative scores.  These scores should include correctness scores, performance
scores, and anything else that you want to store on the submission. Here are
some examples of good Autoresult Strings:
</p>
<pre>
AUTORESULT_STRING=59|33|26|192|1:1:2:6|1:1:2:2|2:2:2:6
AUTORESULT_STRING=1:1:1:1:1996.007
AUTORESULT_STRING=25:25:y:y:y:y:y:y:y:y:y:y:y:y:y:y:y:y:y:y:y:y:y:y:y:y:y
</pre>
<p><b>The Autoresult String must be the last line of your output</b>.  If you
cannot design your autograder to do this, you should wrap it in another script
which will parse the output and create a single autoresult string on the last
line.</p>

<p>Your Autograder will be called from a makefile, so it does not need to be
worried about compiling student code or other tasks which are easier to be done
from a shell script.  But you should feel free to have a generic script which
calls other smaller scripts to perform parts of the grading. Just make sure
there is a single Autoresult String. </p>

<h2>Writing your Makefile</h2>
<p>Autolab provides a common interface for you to launch any autograding task in
any way you like, using makefiles.  When the Autograding virtual machine boots
up, we will place all InputFiles into a single directory, then run <font
face=monospace>make</font> and capture the output. The output of this make
command is what we return to you as feedback.  </p>
<p>This makefile should have a single target and should run the entire grading
process under that target.  Here are some examples of autograding makefiles:</p>
<pre>
autograde:
	tar -xf datalab-handout.tar
	cp bits.c datalab-handout
	cd datalab-handout; ./driver.pl -A
</pre>
<hr>
<pre>
all:
	tar -xvf handout.tar
	cp mm.c malloclab-handout
	cd malloclab-handout; make; ./mdriver -A
</pre>
<hr>
<pre>
autograde:
	mkdir submission
	unzip -d submission submission.zip
	python cleanup.py
</pre>

<h2>Building your Assessment Configuration File</h2>
<p>Once you have your Autograder working it is time to start thinking about
hooking it into Autolab. The Autolab interface to autograding requires three
things from you, the assignment author:
<ul>
<li><b>List of Input Files</b>: Input files for Autograding consist of a local
filename, and a remote filename.  The local filename is where Autolab should
look on the local system for the input. The remote filename is what Autolab
should call that file on the remote autograding system.  Input Files typically
consist of the Makefile (see next item), the student's submission, and the
handout file (starter code).  </li>
<li><b>Autograde Makefile</b>: This is the makefile that when called will
perform all necessary tasks to end up with an Autoresult String. The makefile
should be part of the Input Files, but must end up being named 'Makefile' on the
remote system. </li>
<li><b>How to parse the Autoresult String</b>: When the autoresult string comes
back to autolab, you'll need to teach it how to parse that string and assign
scores to problems.  You don't have to use all of the fields in the autoresult
string.  
</ul>
</p>

<h2>Handling Unofficial Submissions</h2>
<p>A powerful feature of Autolab is handling unofficial submissions from labs.
A test-harness that you give students simply needs to send an Autoresult string 
to Autolab's unofficial submission server (talk to an autolab
developer to get your course specific URL) and that progress will be stored in
Autolab, and can be displayed in a real-time Scoreboard using our Scoreboard
module.</p>

<p>Once the student's Autograding driver is configured to automatically submit
Autoresult strings, make sure you check "Allow Unofficial Submissions" in the
Assessment Options page during installation.  Unofficial Submissions will show
up in the Gradesheet view, but will never appear in the courses official
Gradebook. </p>


<h2>Installing your Autolab into Autolab</h2>
<p>Once your Autolab is done and you've written your Assessment Configuration
File, you can now install it into Autolab.  Place the assignment's folder in
your course's autolab directory. On the autolab web interface to go 'Admin' -
&gt; 'Install Assessment' and then select your assignment name from the list.
</p>
<p>If there are no errors in loading the configuration file, it will provide a
screen to fill in the instance-specific details of the assignment, such as
start date, due date, grace days, etc.  Once you have completed all the fields,
you can install the assignment and it will show up on your course's home page.
</p>

<h2>Testing your Autolab</h2>
<p>Once your Autolab is installed, you'll want to test it a few times to makes
sure things work correctly.  Start with your reference solution, and try
submitting that to Autolab. Then submit some less than correct solutions and see
how those come back.  If you'd like to send a submission to the Autograder again
after it has already come back, go to the "Grade Student Submissions" link under
the assignment administration page; click on the student record to load their
gradesheet, click 'Edit' next to the Autograded grade, then click 'Regrade' in
the 'Graded By' row.
[[images/autolabRegrade.png]]
</p>

<h2>Debugging your Autolab</h2>
<p>In the very likely case that your Autolab does not work the first time, here
are the steps you'll want to take to debug it: </p>
[[images/authorDebug.png]]