<h2><a name="overview">Overview</a></h2>

Autolab has three major components that Instructors will interact with: Users,
Assessments, and Grades.  

<h3><a href="/detailed/account/">Users</a></h3>
<p>Users are either Instructors, Course Assistants, or Students. Course 
Assistants have privileges to assign grades on assignments but not to edit any
configuration data. Instructors have full permissions over their course.<p> 
<p>When you request a course on Autolab, we will create an account for yourself
with Instructor privileges.</p>

<h3><a href="/detailed/assessment/">Assessments</a></h3>
<p>An assessment is broadly defined as a submission set; it is anything that 
you would make a single submission for. This could be a lab assignment, a 
typed homework, or an in-class exam.</p>

<p>Assessments can either be pre-made by a lab developer or made via the web 
interface. (See the <a href="/author.html">Guide for Lab Authors</a> for more 
information on the advanced features of Assessments). You install Assessments 
via <a href="/detailed/assessment/installAssessment.html">Admin -&gt; Install 
Assessment</a>. Once an assessment is installed it will appear on your course's
homepage.</p>

<p>Once an Assessment is live, students will start submitting handin files. You
can view student handins and grades via the Gradesheet view, located at
<a href="/detailed/assessment/gradesheet.html">Administrate Assessment -&gt; 
Grade Student Submissions</a>. On this page you can view a list of the students
who have submitted, and filter based on AndrewID, Lecture, or Section. 
Additionally, you can select to have late day usage and scores for some or all 
problems shown directly on the gradesheet. Clicking on a student record will 
load detailed information on that student and provide a link to download their 
submission, edit their grades, provide feedback on their handin, and view
past handins. Depending on the type of file uploaded, additional options will
be available, such as viewing files with syntax highlighting or extracting files
from an archive. Until scores are explicitly released, they are visible only to
instructors, not students.</p> 

<p>For students who might need extra time on an assignment and should not be
penalized, you can assign an <a href="/detailed/extension/">Extension</a> via 
the <a href="/detailed/extension/manage.html">Administrate this Assessment 
-&gt; Manage Assessment Extensions</a> link.</p>

<h3>Grading</h3>

<p>Grades are assigned per problem per submission, and only the most recent
submission's grades will affect a student's gradebook. Submissions can be
classified as one of three types: "Normal", "No Grade" or "Excused". A "No
Grade" submission will show up in the gradebook as NG and a zero will be used
when calculating averages. An "Excused" submission will show up in the
gradebook as EXC and will not be used when calculating averages.</p>

<p>Grades for Autolab are split up into different levels
<ul>
<li><b>Problem Scores:</b> These are the raw scores that 
Instructors/CA's/Autograders input into Autolab, and are the smallest 
resolution possible.</li>

<li><b>Assessment sub_score:</b> A subscore is like a sub total on a receipt; it
simply represents the combination of all the problem scores before any penalty
(tax) is applied. The sub_score by default is defined as the sum of all
problem scores; however, this can be overwritten with the sub_score function
(described in detail in the lab developer documentation). A sub score is never
visible on the web interface. You might want to override a sub_score if, for
example, you wanted to count problem problem 1 as worth 60% of an assignment and
problem 2 as worth the other 40%, but both problems were worth 5 points.</li>

<li><b>Assessment total_score:</b> A total_score is like a total on a receipt, 
it represents the sub_score plus any late penalties, plus any tweaks.</li>

<li><b>Category Averages:</b> A category average is the average over all 
assessments in a specific category. By default the category average is the 
arithmetic mean over all assessment total_scores, but it can be overwritten.
</li>

<li><b>Course Average:</b> A course average is the highest and final average 
possible for a student. By default the course average is the arithmetic mean 
over all category averages, but it can be overwritten.</li>
</ul></p>

<p>Autolab provides support for a late handin policy based on "grace days". Each
student has a budget of grace days that they can use if they handin after the 
"due date". Each late day consumes one of the budgeted grace days. The Autolab 
system keeps track of the number of grace days that have been used by each
student to date. If students run out of grace days and handin late, then there 
is a fixed late penalty (possibly zero) that can be set by the instructor.</p>

<h2><a name="course">Creating a new course</a></h2>

Here are the steps to create a new course in Autolab:
<ul>
<li> Step 1: Create a new private directory in your AFS course directory
called <kbd>autolab</kbd>. For example
<pre>
    /afs/cs/academic/class/15999-f12/autolab
</pre>

<li>Step 2. Go to the <kbd>autolab</kbd> directory, and run the following
commands to give Autolab access:
<pre>
    linux> cd /afs/cs/academic/class/15999-f12/autolab
    linux> fs sa . academic.autolab rlidwk
    linux> fs sa . academic:admin.autolab rlidwk 
</pre>

<li>Step 3. Copy the Autolab config file
template <a href="course.rb"> <kbd>course.rb</kbd></a> to
your <kbd>autolab</kbd> directory. This is a Ruby module containing
functions that you will write to control the way that course and
assignment averages are computed on the gradebook. There are detailed
comments in the <kbd>course.rb</kbd> file that describe how to write
these gradebook functions, but you can ignore it for now.

<li>Step 4. Email the Autolab developers at <i>autolab-dev@andrew.cmu.edu</i>
with the path to your <kbd>autolab</kbd> directory. We'll link the Autolab
server to your <kbd>autolab</kbd> directory, create the course in the server, 
and send you a confirmation email.
</ul>

<p>
You can then log into your new course
at <a href='https://autolab.cs.cmu.edu'>
https://autolab.cs.cmu.edu</a> . You will first be asked to complete
your account details.  Then you will be taken to your course's home
page (which for now is blank). You can fill in your course's details
by clicking on
<a href="/detailed/course/edit.html"><kbd>Admin->Edit course information</a>.
</p>

<h2> Adding Users </h2>

<p>Once your course is configured, you'll want to start adding users. This can
be done by going to <a href="/detailed/admin/users.html"><kbd>Admin->Manage 
accounts</kbd></a>, then clicking on the "Create new user" or the "Bulk add users"
link. Bulk adding users allows you to upload a .csv file of students and takes
the same format that is exported by the CMU Hub.</p>

<p>During a course, uploading rosters via the 'Upload Roster' feature allows 
you to automatically add/drop/edit students. Any student that appeared in the 
original roster but does not appear in an updated roster will be marked as 
'dropped'. Dropping a student prevents them from showing up in any gradebook and
prevents them from downloading/submitting assessments.</p>

<h2><a name="buildAssessment">Building an Assessment</a></h2>

<p>Assessments in Autolab are defined as a single submission set, and are built
around an Assessment Configuration File, Handout files, Writeup Files, a Handin 
File, and Problems. The behavior of an assessment is defined by a configuration
file which is named after the assessment. A Homework assignment might be called
'homework1' and would have a directory structure like this:

<pre>
homework1
|-- homework1.rb
|-- homework1-writeup.pdf
|-- homework1-handout.tar.gz
|-- handin
|   |-- student1_handin.pdf
|   `-- student2_handin.pdf
</pre>
<p>

<ul>
<li><b>Assessment Configuration File</b>: The name of the configuration file
(<i>homework1.rb</i>) must be the name of the directory and <i>.rb</i>. It 
should follow a very specific format. This file can either be built by the 
Assessment Builder or created by a Lab Author. This file is used to override 
the default behavior of Autolab.</li>
<li><b>Handout File</b>: A Handout File is what a student needs to start
working on an assignment and typically should be downloaded exactly once by each
student.</li>
<li><b>Writeup File</b>: A Writeup File is the assessment description that
students will reference throughout the assignment.</li>
<li><b>Handin File</b>: The Handin File is what students will upload back to
Autolab as a submission. This must only be a single file (but can be an archive
of multiple files).</li>
<li><b>Problem</b>: A Problem is the lowest resolution of grading possible.
Problems should represent any quantitative measurements for a submission.
Problems are stored in the Database, not in the configuration file, but they can
be pre-defined in the configuration file for easy installation semester after
semester.</li>
</ul>

<p>Creating a new assessment is done using the Assessment Builder page on
Autolab (<a href="/detailed/assessment/assessmentBuilder.html">'Admin' -&gt; 
'Install Assessments' -&gt; 'Assessment Builder'</a>). To add more advanced 
features to assessments, or to override default behvior, see the 
<a href="/author.html">Guide for Lab Authors</a>.</p>

<h2><a name="installAssessment">Installing an Assessment</a></h2>

<p>Once an assessment is created, it can be installed by copying the assessment
directory into your course's <font face='monospace' >autolab</font> directory.
This will cause the assessment to show up on the Install Assessment page
('Admin' -&gt; 'Install Assessments'). Click on an Assessment to load the
configuration file and setup the configuration parameters. View the 
documentation on <a href="/detailed/assessment/">Assessments</a> for more 
information on the specific fields for an instance of an assessment.</p>

<p>Once an Assessment is installed, most data can be edited from the web
interface. Changes to functionality controlled by the configuration file should
be done in the configuration file, then loaded by clicking on 'Administrate this
Assessment' -&gt; 'Reload Assessment Configuration'.</p>

<h2><a name="manageAssessment">Managing Assessments</a></h2>

TODO [droh]: Talk about grading student submissions, managing extensions, 
late handins, and other annoying corner cases. 

<h2><a name="grading">Grading</a></h2>
<p>Once a student has submitted against an assessment, instrutors can assign
student's grades in several different ways. The gradesheet view 
(<a href="/detailed/assessment/gradesheet.html">'Administrate this Assessment' 
-&gt; 'Grade Student Submissions'</a>) is the easiest and best method for 
common grading. The Bulk Upload Grades page 
(<a href="/detailed/submission/bulkImport.html">'Administrate this Assessment' 
-&gt; 'Grade Student Submissions' -&gt; Bulk Upload Grades</a>) allows you to 
upload a CSV file with grades, and is best when you are generating grades in an 
external application (Spreadsheet, Database,..).</p>

<p>Student Grades are by default not released, and therefore not visible to
students. You can release grades on an individual basis while grading, or 
release all available grades by using the "Release All Graded" button on the 
Gradesheet View.</p>

<p>Autolab supports Late Days, Grace Days, Late Penalities, Late Slack, and
Extensions on all assessments.  
<ul>
<li><b>Late Day</b>: The number of days after a deadline that a submission is
turned in.</li>
<li><b>Grace Day</b>: Students are given an allowance of grace days in every
course; they are allowed to submit that many days late over the entire course.
</li>
<li><b>Late Penalty</b>: If a student submits more days late than they have
grace days for, they are charged a late penalty.  The Late Penalty is defined in
the course settings.  Values between -1 and 0 are interpreted as a percent off
per day, values below -1 are interpreted as a number of points off per day.</li>
<li><b>Late Slack</b>: To allow for minor issues in clock differences and other
unknowns, Autolab supports a late slack, which is the number of seconds after a
deadline during which the server will still count a submission as on-time.</li>
<li><b>Extensions</b>: For students who have legitimate reasons for needing
extra time on an assignment, you can grant extensions which will delay the 
deadline and final submission date for those student. Extensions are in units of
full days.</li>
</ul>
</p>
<p>By default, a student's grade on an assessment is the sum of their scores on
each problem. This behavior can be overwritten in an 
<a href="/detailed/assessment/installAssessment.html">Assessment Configuration
File</a> to do anything you'd like. For example, you could weigh certain 
problems differently, or curve scores up/down by a percentage.</p>

<p>Category Averages by default average the assessments in a category and 
Course Averages by default average the categories. Both of these functions are 
controlled by the Course Configuration file [LINK TO HOW TO DO THIS] and can be 
overwritten to do have any behavior you'd like. For example, you could weigh 
different categories differently, or count certain assessments as extra credit. 
</p>

<h2><a name="other">Other capabilities</a></h2>