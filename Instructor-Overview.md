Autolab has three major components that Instructors will interact with: Users,
Assessments, and Grades.  

<h3>Users</h3>
<p>Users are either Instructors, Course Assistants, or Students. Course 
Assistants have privileges to assign grades on assignments but not to edit any
configuration data. Instructors have full permissions over their course.<p> 
<p>When you request a course on Autolab, we will create an account for yourself
with Instructor privileges.</p>

<h3>Assessments</h3>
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
