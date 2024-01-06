## Table of Contents
<a href='#system-overview'>System Overview</a><br>
<a href='#roles'>Roles</a><br>
<a href='#privileges-and-acess-control'>Privileges and Acess Control</a><br>
<a href='#paths-of-important-files'>Paths of Important Files</a><br>
<a href='#becoming-a-new-front-end-developer'>Becoming a new Front End Developer</a><br>
<a href='#developing-for-the-autolab-front-end'>Developing for the Autolab Front End</a><br>
<a href='#scripting-for-the-front-end'>Scripting for the Front End</a><br>
<a href='#the-back-end'>The Back End</a><br>
<a href='#web-services'>Web Services</a><br>
<a href='#network-services'>Network Services</a><br>
<a href='#database-service'>Database Service</a><br>
<a href='#tango-service'>Tango Service</a><br>
<a href='#tashi-service'>Tashi Service</a><br>
<a href='#autograding-service'>Autograding Service</a><br>
<a href='#managing-the-system'>Managing the System</a><br>
<a href='#help-my-assignment-didnt-get-graded---how-to-debugthe-backend'>Debugging the Backend</a><br>

<h2>System Overview</h2>
<ul>
   <li>Hardware: Frontend host, Autograding hosts, public network, private network
   <li>Storage: MySqL DB, NFS file system, AFS file system, FE local filesystem
   <li>Software: Web server, Tango, Tashi, VM images
</ul>The remainder of the document describes these different components and how
they work together.

<h2>Roles</h2>
<ul>
<li><b>Principal</b>: Manage the project in terms of overall vision and mission.
The Principal is responsible for selling Autolab to clients and communicating
the needs of potential clients to the Lead Developer.</li>
<li><b>Lead developer</b>: Manage the development team and maintain a clear
understanding of the current and future states of the project.  The Lead
Developer should also check over all code submitted by other developers and
should be the only developer to push changes into production. </li>
<li><b>Developer</b>: Develop new features, find/fix bugs, optimize existing
features.  </li>
<li><b>System Administrator</b>: Manage the physical systems and daemon
processes.  Including Web Server, Database Server, NFS file share, Tango, Tashi,
and networking.</li>
</ul>
Developers need @ANDREW.CMU.EDU accounts, the Lead Developer and System
Administrator should have @CS.CMU.EDU accounts as well.


<h2>Privileges and Acess Control</h2>
Autolab is hosted in CMU's AFS file system within the CS.CMU.EDU realm.  Access
is via your Kerberous account.  Because we operate out of the CS.CMU.EDU realm
you will need CS tickets to access the Autolab files.  If your account is
@cs.cmu.edu then you already have this.  @andrew.cmu.edu accounts will need to
first run
<pre>
$ aklog CS.CMU.EDU
</pre>


Autolab itself runs on a service principal <font
face=monospace>academic.autolab</font> and is authenticated via a keytab.

The following PTS groups are used to controll access for human users:
<ul>
<li><b>academic:admin.autolab</b> The administration group. This group has
access to the production directory of Autolab. </li>
<li><b>academic:developer.autolab</b> The developer group.  This group has
permission to check out and check in code to the development repositories. </li>
</ul>

Checking the membership of a group can be done (from an andrew server) with:
<pre>
$ pts membership academic:developer.autolab -cell CS.CMU.EDU
Members of academic:developer.autolab (id: -4799) are:
  d
  h
  h@andrew.cmu.edu
  k@andrew.cmu.edu
  r@andrew.cmu.edu
  a@andrew.cmu.edu
</pre>

You can add an account to a group with:
<pre>
$ pts adduser newdev@andrew.cmu.edu academic:developer.autolab -cell CS.CMU.EDU
</pre>

You can remove an acount from a group with:
<pre>
$ pts removeuser baddev@andrew.cmu.edu academic:developer.autolab -cell CS.CMU.EDU
</pre>

<b>Greatwhite Login Access and Local File Permissions.</b>
<p>
The Autolab frontend machine is <kbd>greatwhite.ics.cs.cmu.edu</kbd>. Access is limited to Autolab
developers and course staff.
</p>

<p>
Root control of greatwhite is with <font face=monospace>sudo</font>.  Use the
<font face=monospace>visudo</font> command to edit the sudoers file.  Root
access should (of course) be <b>extremely</b> limited.  

Access to other local files on greatwhite is controlled with the <font
face=monospace>autolabDev</font> group.  The <font face=monospace>usermod</font>
command can be used to add and remove a user from groups:
<pre>
$ sudo usermod -a -G autolabDev userid
</pre>
</p>

<p>
To add a new user on greatwhite, use the
<font face=monospace>visudo</font> command to
modify the <kbd>AllowUsers</kbd> field in
<kbd>/etc/ssh/sshd_config</kbd>.
</p>




<h2>Paths of Important Files</h2>

<ul>
<li><b>Production code</b>:
	<ul>
	<li><i>Autolab2 Website</i>: <font face="monospace">
	/afs/cs.cmu.edu/academic/autolab/autolab2</font></li>
	<li><i>Tango</i>: <font face="monospace"> /usr/share/tango </font></li>
	<li><i>Tashi</i>: <font face="monospace"> /usr/share/tashi </font></li>
	</ul></li>
<li><b>Git Master repository</b> <font face="monospace">
/afs/cs.cmu.edu/academic/autolab/repositories/autolab2</font>
</li>
<li><b>Logs</b>
	<ul>
	<li><i>Web Server</i>: <font face="monospace">
	/afs/cs.cmu.edu/academic/autolab/autolab2/log/{access,error} </font></li>
	<li><i>Autolab</i>: <font face="monospace">
	/afs/cs.cmu.edu/academic/autolab/autolab2/log/production.log</font></li>
	<li><i>Tango</i>: No Log!</li>
	<li><i>Tashi Clustermanager</i>: <font face="monospace">
	/var/log/clustermanager.log</font></li>
	<li><i>Tashi Nodemanagers</i>: <font face="monospace">
	/var/log/nodemanager.log </font></li>
	</ul>
<li><b>Virtual machine images</b>:  Virtual machine images for tashi are stored
in <font face="monospace">/raid/tashi/images</font>.  </li>
<li><b>Management tools/utilities</b>:  All scripts and paths are from
greatwhite.  Files in <font face="monospace">/raid/</font> are available on all
machines in the cluster under <font face="monospace">/mnt/nfs/</font>.
	<ul>
	<li><font face="monospace"> /usr/share/tango/tango/startTangoAFS.sh </font>:
	This script is used to start tango using the autolab service principle so it
	can access the handin files. </li>
	<li><font face="monospace"> /etc/init.d/httpd </font> : Apache control
	script. use just like any other daemon control script. </li>
	<li><font face="monospace"> /etc/init.d/mysqld </font> : MySQL control
	script, use just like any other daemon control script. </li>
	<li><font face="monospace"> /root/FISH.dynamic.dns.net.cs.cmu.edu </font>:
	The DNS key to control the *.fish.ics.cs.cmu.edu domain. This is how we do
	things like unofficial.fish.ics.cs.cmu.edu, and once day can give students
	customized domain names for their virtual machines.  </li>
	<li><font face="monospace"> /root/aa.keytab </font>: This is the autolab
	keytab file used to get tokens in the autolab service principal. </li>
	<li><font face="monospace"> /raid/scripts/wipeLo.sh </font> : Used to remove
	all the open loopback devices. This isn't something you should use, as it
	will majorily break tango. Only run this script if you have to manually
	restart Tango and things are not working. </li>
	<li><font face="monospace"> /raid/scripts/destroyAll.sh </font> : Used to
	destroy all active virtual machines in Tashi. Don't use this if you are not
	really sure what you're doing. </li>
	<li><font face="monospace"> /raid/scripts/launch.sh </font> : Outline script for
	launching a virtual machine for testing purposes. Run this from one of the
	backend grading machines (not greatwhite). </li>
	<li><font face="monospace"> /raid/scripts/mountDiskImage.sh </font> : Will
	mount and chroot into a virtual machine hard drive. You might have to modify
	this script depending on the exact image that you're using. Read the
	DOCUMENTATION ON BUILDING A VIRTUAL MACHINE for more information on this. </li>
	<li><font face="monospace"> /raid/scripts/iptables-base-set </font> : The
	baseset of rules for a nodemanager's iptables firewall.  Read the networking
	section below for more information. </li>
	<li><font face="monospace"> tashi-client.py </font> : Frontend script to
	interact directly with the Tashi clustermanager. This is a great first step
	for any and all inquries into Tashi. </li>
	</ul>
</li>
</ul>

<h2>Becoming a new Front End Developer</h2>
[[images/repositoryStructure.png]]
<p>Development for the front end is done through individual development servers
for each developer. Each developer pulls code down from the master repository
into their development repository, commits changes, then will push back up to
master when they are done.  The Lead Developer will then review changes and push
changes from the master respository down to the production repository.  </p>

<p>You need to be in the <font
face="monospace">academic:developer.autolab</font> pts group to access the
master repository. Email <a
href="mailto:autolab-dev@andrew.cmu.edu" >autolab-dev@andrew.cmu.edu</a> and the
right person will get the email. You can find out if you are in the pts group
with </p>
<pre>
$ pts membership hpitelka -cell CS.CMU.EDU
</pre>

<p>Once you are in the pts group, create your repository by executing:</p>

<pre>
$ git clone /afs/cs.cmu.edu/academic/autolab/repositories/autolab2 autolab2
</pre>

<p>This will create a directory 'autolab2' which will contain the current checkout
of the autolab source code. This is not an open source project, please make sure
the directory is locked down and do not share the code publically. </p>

<p>Initalize your development environment with</p>
<pre>
$ git pull
$ rake db:create
$ rake db:migrate
</pre>

<p>Now, you could load up your development server and hop into autolab right
now, but it wouldn't let you do much, since there are no courses, and no users
(since users belong to courses!).  Let's create a course and a user first.  Load
up the development console  and issue the following commands. Things in bold are
what you should type, but you should make them more interesting. </p>

<pre>
$ <b>script/console </b>
Loading development environment (Rails 2.3.8)
>> <b>c = Course.new(:name=>"devCourse",:semester=>"s11",:late_slack=>0,:grace_days=>0,
:late_penalty=>0,:display_name=>"Development Course",:start_date=>Time.now(),
:end_date=>Time.now())</b>
=> #&lt;Course id: nil, name: "devCourse", semester: "s11", late_slack: 0,
grace_days: 0, late_penalty: 0.0, display_name: "Development Course",
start_date: "2011-05-02 00:47:39", end_date: "2011-05-02 00:47:39", disabled:
false&gt;
>> <b>c.save()</b>
=> true
>>
</pre>

<p>If <font face=monospace >c.save()</font> comes back false, you can type <font
face=monospace> c.errors()</font> to see what was wrong, the errors are fairly
english.  That will create a course. Now, we'll create a user account for you
<i>(obviously use your own user information)</i></p>

<pre>
>> <b>u = c.users.new(:first_name=>"Hunter",:last_name=>"Pitelka",
:andrewID=>"hpitelka",:school=>"SCS",:major=>"CS",:year=>4,:lecture=>1,
:section=>"Instructor",:email=>"hpitelka@andrew.cmu.edu",:instructor=>true,
:nickname=>"nicoleH")</b>
=> #&lt;User id: nil, first_name: "Hunter", last_name: "Pitelka", andrewID:
"hpitelka", school: "", major: "", year: nil, lecture: nil, section: "",
grade_policy: "", course_id: 8, email: "hpitelka@andrew.cmu.edu", created_at:
nil, updated_at: nil, instructor: false, administrator: false, dropped: false,
nickname: "nicoleH", course_assistant: false, tweak: 0.0&gt;
>> <b>u.save()</b>
=> true
</pre>

<p>You now have a user account and belong to a course.  The course needs a
directory for assessments to be stored in, go ahead and create that.  The name
of the directory needs to be the same thing as your course's name.</p>
<pre>
$ mkdir courses
$ mkdir courses/devCourse
</pre>

<p>You will also need to create other directories which are course-dependent.
<ul>
<li><b>gradebooks</b> will store the course gradebooks</li>
<li><b>assessmentConfig</b> will store the configuration files for courses.</li>
<li><b>log</b> will store the log files</li>
</ul>

After creating the directories, you will not need to modify them again.</p>

<p> You can now load up your
development web server and log into Autolab. Each developer needs to use a
different port to use their development server.  The Lead Developer always has
port 3000. Feel free to coordinate with the other developers, or pick something
random and just cross your fingers</p>

<pre>
linux> script/server -p [port]
</pre>

<p>
Notice that the server <i>must</i> must be started from the main autolab
directory because the autolab pages uses pathnames that are relative to the
main directory. In particular,
<pre>
linux> cd script
linux> ./server -p [port]
</pre>
will not work.
</p>

<p>You can now point a web browser to <font face=monospace
>autolab.cs.cmu.edu:[port]</font> and log into your development account with the
user account you just created. During development the server will automatically
reload on each request, this slows things down a bit, but allows for a much
cleaner development cycle.  Most developers prefer to leave their development
server running in a screen session while they work. </p>

<h2>Developing for the Autolab Front End</h2>
<p>Once you have setup your development environment, you'll follow the following
lifecycle to make all of your changes. </p>
<ol>
<li>Log into <font face=monospace>greatwhite.ics.cs.cmu.edu</font></li>
<li><font face=monospace>cd</font> into your development directory. </li>
<li>Pull down changes that other developers have pushed up to master, and update
your database if necessary (<i>You'll only need to update your database if you
see any files come in that are db/migrate/*</i>).
<pre>
$ git pull
$ rake db:migrate
</pre>
If the <font face=monospace>git pull</font> complains of any uncommitted changes
in your repository, you'll either need to wipe the changes (use <font
face=monospace> git checkout [filename]</font> to checkout the most recent
version of the file from master) or commit your changes (use <font
face=monospace> git commit [filename]</font> to commit a particular file, or
<font face=monospace> git commit -a</font> to commit all changes in your
repository).  
<li>Now you'll want to restart your development server just because
it's good practice. I like to run mine in a screen session so it stays
running when you log out. But you can run yours in a seperate terminal
if you prefer.  The command to start your development server is
<font face=monospace >script/server -p 3001</font> (3001 is the port number)</li>

<li> Now, you can access your current development site by going to
http://autolab.cs.cmu.edu:3001 and it should ask you for a username.

<li>Make a change to the source code</li>

<li>Debug and test your change to the source code.

<li>A handy <kbd>printf</kbd> equivalent for degugging is the <kbd>log()</kbd> method:
<pre>
  COURSE_LOGGER.log("Hello from method foo. user=#{@user.andrewID}")
</pre>
This will append a line to <kbd>log/<i>course_name</i>.log</kbd> (e.g., <kbd>log/15213-f11.log</kbd>), which you
can view in real-time by running
<pre>
  unix> tail -f <kbd>log/<i>course_name</i>.log</kbd>
</pre>
</li>

<li>Once everything looks good and you like what you've done, it's
time to commit the change. Run `git status` to see what the current
status of your repository is. It should say something like

<pre>
# On branch master
# Changed but not updated:
#   (use "git add &lt;file&gt;..." to update what will be committed)
#
#       modified:   app/views/home/index.html.erb
#
</pre>
This means that that file needs to be commited.  You can either commit
a single file at a time with `git commit [filename]` or you can commit
all changed files with `git commit -a`.  Your favorite text editor
will come up and you should add an informative message about what you
did.</li>

<li>Finally you want to push your change upstream so that I can get
it and push it into production.  But just in case another developer pushed
something while you were working, you'll first want to `git pull` to
pull down any changes.  If there were changes, you'll want to retest
your change to make sure it still works.  Then you can `git push` to
push your change up to the master repository.
</li>

<li>Email <a href="mailto:autolab-dev@andrew.cmu.edu">autolab-dev@andrew.cmu.edu</a>
with a description of your change. The lead developer will push your code to production,
or will inform you of any changes you need to make before your
change can be pushed to production.
</li>
</ol>

<h2>Scripting for the Front End</h2>
<p>Occasionally it will be very useful to be able to run a custom script against
the production database and interact with the live data, either to gain
information or fix a problem.  Luckly there are two very simple ways to do this
with Autolab.  </p>

<p><b>Disclaimer:</b> Following these steps will put you into the production
environment of Autolab with full read-write access.  Don't do anything you're
not sure of, and you might want to backup the database before hand if you're
unsure.  You do need to have autolab-admin@CS.CMU.EDU privelages to do this.
</p>

<ol>
<li><b>The Rails Console:</b> The easiest way to interact with Autolab in
real-time in code is through the Rails Console.  This is a script located in
<font face=monospace>scripts/console</font> that will provide you with a
interactive terminal into the Autolab Database.  From here you can issue any
instruction you would normally put into a controller and it will execute.  To
access the production environment you must specify "production" as the first
argument to the script
<pre>
$ script/console production
Loading production environment (Rails 2.3.8)
>> @user = User.find_by_andrewID("hpitelka")
=> #<User id: 1, first_name: "Hunter", last_name: "Pitelka", andrewID:......
>> @user.submissions.count
=> 25
</pre></li>
<li><b>Loading the Rails Environment</b>: For tasks that you cannot do "live"
or might want to reuse, you can also write a script and load the Rails
Environment inside that script.  Just start your Ruby script with the following
lines:
<pre>
RAILS_ENV = "production"
require File.expand_path('/afs/cs.cmu.edu/academic/autolab/autolab2/config/environment')
</pre>
And then you can freely access the Autolab Environment.  For example, you could
have the following script:
<pre style='color:#d1d1d1;background:#000000;'>RAILS_ENV <span style='color:#d2cd86; '>=</span> <span style='color:#00c4c4; '>"production"</span>
<span style='color:#e66170; font-weight:bold; '>require</span> File<span style='color:#d2cd86; '>.</span>expand_path<span style='color:#d2cd86; '>(</span><span style='color:#00c4c4; '>'/afs/cs.cmu.edu/academic/autolab/autolab2/config/environment'</span><span style='color:#d2cd86; '>)</span>

courses <span style='color:#d2cd86; '>=</span> Course<span style='color:#d2cd86; '>.</span>find<span style='color:#d2cd86; '>(</span>:all<span
style='color:#d2cd86; '>)</span><span style='color:#d2cd86; '>.</span>count<span style='color:#d2cd86; '>(</span><span style='color:#d2cd86; '>)</span>
users <span style='color:#d2cd86; '>=</span> User<span style='color:#d2cd86; '>.</span>find<span style='color:#d2cd86; '>(</span>:all<span
style='color:#d2cd86; '>)</span><span style='color:#d2cd86; '>.</span>count<span style='color:#d2cd86; '>(</span><span style='color:#d2cd86; '>)</span>

<span style='color:#e66170; font-weight:bold; '>puts</span> <span style='color:#00c4c4; '>"Autolab has #{courses} courses and #{users} users"</span>
</pre>
</li>
</ol>


<h2>The Back End</h2>
<p>The Autolab Back end is quite possibly one of the more complex systems you'll
deal with today, it consists of two primary systems with a lot of configuration
holding things up. </p>
<ul>
<li><b>Tango:</b> is the
service that runs and manages autograding jobs for Autolab.  Requests for autograding jobs, student
Virtual Machines, or queries about the state of the cluster come into Tango and
are processed there.  Tango maintains a list of the current jobs on the cluster
and understands how to talk to Tashi, which manages the virtual machines running on the
backend cluster.  </li>

<li><b>Tashi:</b> is an Apache virtualization cluster management system, written in Python,
developed by some folks at CMU and other places. See <a
href="http://incubator.apache.org/tashi/">http://incubator.apache.org/tashi/</a>
for more information.  

<p>
We use a slightly different version of tashi than what is
kept in the public repository. Mostly the following features were added:
	<ul>
	<li><i>Individual VM Firewall Management</i>:  In order to provide a higher
	level of security in our VM cluster, we can individually manage the firewall
	for each virtual machine.  Additionally, because we cannot hand out public
	IP addresses to our virtual machines, we must provide per-VM NAT'ing to
	allow for external access.  </li>
	<li><i>Resume from suspended image</i>: The way we get Virtual Machines to
	boot so quickly is to suspend a single image to a RAM image then
	"resume" multiple images off that single RAM image.  KVM natively supports
	migrating virtual machines using these RAM images, so support was added to
	allow for the second half of a migration to take place while creating a
	new virtual machine.  See the <font face=monospace>resume_source</font> hint
	to the <font face=monospace>createvm</font> command for <font
	face=monospace>tashi-client.py</font>, and the <font
	face=monospace>-incoming</font> flag for <font
	face=monospace>qemu-kvm</font>.  
	<li><i>Hotplug Disk support</i>: The primary method to provide files to a
	resumed Virtual Machine via adding a pci device.  See the <font
	face=monospace>hotDisks</font> hint for the <font face=monospace>createvm</font> command for <font
	face=monospace>tashi-client.py</font>, and the <font
	face=monospace>pci_add</font> command for <font
	face=monospace>qemu</font>.  
	</ul>
</ul>
<p>Tashi controls the networking aspects of the cluster via DNS and DHCP
control. </p>

<h2>Web Services</h2>
Web Services for Autolab are managed by an Apache webserver hosted on
greatwhite.ics.cs.cmu.edu.  The configuration directory is located at <font
face=monospace>/etc/httpd/</font> and the server is controlled by the init
script <font face=monospace>/etc/init.d/httpd</font>.  The webserver runs with
AFS tickets to the autolab service principal in the CS.CMU.EDU realm.  This is
necessary in order for the web server to be able to access files in AFS.  <a
href="http://itservices.stanford.edu/service/afs/sysadmin/userguide/webpages">This
page</a> was some inspiration for how our server is setup.  Authentication to
Autolab is done using mod_pubcookie, See <a
href="http://www.pubcookie.org/">here</a> for more information on mod_pubcookie,
and <a
href="http://www.cmu.edu/computing/doc/web/publish/pubcookie/apache.html">
here</a> for more information how to hook into CMU's Webiso.  The following files are of
importance:
<ul>
<li><i>/etc/init.d/httpd</i>: This script start's and stop's the apache daemon
process. Because Autolab runs inside a PAG group and must renew its Kerberos
tickets every &lt;24 hours, this script is customized to include the following
commands:
<pre>
krbWrapper="export KINIT_PROG='/usr/bin/aklog CS.CMU.EDU'; /usr/local/bin/k5start -t -U -f /root/aa.keytab -l 24h -K 30 --"
#NO_DETACH makes it so that apache stays in the PAG.
OPTIONS="${OPTIONS} -D NO_DETACH "
</pre>
<li><i>/etc/httpd/conf/httpd.conf</i> The primary httpd configuration file. You
should not be changing this. This file configures the connection to
webiso.andrew.cmu.edu </li>
<li><i>/etc/httpd/sites-available/autolab.conf</i> The primary httpd
configuration file for the autolab.cs.cmu.edu domain. This also configures the
SSL certificates. </li>
<li><i>/etc/httpd/conf/ssl.{key,crt}</i> The SSL certificate for
https://autolab.cs.cmu.edu </li>
</ul>

<h2>Network Services</h2>
<ul>
<li><b>DNS</b>: Controls the hostname to IP address translation for virtual
machines.  This service is much more of a convience than actually necessary.  It
is configured out of <font face=monospace>/var/named/*</font> (because that
totally makes sense, right?).  The private key to control DNS is located in
<font face=monospace>/var/named/Kgreatwhite.+157+65165.private</font>.    You
should only be dealing with the .vmNet subdomain, since that is the only
subdomain that the greatwhite DNS server is authoritative for.  You never should
be talking to the DNS server directly, Tashi will handle all of that.  But here is
an example connection to add a virtual machine to the .vmNet subdomain anyways,
because this should be documented.

<pre>
$ <b>nsupdate -k /var/named/Kgreatwhite.+157+65165.key </b>
> <b>server 192.168.1.1 </b>
> <b>update add huntersVM.vmNet 3600 A 192.168.1.200 </b>
> <b>[ctrl+d]</b>
$ <b>nslookup</b>
> <b>server 192.168.1.1</b>
Default server: 192.168.1.1
Address: 192.168.1.1#53
> <b>huntersVM.vmNet</b>
Server:		192.168.1.1
Address:	192.168.1.1#53

Name:	huntersVM.vmNet
Address: 192.168.1.200
</pre>
<li><b>DHCP:</b> Controls the IP address assignment to virtual machines.  This
is necessary only if you are using networking with the virtual machines.  DHCP
is configured out of <font face=monospace>/etc/dhcpd.conf</font>.  The DHCP
server should only ever be set to run on <font face=monospace>eth1</font> or SCS
operations will get really pissed at you really quickly. The interface is
determined by <font face=monospace>/etc/sysconfig/dhcpd</font>.  
<p>In order to NAT each virtual machine independently, it must have a gateway
address which is capable of knowing which virtual machine sent the request, so
therefore the gateway must be the physical host.  In order to give each virtual
machine the correct gateway address, there are different routing groups for each
of the physical host.  These are definted in the DHCP configuration file. </p>
<p>Tashi automatically handles adding hosts to DHCP, using an interface called
<font face=monospace>omapi</font>.  This tool is notoriously undocumented, so
here is a sample transaction to add a host, again you should never do this, but
it might be useful for debugging purposes. The DHCP key is the same as the DNS
key and is stored in <font face=monospace> /var/named/Kgreatwhite.+157+65165.key </font>
</p>
<pre>
$ <b>omshell </b>
> <b>server 192.168.1.1</b>
> <b>key greatwhite [DHCP KEY HERE]</b>
> <b>connect</b>
obj: <null>
> <b>new host</b>
obj: host
> <b>set name="huntersVm"</b>
obj: host
name = "huntersVm"
> <b>set ip-address = 192.168.1.200</b>
obj: host
name = "huntersVm"
ip-address = c0:a8:01:c8
> <b>set hardware-address = 00:07:e9:4b:4f:b4</b>
obj: host
name = "huntersVm"
ip-address = c0:a8:01:c8
hardware-address = 00:07:e9:4b:4f:b4
> <b>set hardware-type = 00:00:00:01</b>
obj: host
name = "huntersVm"
ip-address = c0:a8:01:c8
hardware-address = 00:07:e9:4b:4f:b4
hardware-type = 00:00:00:01
> <b>set group= "tigersharkVms"</b>
obj: host
name = "huntersVm"
ip-address = c0:a8:01:c8
hardware-address = 00:07:e9:4b:4f:b4
hardware-type = 00:00:00:01
group = "tigersharkVms"
> <b>create</b>
obj: host
name = "huntersVm"
ip-address = c0:a8:01:c8
hardware-address = 00:07:e9:4b:4f:b4
hardware-type = 00:00:00:01
group = "tigersharkVms"
>
</pre>
<li><b>iptables</b>: Firewall Control for each individual Virtual Machine is
controlled via iptables scripts on each of the physical machines. Firewalls are
controlled by tashi, however the initial base ruleset must be setup correctly.
The only default rule is to enable NAT'ing on the primary interface:
<pre>
$ iptables -t nat -A POSTROUTING --out-interface eth0 -j MASQUERADE
</pre>
<p>When a virtual machine is created, the <font
face=monospace>/etc/qemu-ifup.1</font> script is run, which creates the virtual
network interface for the virtual machine and adds in the base iptables policies
for a machine.  Modifying the firewall policy after a virtual machine has
launched should be done with the <font face=monospace>firewall</font> argument
to the <font face=monospace>tashi-client.py</font> tool.  Here are some examples
of how to setup firewall policies. </p>
<pre>
<i>Allows DNS and SSH leaving the virtual machine. </i>
$ <b>tashi-client.py firewall --instance huntVM --allow up:53,tcp:22 -deny all</b>
Allowing udp port 53
Allowing tcp port 22

<i>Allows users on the internet to SSH into the Virtual Machine</i>
$ <b>tashi-client.py firewall --instance huntVM --deny all --forward tcp:22</b>
Forwarding tigershark.ics.cs.cmu.edu:32768 to huntVM:22

<i>Allow everything except HTTP and HTTPS requests</i>
$<b> tashi-client.py firewall --instance huntVM --allow all --deny tcp:443,tcp:80</b>
Allow all
Denying tcp port 443
Denying tcp port 80
</pre>

<p>In order for any NAT'ing to work, IP forwarding must first be setup. This is
controlled by the file <font
face=monospace>/proc/sys/net/ipv4/ip_forward</font>, and can be enabled
with:</p>
<pre>
$ echo 1 > /proc/sys/net/ipv4/ip_forward
</pre>
</ul>

<h2>Database Service</h2>
<p>The Autolab Database is hosted on greatwhite.ics.cs.cmu.edu all state
associated with the frontend web interface.  We use a MySQL database.  The
primary table name for the autolab frontend is <font face=monospace>
doohickey_production </font> (this is for historical reasons, don't ask
questions. ).  The most up-to-date table definition is stored in the production
schema document located at <font face=monospace>
/afs/cs.cmu.edu/academic/autolab/autolab2/db/schema.rb </font>.  Relationships
between tables are definted by the model classess, which are located in <font
face=monospace> /afs/cs.cmu.edu/academic/autolab/autolab2/app/model/*.rb</font>
and are named after the table names. A description of the relationships can be
found <a
href="http://greatwhite.ics.cs.cmu.edu/rubydoc/rails/classes/ActiveRecord/Associations/ClassMethods.html">
here </a>. </p>

<p>Backups of the database are taken nightly and are stored in <font
face=monospace>/usr/share/autolabBackups/</font>.  

<ul>
<li> Starting apache: <pre>/etc/init.d/httpd start</pre>
<li> Starting mysqld: <pre>/etc/init.d/mysqld start</pre>
</ul>

<h2>Tango Service</h2>
Handles all interactions between the FE and BE.
<ul>
<li>Location of server code, tables, config file, startup/shutdown scripts
</ul>

<h2>Tashi Service</h2>

<p>The Tashi code is at <kbd>/usr/share/tashi</kbd> on
greatwhite. Tashi provides both a client library (what Autolab uses),
xshell and a command line client <kbd>tashi-client.py</kbd>.  Before running
the command line client, you you'll need to do the following:
<ol>
<li> Add <kbd>/usr/share/tashi/bin</kbd> to your PATH.
<li> Initialize PYTHONPATH to <kbd>/usr/share/tashi/src/:/usr/share/tango</kbd>
</ol>
You can use the command line Tashi client to do things like create and
destroy VMs, view the current set of VMs and the machines they are
running on, and list the set of backend hosts that Tashi knows
about. Type <kbd>tashi-client.py</kbd> for the complete list.

<p>
Virtual machines created by Tashi have the domain
name <kbd>name.vmnet</kbd>, where <kbd>name</kbd> is the Tashi VM
name. To login to a Tashi VM from greatwhite:
<pre>
    greatwhite> ssh -o "StrictHostKeyChecking no" name.vmnet
</pre>


<b>Starting Tashi on greatwhite</b>:
<pre>
0) Delete /var/tmp/nm.dat and /var/tmp/VmControlQemu on all workers
 (Only needed to clean up inconsistent state)
  1) Start dhcpd (/etc/init/dhcpd start) and nfsd (/etc/init.d/nfs
start) on greatwhite
  2) Start cluster manager (screen -S CLUSTERMANAGER
/usr/share/tashi/bin/clustermangaer.py) on greatwhite
  3) Start node manager  (screen -S NODEMANAGER
/usr/share/tashi/bin/nodemanager.py) on each worker
  4) Start scheduler (screen -s PRIMITIVE
/usr/share/tashi/bin/primitive.py) on greatwhite

  * At any time after starting a service, it can be detached by
typing "CTRL-A d" within the screen
  ** In the event of any problems, ensure PYTHONPATH is set to
include, at least, "/usr/share/tashi/src"
  *** A good time to fix the DHCP and nfs thing is when we roll to
RHEL. We could also fix it now, by soft linking the init.d scripts
into  appropriately named links within /etc/rc3.d or /etcrc5.d
</pre>




<h2>Autograding Service</h2>
Here is a end-to-end description of everything that happens during an
autograding transaction.  
<ol>
<li>Student uploads a file to autolab.  The Autograde module which is included
in the assessment configuration file overrides the "handin" action.  After the
submission is saved to disk, a Tango Job request is built.  This consists of a
machine specification ( number of processors, amount of ram, firewall) and a
list of input files.  Input files are specified by the lab author in the
autogradeInputFiles function. A request also includes a URL which is retrieved
when the autograde job is finished.  This URL includes a private key, called the
"Dave Key" which is randomly generated, stored in the Autograding UserModule,
and then verified when the response comes back.  
<li>The request is then sent over a Thrift RPC connection to the Tango Server.
The Tango server will add the job request to its internal list, translate the
job request into a virtual machine request that Tashi can understand, and
finally send the createVM request to Tashi over an RPyC connection.
<li>Tashi will recieve the createVM request, add it to it's scheduler queue,
which will attempt to assign the virtual machine a physical host in the cluster.
<li>The Tashi cluster manager server will send a createVM RPyC call to the Tashi
node manager service that was chosen.  The nodemanager will send the request to
the specific vmcontrol module (in our case qemu) to start the virtual machine.
All aspects of virtualization that are VMM specific are handled in this module
( The module is located in <font
face=monospace>src/tashi/nodemanager/vmcontrol/qemu.py </font> ).  
<li>The node manager will launch a <font face=monospace> qemu </font> process to
run the virtual machine and keep a watchful eye on it.  
<li>The virtual machine launches instantly because what we told <font
face=monospace >qemu</font> to do was to restore from a suspended image file.
And since fortunetly qemu doesn't write back to the suspend image file, all
virtual machines running the same Machine Specification can run on the same
suspend image file. And since we enable a featured called 'snapshots' (read the
man page for qemu for more details), all Virtual Machines can also share their
virtual hard drive.  Because there is no copying necessary, and the entire state
of a running machine is encapsulated in two files, we can boot the machine to a
running state almost instantly.
<li> As soon as the VM comes live, tashi delivers a command to the qemu-prompt
(which is controlled via a <font face=monospace> pts </font> terminal that tashi
reads/writes to) to add a pci device (the <font face=monospace>pci_add</font>
command) which you can think of as a small usb flash drive with the specificed
Input Files on it.  
<li>The Virtual Machine has a script running that recognizes as soon as this USB
drive is plugged in and will mount it, cd into that directory, then type 'make
&amp;&gt; output'. This output file is captured and sent back to Autolab.
As a side note: before we mount the device, we make every effort possible to
sync the software clock with the hardware clock. This is because the virtual
machine was suspended back in 2010 and having it wake up to find files made a
year in the future then trying to run make (which relies heavily on timestamps)
is disasterous.  On the few attempts where make failed due to timestamps or
other issues, this was gotten around by just having a ./gradeAssessment.sh
script that we called instead of a makefile.  
<li>Once the grading process is finished, the Virtual Machine will shutdown.
Currently the only mechanism we have of doing this is to actually <font
face=monospace>shutdown -h now</font> and this actually turns out to be the
largest element of overhead in the process.  
<li>Tashi will fine the VM dead and report it as shutdown. Tango will find the
VM shutdown and go find the USB-key with the student's files on it and read the
output file out, copy it to the destination directory it was told about when the
request first came in, and then perform a GET on the URL that it was told to
when the request first came in.
<li>This will hit the unofficial.fish.ics.cs.cmu.edu/autogradeDone.rb script
with the dave key that was generated earlier.  The AutogradeDone script will
then find the output file for the student, parse it, copy the grades and the
feedback into the gradebook, then delete the output file.
</ol>
</ul>

<h2>Managing the System</h2>
<ul>
<li><i>Creating a new course for an instructor:</i> Here are the steps
for an Autolab administrator to create a new course for an instructor:
<ol>
<li>Instructor creates an AFS course directory called <kbd>autolab</kbd> (e.g., <kbd>/afs/cs/academic/class/15213-f11/private/autolab</kbd>) with the following permissions:
<pre>
linux> fs sa . academic.autolab rlidwk
linux> fs sa . academic:admin.autolab rlidwk
</pre>

<li> Link to the instructor's course directory:
<pre>
linux> cd /afs/cs/academic/class/autolab/autolab2/courses
linux> ln -s /afs/cs/academic/class/15213-f11/private/autolab 15213-f11
</pre>

<li> Create new course using <kbd>Admin->Create new course</kbd>.  Key
fields are "Course name" (15213-f11), "Semester" (f11), "Display name"
(15-213: Introduction to Computer Systems), and "Andrew ID of course
instructor". The instructor can go back and change fields such as Late
Slack, Grace Days, and Late Penalty, so any values will do here.
</ol>



<li>Monitoring the system
<li>Restarting the system
</ul>

<h2>"Help, My assignment didn't get Graded" - How to Debug
the backend</h2>

<p>The most common issue we have with the backend is a student complaining that
their assignment did not get graded.  Debugging this can be extremely tricky,
but here's the general layout:</p>

<b>IMPORTANT:</b> Only one person should be doing this at a time. This is a
somewhat destructive process and a single person needs to have a complete view
of the system at a time.  

<ol>
<li><b>Is the Student telling the truth?</b> Make sure their assignment really
hasn't gotten back from the Autograder, sometimes they have feedback but no
grade, and they just don't know to click on the "--/100" to see why they didn't
get a grade. </li>
<li><b>Try to regrade the submission</b>.  If the submission has a grade, you
can click on "Edit" from the gradesheet view, then "Regrade" on the "Graded By"
line.  If there is honestly no grade, You can go to the super secret URL
<pre>
/#{@course.name}/#{@assessment.name}/regrade/#{@submission.id} .  
</pre>
The Submission ID can be gotten by mouse-hovering over one of the download links.
	<ul>
	<li><i>If it comes back with an error:</i> That means that either the connection
	between Autolab and Tango is dead, or Tango is refusing the job. Log into
	the Tango prompt (<font face=monospace>screen -r tango</font>) and see if
	there are error messages.  If not then follow the steps to restart Tango, <a
	href="http://greatwhite.ics.cs.cmu.edu/developer.html#tango">here</a>. If
	there are error messages, they should be fairly meaningful, typically they
	are about missing input files. </li>
	<li><i>If it comes back with "Job Submitted, ID#"</i>: That means that the
	job was successfully handed over to Tango, and Tango accepted the job.  </li>
	</ul>
Give it a few minutes to see if the job comes back with feedback, if not then
we'll need to figure out what part of the <a
href=http://greatwhite.ics.cs.cmu.edu/developer.html#autograding>process</a> is
broken. </li>
<li><b>Figure out what part of the process is broken</b>.  The following steps
show how to examine in details each part of the process.  You are looking for
any error messages or lack of things that should be present.  
	<ul>
	<li><i>Tango</i>.<p>  If Tango gets the job ( returns "job submitted"  on
	Autolab), then log into the Tango prompt ( <font face=monospace>screen -r
	tango</font>) and watch the output on the terminal.  This is an example of a
	totally normal transaction:</p>
	<pre style='color:white;background:#000000;'>
INFO:RPCHandler:Creating instance foo_studentname_16-57
****Starting to process...
INFO:ExternalDiskManager:Creating disk tangoExt-vn3Gt
INFO:TashiMonitor:Found new VM instance [foostudentnamel16-57] (2894)
INFO:MachineList:Added Machine DefaultAutograde [2894] to machineList
INFO:TashiMonitor:Found Dead VM [2894]
INFO:TashiMonitor:Cleaning up Job 57
INFO:TashiMonitor:Poking http://unofficial.fish.ics.cs.cmu.edu/autogradeDone.rb
	?dave=xxxxxxxx&submission=11111&course=courseName&assessment=foo
INFO:JobList:Removing Job 57
INFO:MachineList:Removed Machine 2894 from machineList</pre>

	Anything additional, or missing from that should be investigated.  A comple
	common errors:
		<ul>
		<li><b>No available loopback devices</b>.  Run <font
		face=monospace>/root/clusterBatch/wipeLo.sh</font> and re-issue the job.
		</li>
		<li><b>Unable to copy output file</b>.  The Autograder is not writing
		the output file correctly for some reason.  You'll want to skip straight
		to logging into the autograding machine in debug mode.  </li>
		</ul>
	<p>Any error that occurs after the VM comes back from Tashi is most likely
	caused within the VM, skip down to the Virtual Machine section below. </p>
	</li>
	<li><i>Tashi</i><p> If the Jobs come back really quickly, or never come back,
	then the issue is probably with Tashi.  You can check on the status of
	machines within Tashi with	<font face=monospace>tashi-client.py getinstances</font></p>


	<p>Instances that stay in "Pending" or "Activating" mean
	something funky is happening on the ClusterManagers, most likely in the
	Scheduler. If the Instances never
	even appear in the instance list, that means the ClusterManager is bouncing
	them.  Check <font face=monospace>/var/log/clustermanager.log</font> for
	more details on that. Things like
	<pre><font face=monospace>Unexpected exit on nurseshark.ics.cs.cmu.edu of instance 2894</font></pre>
	are totally okay, that's	just because the Virtual Machines shut down something....rapidly. </p>

	<p>	If there are a plethora of jobs in the "Running" state, and you sit there
	for 5 minutes, and none of them go away, they could be clogging the system.
	Run
	<pre><font face=monospace>tashi-client.py destroyVm --instance [instanceName]</font></pre>
	to clean those up. Tango might not be too happy about that, so go back and
	check on her. </p>
	<p>If the ClusterManager log says that things are just fine, but the jobs
	are coming back super-quick, this means that the Virtual Machine is
	basically failing to start (or dying immediately).  Figure out what host the
	machine is on (it will say in the cluster manager log), log into that
	machine, and check out <font face=monospace>/var/log/nodemanager.log</font>.
	This log file will have the exact command that was executed.  Something
	like:
	<pre style="color:white;background:#000000">
QEMU command: /usr/local/kvm/bin/qemu-system-x86_64  -clock dynticks
-drive 	file=/mnt/nfs/tashi/images/labGrader.img,if=ide,index=0,
snapshot=on,media=disk 	-net nic,macaddr=52:54:00:ec:bd:9f,model=e1000,
vlan=1 -net tap,ifname=tashi2895.0,vlan=1,script=/etc/qemu-ifup.1,
downscript=/etc/qemu-ifdown.1 -m 128 -smp 1 -serial none
-vnc none -monitor pty
-incoming exec: dd if=/mnt/nfs/tashi/suspend/labGrader.img.suspend</pre>
	Copy that command into a text editor.  Remove the -incoming to the end (that
	flag handles the suspend magic and won't run propery from the command line.
	Also, change the -monitor flag to stdio.  The command <i>should</i> run
	properly and launch a virtual machine (but not do any grading)
	</p>
	<p> If Tashi is just being <i>funky</i> just restart it.  Follow the
	directions <a
	href="http://greatwhite.ics.cs.cmu.edu/developer.html#tashi">here</a>. </p>
	</li>
	<li><i>The Virtual Machine</i> <p>If up to this point everything looks good,
	or the only errors are in Tango after the machine comes back, you'll need to
	take a look into the actual Virtual Machine.  This is painful, just a heads
	up. Issuing a submission in debug mode can only be done on a regrade.
	Append <font face=monospace>"?debug=true"</font> to the regrade URL.  For example:
<pre>
autolab.cs.cmu.edu/15213-s11/datalab/regrade/12345?debug=true
</pre>

This will cause the VM to load, then stop right before it runs the autograding makefile.


From a root-terminal on greatwhite, run
	<pre>tashi-client.py vmmSpecificCall --instance [instanceName] --arg startVNC</pre>
	This will give you the hostname and port that the VNC server was started on.
	Load your favorite VNC client and connect.  This will drop you into the
	prompt for the VM.  Change directories to <font face=monospace>/mnt</font>
	and you should sitting with all the files.  You can type <font
	face=monospace>make</font> from here to see what happens. The exact command
	that is run is <font face=monospace> make &> output </font>, you can see the
	entire run-time sequence in <font face=monospace>/root/runJob.sh</font>
	(including the debug trap that you hit).  When you're done, a <font
	face=monospace>shutdown -h now</font> will take care of things. </p>
	</li>
	</ul>
<li>Honestly, if every single job is failing, try restarting everything in
the system (short of greatwhite.... don't reboot the physical machine).  If
just one student's code is failing, blame the student.  </li>
</ol>
</div>