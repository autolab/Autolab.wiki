This document is for instructors who are using Autolab for their courses.  
<p>Anything CMU-specific is denoted "[CMU only]."</p>

<h2>Requesting a Course on Autolab [CMU only]</h2>

<b>Step 1: Request your Autolab course.</b>  Send mail to `autolab-help@andrew.cmu.edu`.  Please include course number, course name, semester, your Andrew ID, and the Andrew IDs of other instructors or TAs (optional, since you can add them later yourself). The facilities staff will create an Autolab-enabled course directory in AFS, e.g., `/afs/cs/academic/class/15213-f16/autolab`, add your course to Autolab, and send you a confirmation email.

<b>Step 2: Configure your course.</b>
Configure your course by visiting `https://autolab.andrew.cmu.edu`. There you can edit your course settings, upload your roster using the S3 CSV roster file, create accounts for your TAs, and create assessments. 

<h2>Overview</h2>
This section is an overview of the basic ideas and capabilities of Autolab. Later sections will elaborate.

<p><b>Users.</b>
<i>Users</i> are either <i>instructors</i>, <i>course assistants</i>, or <i>students</i>. Instructors have full permissions. Course assistants are only allowed to enter grades. Students see only their own work. Each user is uniquely identified by their email address.</p>

<p><b>Roster.</b> The <i>roster</i> holds the list of users. You can add and remove users one at a time, or in bulk by uploading a CSV file in the CMU S3 format. For the bulk upload, you can choose to either add the students in the S3 CSV file to the current roster, or to update the Autolab roster by marking students missing from the CSV roster as <i>dropped</i>. User accounts are never deleted. Students marked as dropped can still see their work, but cannot submit new work and do not appear on the gradebook.</p> 

<p><b>Assessments (labs).</b> An <i>assessment</i> (<i>lab</i>) 
is broadly defined as a submission set; it is anything that
your students make submissions (handins) for. This could be a programming assignment, a
typed homework, or even an in-class exam. You can create labs from scratch, or reuse them from previous semesters.
</p>
<p>

<p><b>Assessment categories.</b> You can assign an assessment to an arbitrary user-defined <i>category</i>, e.g., "Labs", "Exams", "Homeworks").

<p>
<b>Autograding and scoreboards.</b> Labs can be <i>autograded</i> or not. When a student submits to an autograded lab, Autolab runs an <i>autograder</i> program that assigns scores to one or more problems associated with the lab. Autograded labs can have an optional <i>scoreboard</i> that shows (anonymized) results in real-time. See the companion [[Guide for Lab Authors]] for details on writing autograded labs with scoreboards.<p>

<p>
<b>Important dates.</b> A lab has a <i>start date</i>, <i>due date</i>, and <i>end date</i>. The link to a lab becomes visible to students after the start date (it's always visible to the instructor). Students can submit until the due date without penalty. Submission is turned off after the end date.</p>

<p>
<b>Handins.</b> Once an assessment is live (past the start date), students can begin submitting handins, where each handin is a single file, which can be either a text file or an archive file (e.g., .tar, .gzip).

<p> <b>Penalties and extensions.</b> You can set penalties for late handins, set hard limits on the number of handins, or set soft limits that penalize excessive handins on a sliding scale. You can also give a student an <i>extension</i> that
extends the due dates and end dates for that student. 

<p>
<b>Grace days.</b> Autolab provides support for a late handin policy based on <i>grace days</i>. Each
student has a semester-long budget of grace days that are automatically applied if they handin after the due date.
Each late day consumes one of the budgeted grace days. The Autolab system keeps track of the number of grace days that have been used by each student to date. If students run out of grace days and handin late, then there
is a fixed late penalty (possibly zero) that can be set by the instructor. 

<p>
<b>Problems.</b> Each lab contains at least one <i>problem</i>, defined by the instructor, with some point value. Each problem has a name (e.g., "Prob1", "Style") that is unique for the lab (although different labs can have the same problem names). 

<p>
<b>Submissions.</b> Once an assessment is live (past the start date), students can begin making submissions (handins),  where each submission is a single file. 

<p>
<b>Grades.</b> <i>Grades</i> come in a number of different forms:
<ul>
<li><i>Problem scores:</i> These are scalar values (possibly negative) assigned per problem per submission, either manually by a human grader after the end date, or automatically by an autograder after each submission. Problem scores can also be uploaded (imported) in bulk from a CSV file. </li>

<li><i>Assessment raw score:</i> By default, the raw score is the sum of the individual problem scores, before 
any penalties are applied. You can override the default raw score calculation. See the [[Guide for Lab Authors]] for details [TODO].</li>

<li><i>Assessment total score:</i> The total score is the sub score, plus any late penalties, plus any tweaks.

<li><i>Category averages:</i> The average for a particular student over all
assessments in a specific instructor-defined category such as "Labs, "Exams".
By default the category average is the arithmetic mean over all assessment total scores, but it can be overwritten.
See the [[Guide for Lab Authors]] for details [TODO].</li>
</li>

<li><b>Course Average:</b> A course average is the highest and final average
possible for a student. By default the course average is the arithmetic mean
over all category averages, but it can be overwritten.
See the [[Guide for Lab Authors]] for details [TODO].</li>
</li>
</ul></p>

Submissions can be
classified as one of three types: "Normal", "No Grade" or "Excused". A "No
Grade" submission will show up in the gradebook as NG and a zero will be used
when calculating averages. An "Excused" submission will show up in the
gradebook as EXC and will not be used when calculating averages.</p>


<p>
<b>Handin history.</b> For each lab, students can view all of their submissions, including any source code, and the problem scores, penalties, and total scores associated with those submissions, via the <i>handin history</i> page.

<p>
<b>Gradesheet.</b> The <i>gradesheet</i> (not to be confused with the <i>gradebook</i>) is the workhorse grading tool. Each assessment has a separate gradesheet with the following features:
<ul>
<li>Provides an interface for manually entering problem scores (and problem feedback) for the most recent submmission from each student. 
<li>Provides an interface for viewing and annotating the submitted code.
<li>Displays the problem scores for the most recent submission for each student, summarizes any late penalties, and computes the total score.
<li>Provides a link to each student's handin history.
</ul>

<p>
<b>Gradebook.</b> The <i>gradebook</i> comes in two forms. The <i>student gradebook</i> displays the 
grades for a particular student, including total scores for each assessment, category averages, and the course average. The <i>instructor gradebook</i> a table that displays the grades for the most recent submission of each student, including assessment total scores, category averages and course average. 

<p>
For the gradebook calculations, submissions are 
classified as one of three types: "Normal", "No Grade" or "Excused". A "No
Grade" submission will show up in the gradebook as NG and a zero will be used
when calculating averages. An "Excused" submission will show up in the
gradebook as EXC and will not be used when calculating averages.</p>



<p>Student Grades are by default not released, and therefore not visible to
students. You can release grades on an individual basis while grading, or
release all available grades by using the "Release All Graded" button on the
Gradesheet View.</p>

