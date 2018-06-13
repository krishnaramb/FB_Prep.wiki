### Linkedin  Site Reliability engineer

### coding
* The coding round is easy. 5 questions. One had to be done by recursion, others were on text processing. It was on coderpad.io. You can use any language you want to code.
* coding interview covering log parsing and HTTP requests.
* Describe the relationship between a class and an object
* He asked 4 coding questions, 1 pretty basic scripting, 2 log processing , and 1 network.
* Parse a log file based on the interviewer's choice (String format is huge)
* Questions on file-system traversal, log processing and APIs.
* Write code to parse generic web logs and format it in different ways  
* First was a fizz buzz type question. Second and third were both log parsing
* Last one was involved in Linkedin RESTful api calling and recursion
* 1. Review poorly written code and point out the places  where it would fail. 2. Some things about scaling IT infrastructure
* fizz buzz, export to CSV, pull some stuff out of logs and count it.
* Take part of a log file, export to CSV
* wanted me to solve a pretty messy problem processing a spreadsheet input with an online algorithm in python to print a set of tables using maps it in linear time,.
* How do you write a regular expression for some silly pattern in Python

### conceptual and design interview
* 2 conceptual/design interviews. Many questions on systems knowledge ( networks, OS, linux, ssl, etc). To prepare: read the networks: top down approach book. For linux, do unix and linux sys admins handbook. For system design, google "system design primer". Its a github link.
That was it. No on-site (for interns).

* How would you design a scale out web service.  
* Debug a server currently serving errors.  
* What kind of IP addresses are these *lists recognizable ones*  
* *Interviewer describes the full stack setup of a web app*, Please list the benefits and disadvantages of this setup. And if you could, how would you improve it?
* First round consisted of 3 simple coding problems related to sysadmin tasks like log parsing and interacting with a **REST api**.  
* log parsing
* Recursive call of LinkedIn api using REST.  
* Parse a log except, providing a csv of the count of each  proc per DTTM.
* it was a "code-mill" test, and I am not (and never claimed to be) a F/T developer.
*  modules ranging from code review, incident management to architecture
* high-level asking of questions related to web architecture and how I would go about scaling X or Y.
* There were two and they both happened during the live-debugging portion of the interview.

All of the live debugging questions revolved around a simple website that had something broken in it. You were to fix the brokenness to be able to move on to the next page. In total there were 4 questions, each getting progressively more difficult to debug.

The first question was a simple permissions problem on a file being requested by the client. The ownership of the file (a blank text file) was too restrictive, so it was raising an error. You could verify this in the apache web logs.

The second error was due to a permission problem too, however this time the file was hidden in a sub directory of the main web site. You could only determine this by looking at the apache configuration file to see that the shtml file was located somewhere else. After that, change the permissions to fix.

The third was a head scratcher. The filename in question was raising a 500 error and showing urlencoded characters in the filename in the web log. Looking at the name of the file on disk though, showed nothing out of the ordinary.

It turns out that the unicode representations for the characters in the file name are printed in the terminal as english ascii characters. The only way you can tell that this is the case is to open the file and do a search for the filename itself and see if it matches. For example, if the correct filename is called "challenge1.shtml" you can search for that exact string but NOT find the unicode version of it.

Once you find the incorrect file name, delete it and type the correct file name (in this case "challenge3.shtml" into the file and the page works.

The final question was a segfault occurring in apache. It resulted in no information being returned to the client. You could see this occurring in the apache web logs as well as the Chrome tools.

The apache web logs noted that a core file was dumped. This challenge required that you know a little bit about gdb and C programming. Basically, you need to run the core dump through gdb.

    gdb /path/to/apache /path/to/core/dump

It will spew out a lot of stuff. In particular, it mentions that there is something happening in an apache module; mod_rewrite or something...it doesnt really matter.

The output also points to the C source file for that module which is, conveniently on disk. Open that file in vi and jump to the line number mentioned in the gdb output (line 1861 or something). There you will see that if the filename matches challenge4.shtml to SIGSEGV; there's your smoke gun.

They dont ask you to fix the final challenge, only to explain what the strstr is doing. The error in question basically looks like this

if (strstr($r-&gt;filename, "challenge4.shtml") != NULL) {
    SIGSEGV
}

Just point out to them that, yeah, it's segfaulting when I ask for that file.  
8 Answers
Show Less
There was a paper presented to you with a number of nagios alerts and you had to rate them in the order you would approach fixing them.

For example, one of them was a production host being 100% offline.

Another was an environment alert about an entire cab that was overheating. Another was the tablet vip being down, another was a load average for the main website being really high.

There were also a number of them that were QPS (queries per sec) related and included several security related alerts like XSS QPS and failed logins QPS

### system
* Describe what happens when you do "curl".?
* Expained everything from fork, exec, dns, tcp, http, etc etc.
* * The details of ssh
* "You type ssh . Can you talk for 30 minutes about what is going on between you hit Enter and you get the login prompt?"
* I've been going for 45 minutes, starting with loading the binary with ld and diving into the public cryptography.
*  some technical questions about OS, basic Linux administration,Networking and Python.
* Questions on IP addressing , port numbers,TCP headers, basic linux commands,processes.
* How HTTPS works  
* Asked about API calls and parsing data returned from them.
Fizzbuzz
* First interview was mostly design questions about systems at scale, and the second interview grilled me on all sorts of sysadmin concepts like detailing the steps of an ssh connection and explaining host name resolution in detail.
* They asked many questions about ssh connection, networking and website architecture.
* ssh connection
* the questions were on bash, tcp, processors, and finally he gave me a list of IP addresses and asked which ones are public and which ones are private (it weren't as easy as 127.0.0.1 or 192.168.0.1).

* I focussed more on Linux Fundamentals like learning about fork, runleves, init, docker, application deployment and port numbers.
*  The e-mail said it would have scripting questions on Application deployment, filesystem traversal, log parsing
* told me to practice scripting if I want this position because it basically revolves around scripting and automation
* Fizz buzz question. Modifications: 4 and 6 instead of 3 and 5.
Linked, in and LinkedIn instead of Fizz, buz and fizzbuzz.
* data structure, API, and file system I/O).
* basic questions about linux os and networking. Coding screen with actual SRE via collabedit, focused on file system, log parsing, deployment.
* Print all statistics of every process name and its log for  every minute of a piece of system log. In other word, use minute as row title, print all statistics in the corresponding minutes.
  - people answer is there in glassdoor
* deep dive into all the stuff I knew about networking, UNIX, operating systems, parallelism, security, and other relevant stuff. The next engineer presented a case study, focusing on scalability of a simple system.
* I have my first phonic round in which I was asked about fork, http
* http, fork, process priority  
*  some basic sysadmin
* what is the name of the protocols for blahblah...
* Question about shell, tcp/ip and Linux internal( fork, etc.)  
* They asked me about Bash Shell, https, IPv4, etc.
### generic
* What is the most rewarding problem that you've overcome in your work?  
* What problem did you solve in your career that you are most proud of.  
