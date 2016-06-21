<p>Assessments in Autolab are defined as a single submission set. Labs, Exams, Quizzes, and Homeworks are all Assessments.


They're built around an Assessment Configuration File, Handout files, Writeup Files, a Handin 
File, and Problems.

The behavior of an assessment is defined by a configuration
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
