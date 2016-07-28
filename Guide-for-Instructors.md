This document provides instructors with a brief overview of the basic ideas and capabilities of the Autolab system:

<p><b>Users.</b>
<i>Users</i> are either <i>instructors</i>, <i>course assistants</i>, or <i>students</i>. Instructors have full permissions. Course assistants are only allowed to enter grades. Students see only their own work. Each user is uniquely identified by their email address. You can change the permissions for a particular user at any time. Note that some instructors opt to give some or all of their TAs instructor status.</p>

<p><b>Roster.</b> The <i>roster</i> holds the list of users. You can add and remove users one at a time, or in bulk by uploading a CSV file in the general Autolab format:
<pre>
Semester,email,last_name,first_name,school,major,year,grading_policy,courseNumber,courseLecture,section
</pre>
or the CMU S3 format
<pre>
"Semester","Course","Section","Lecture","Mini","Last Name","First Name","MI","AndrewID","Email","College","Department",...
</pre>
For the bulk upload, you can choose to either: 
<ol>
<li> <b>add</b> any new students in the roster file to the Autolab roster, or to </li>
<li> <b>update</b> the Autolab roster by marking students missing from roster files as <i>dropped</i>.</li> 
</ol>
<p>
Instructors and course assistants are never marked as dropped. User accounts are never deleted. Students marked as dropped can still see their work, but cannot submit new work and do not appear on the instructor gradebook.</p>

<p>Once a student is added to the roster for a course, then that course becomes visible to the student when they visit the Autolab site. A student can be enrolled in an arbitrary number of Autolab courses. </p>

</p>
 
<p>
<b>Assessments (labs).</b> An <i>assessment</i> (<i>lab</i>) 
is broadly defined as a submission set; it is anything that
your students make submissions (handins) for. This could be a programming assignment, a
typed homework, or even an in-class exam. You can create labs from scratch, or reuse them from previous semesters.
See the companion [[Guide for Lab Authors]] for info on writing and installing labs. </p>

<p><b>Assessment categories.</b> You can tag each assessment with an arbitrary user-defined <i>category</i>, e.g., "Labs", "Exams", "Homeworks".</p>

<p>
<b>Autograding and scoreboards.</b> Labs can be <i>autograded</i> or not, at your disrcretion. When a student submits to an autograded lab, Autolab runs an <i>autograder</i> program that assigns scores to one or more problems associated with the lab. Autograded labs can have an optional <i>scoreboard</i> that shows (anonymized) results in real-time. See the companion [[Guide for Lab Authors]] for details on writing autograded labs with scoreboards.</p>

<p>
<b>Important dates.</b> A lab has a <i>start date</i>, <i>due date</i>, <i>end date</i> and <i>grading deadline</i>. The link to a lab becomes visible to students after the start date (it's always visible to instructors). Students can submit until the due date without penalty or consuming grace days. Submission is turned off after the end date. Grades are included in the gradebook's category and course averages only after the grading deadline.</p>

<p>
<b>Handins.</b> Once an assessment is live (past the start date), students can begin submitting handins, where each handin is a single file, which can be either a text file or an archive file (e.g., mm.c, handin.tar).</p>

<p> <b>Penalties and extensions.</b> You can set penalties for late handins, set hard limits on the number of handins, or set soft limits that penalize excessive handins on a sliding scale. You can also give a student an <i>extension</i> that
extends the due dates and end dates for that student. </p>

<p>
<b>Grace days.</b> Autolab provides support for a late handin policy based on <i>grace days</i>. Each
student has a semester-long budget of grace days that are automatically applied if they handin after the due date.
Each late day consumes one of the budgeted grace days. The Autolab system keeps track of the number of grace days that have been used by each student to date. If students run out of grace days and handin late, then there
is a fixed late penalty (possibly zero) that can be set by the instructor. </p>

<p>
<b>Problems.</b> Each lab contains at least one <i>problem</i>, defined by the instructor, with some point value. Each problem has a name (e.g., "Prob1", "Style") that is unique for the lab (although different labs can have the same problem names). </p>

<p>
<b>Submissions.</b> Once an assessment is live (past the start date), students can begin making submissions (handins),  where each submission is a single file. </p>

<p>
<b>Grades.</b> <i>Grades</i> come in a number of different forms:
<ul>
<li><i>Problem scores:</i> These are scalar values (possibly negative) assigned per problem per submission, either manually by a human grader after the end date, or automatically by an autograder after each submission. Problem scores can also be uploaded (imported) in bulk from a CSV file. </li>

<li><i>Assessment raw score:</i> By default, the raw score is the sum of the individual problem scores, before 
any penalties are applied. You can override the default raw score calculation. See below.</li>

<li><i>Assessment total score:</i> The total score is the sub score, plus any late penalties, plus any tweaks.</li>

<li><i>Category averages:</i> The average for a particular student over all
assessments in a specific instructor-defined category such as "Labs, "Exams".
By default the category average is the arithmetic mean over all assessment total scores, but it can be overwritten.
See below.</li>

<li><i>Course Average:</i> A course average is the highest and final average
possible for a student. By default the course average is the arithmetic mean
over all category averages, but it can be overridden.
See below.</li>
</ul>
</p>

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
<li>Provides an interface for manually entering problem scores (and problem feedback) for the most recent submmission from each student. </li>
<li>Provides an interface for viewing and annotating the submitted code.</li>
<li>Displays the problem scores for the most recent submission for each student, summarizes any late penalties, and computes the total score.</li>
<li>Provides a link to each student's handin history.</li>
</ul>

<p>
<b>Gradebook.</b> The <i>gradebook</i> comes in two forms. The <i>student gradebook</i> displays the 
grades for a particular student, including total scores for each assessment, category averages, and the course average. The <i>instructor gradebook</i> is a table that displays the grades for the most recent submission of each student, including assessment total scores, category averages and course average. 

<p>
For the gradebook calculations, submissions are 
classified as one of three types: "Normal", "No Grade" or "Excused". A "No
Grade" submission will show up in the gradebook as NG and a zero will be used
when calculating averages. An "Excused" submission will show up in the
gradebook as EXC and will not be used when calculating averages.</p>

<p>
<b>Releasing grades.</b>
Manually assigned grades are by default not released, and therefore not visible to
students. You can release grades on an individual basis while grading, or
release all available grades in bulk by using the "Release all grades" option. You can also reverse this
process using the "Withdraw all grades" option. 
</p>

