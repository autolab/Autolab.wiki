<p>
Autolab is hosted in CMU's AFS file system within the CS.CMU.EDU realm.  Access
is via your Kerberous account.  Because we operate out of the CS.CMU.EDU realm
you will need CS tickets to access the Autolab files.  If your account is
@cs.cmu.edu then you already have this.  @andrew.cmu.edu accounts will need to
first run
<pre>
$ aklog CS.CMU.EDU
</pre>
</p>

<p>
Autolab itself runs on a service principal <font
face=monospace>academic.autolab</font> and is authenticated via a keytab. 
</p>

The following PTS groups are used to controll access for human users:
<ul>
<li><b>academic:admin.autolab</b> The administration group. This group has
access to the production directory of Autolab. </li>
<li><b>academic:developer.autolab</b> The developer group.  This group has
permission to check out and check in code to the development repositories. </li>
</ul>

<p>
Checking the membership of a group can be done (from an Andrew server) with:
<pre>
$ pts membership academic:developer.autolab -cell CS.CMU.EDU

</pre>
</p>

<p>
You can add an account to a group with:
<pre>
$ pts adduser newdev@andrew.cmu.edu academic:developer.autolab -cell CS.CMU.EDU
</pre>
</p>

<p>
You can remove an acount from a group with:
<pre>
$ pts removeuser baddev@andrew.cmu.edu academic:developer.autolab -cell CS.CMU.EDU
</pre>
</p>

<p>
<b>Access to Greatwhite.</b> The Autolab frontend machine is <kbd>greatwhite.ics.cs.cmu.edu</kbd>. Access is limited to Autolab
developers and course staff. 

<p> To add a new user on greatwhite, use the <font
face=monospace>visudo</font> command to modify the
<kbd>AllowUsers</kbd> field in <kbd>/etc/ssh/sshd_config</kbd>,
followed by <kbd>service sshd restart</kbd> make the change take
effect.

</p>

</p>
Root control of greatwhite is with <font face=monospace>sudo</font>.  Use the
<font face=monospace>visudo</font> command to edit the sudoers file.  Root
access should (of course) be <b>extremely</b> limited.  
</p>

<p>
Access to other local files on greatwhite is controlled with the <font
face=monospace>autolabDev</font> group.  The <font face=monospace>usermod</font>

command can be used to add and remove a user from groups:
<pre>
$ sudo usermod -a -G autolabDev userid
</pre>
</p>