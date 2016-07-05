<h1>7/4/16: This document is currently being updated.</h1>

This guide explains how to create autograded programming assignments (labs) for the Autolab system. 

<h2>Writing Autograders</h2>

An <i>autograder</i> is a program that takes a student's work as input, and generates some quantitative evaluation of that work as output. The student's work consists of one or source files written in an arbitrary programming language. 
The autograder processes these files and generates arbitrary text lines on <kbd>stdout</kbd>. The last text line on <kbd>stdout</kbd> must be a JSON string, called an <i>autoresult</i>, that assigns an autograded score to one or more problems, and optionally, generates the scoreboard entries for this submission.

The JSON autoresult is a <kbd>scores</kbd> hash that assigns a numerical score to one or more problems, and an optional <kbd>scoreboard</kbd> array that provides the scoreboard values for this submission. For example, 
<pre>
{"scores": {"Prob1": 10, "Prob2": 5}}
</pre>
assigns 10 points to "Prob1" and 5 points to "Prob2" for this submission. The names of the problems must exactly match the names of the problems for this lab on the Autolab web site. Not all problems need to be autograded. For example, there might be a problem for this assessment called "Style" that you grade manually after the due date. 

<p>
If you used the Autolab web page to configure a scoreboard for this lab with three columns called "Prob1", "Prob2", and "Total", then the autoresult might be: 
<pre>
{"scores": {"Prob1": 10, "Prob2": 5}, "scoreboard": [10, 5, 15]}
</pre>
By convention, an autograder accepts an optional <kbd>-A</kbd> command line argument that tells it to emit the JSON autoresult. So if you run the autograder outside of the context of Autolab, you can hide the JSON autoresult by calling the autograder without the <kbd>-A</kbd> argument.

<p>
One of the nice properties of Autolab autograders is that they can be written and tested offline, without requiring any interaction with Autolab. Writing autograders is not easy, but the fact that they can developed offline allows you to develop and test them in your own familiar computing environment. 

<p>
After you've written and tested the autograder, you then use the Autolab web site to create the autograded lab. Autolab supports creating new labs from scratch, or reusing labs from previous semesters. We'll describe each of these in turn.

<h2>Creating an Autograded Lab from Scratch</h2>

<b>Step 1: Create new lab.</b> 
Create a new lab by clicking the "Install Assessment" button and choosing "Option 1: Create a New Assessment from Scratch." For assessment <i>foo</i>, this will create a <i>lab directory</i> in the Autolab file hierarchy called <kbd>courses/foo</kbd>. This initial directory contains a couple of text files and a <kbd>handin</kbd>. You should never modify any of these. 

<b>Step 2: Configure the Lab.</b>
Using the "Edit Assessment" page, turn on autograding for this lab by selecting "Add Autograder." You will be asked for the name of the image to be used for autograding this lab. Depending on how Autolab was installed, this will be either a Docker image (default) or an AWS image. Autolab is distributed with a default Docker image for Ubuntu that contains many commonly used packages. If your class needs different software, then you will need to update the default image or create a new one. 
<p>
If you want a scoreboard, you should select "Add Scoreboard,", which will allow you to specify the number of columns and their names. The "Add Scoreboard" page contains a tutorial on how to do this. 
<p>
You'll also need to define the names and point values for all the problems in this lab, including the autograded ones. 


For each autograded lab, Autolab expects two files:
<ul>
<li><kbd>autograde-Makefile</kbd> 




