The <i>Autolab service</i> runs on a <i>front end host</i> and a cluster of 10 <i>back
end autograding hosts</i>. Each host runs Linux and is part of the
<kbd>ics.cs.cmu.edu</kbd> domain. The front end host is

<kbd>greatwhite</kbd>. The backend hosts are
<kbd>megamouth</kbd>, 
<kbd>nurseshark</kbd>,
<kbd>pygmyshark</kbd>,
<kbd>rivershark</kbd>,
<kbd>roughshark</kbd>,
<kbd>milkshark</kbd>,
<kbd>reefshark</kbd>,
<kbd>sandshark</kbd>,

<kbd>sawshark</kbd>, and 
<kbd>tigershark</kbd>.
</p>

<p> The Autolab service consists of a <i>front end</i> and a <i>back
end</i>.  The <i>front end</i> consists of an Apache Web server, a
Ruby on Rails application framework, and a MySQL database. 
The front end provides
the gradebook service and can request autograding services from the
backend.  </p>

<p> The front end code runs on <kbd>greatwhite</kbd>
out of AFS in <kbd>/afs/cs/academic/autolab/autolab2.</kbd> </p>

<p> Each time a student submits their work, Autolab provides the
option to autograde that submission and record the score in the
gradebook.  Because student submissions are untrusted code, Autolab
performs the autograding on virtual machines in a private
network. Each autograding job runs in its own unique virtual machine
instance, which is then discarded.</p>

<p>The back end provides the actual autograding service. It
consists of the <i>Tango</i> and <i>Tashi</i> services.  Tango is an
autograding job scheduling service written in Python.  Tashi is a
virtual machine management system, also written in Python. The Tango
service autogrades student submissions on virtual machines running on
the back end hosts. It accepts autograding job requests from the front
end in the form of Thrift RPC calls. The Tashi service provides
functions for creating, destroying, and listing virtual machines. It
accepts calls from Tango in the form of Python RPyC calls.  </p>

<p>Tango runs on <kbd>greatwhite</kbd>. Tashi runs on both <kbd>greatwhite</kbd>
and the backend hosts. 
</p>

<p>
Currently, production autograding is handled by <kbd>megamouth</kbd>,
<kbd>nurseshark</kbd>, <kbd>pygmyshark</kbd>, <kbd>rivershark</kbd>,
and <kbd>roughshark</kbd>. The other backend machines are used for testing
and development.

</p>
