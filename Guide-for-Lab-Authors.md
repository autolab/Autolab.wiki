<h1>7/4/16: This document is currently being updated.</h1>

This guide explains how to create autograded programming assignments (labs) for the Autolab system. 

<h2>Writing Autograders</h2>

An <i>autograder</i> is a program that takes a student's work as input, and generates some quantitative assessment of that work as output. The student's work consists of one or source files written in an arbitrary programming language. 
The autograder processes these files and generates arbitrary text lines on <kbd>stdout</kbd>. The last text line on <kbd>stdout</kbd> must be a JSON string, called an <i>autoresult</i>, that assigns an autograded score to one or more problems, and optionally, generates the scoreboard entries for this submission.

The JSON autoresult is a <kbd>scores</kbd> hash that assigns a numerical score to one or more problems, and an optional <kbd>scoreboard</kbd> array that provides the scoreboard values for this submission. For example, 
<pre>
{"scores": {"Prob1": 10, "Prob2": 5}}
</pre>
assigns 10 points to "Prob1" and 5 points to "Prob2". The names of the problems must exactly match the names of the problems for this lab on the Autolab web page. If you used the Autolab web page to configure a scoreboard for this lab with three columns called "Prob1", "Prob2", and "Total", then the autoresult would be
<pre>
{"scores": {"Prob1": 10, "Prob2": 5}, "scoreboard": [10, 5, 15]}
</pre>
