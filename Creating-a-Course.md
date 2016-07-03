Here are the steps to create a new course in Autolab:
<ul>
<li> Step 1: Create a new private directory in your AFS course directory
called <kbd>autolab</kbd>. For example
<pre>
    /afs/cs/academic/class/15999-f12/private/autolab
</pre>

<li>Step 2. Go to the <kbd>autolab</kbd> directory, and run the following
commands to give Autolab access:
<pre>

    linux> cd private/autolab
    linux> fs sa . academic.autolab rlidwk
    linux> fs sa . academic:admin.autolab rlidwk 
</pre>

<li>Step 3. Copy the Autolab config file
template <a href="course.rb"> <kbd>course.rb</kbd></a> to
your <kbd>autolab</kbd> directory. This is a Ruby module containing
functions that you will write to control the way that course and
assignment averages are computed on the gradebook. There is detailed
documentation on this document located <a
href="http://greatwhite.ics.cs.cmu.edu/detailed/course/config.html">here</a>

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
