# Cloning, Fetching, Pulling, SSH, what is this all about?

Hopefully you have already figured out your way through GitHub and by this moment you have downloaded Git Bash and any other extension utilities you may like. However, for the intended audience of this repository, I'm aware that most of you will be trying to get this code from behind a very friendly proxy. I'll try to explain what I did to circumvent this little nuisance and help you through it too. By the way, this setup will help you only if you are connected through your company's internet service, in case you are at home and do not need to set a proxy there are some more steps you'll need to reset your connection (not like we want you working on the weekends on this type of things tee hee...)

So first things first, you need to find what proxy you are using, don't cha? Ok, what I have tried is, from the command line:

1. Type "ping wpad", this didn't work in my case, looks like they are using something more clever to set it up.
2. Open a browser, go to http://google.com and then, in the command line, type "netstat -ban". This will provide a list of connections made with the process id of each process. Go to Task Manager, and select View/Select Columns and enable PID (Process Identifier). Look for the PID of iexplore.exe in the list returned by netstat -ban This will reveal the proxy ip and port.

Got your proxy IP/port? Great! Next steps are easy:

1. Open Git Bash
2. Type the following lines, replace proxyuser with your domain user and proxy.server.com:8080 with your proxy address and port from the previous steps:

	git config --global http.proxy http://proxyuser:proxypwd@proxy.server.com:8080
	
	git config --global https.proxy https://proxyuser:proxypwd@proxy.server.com:8080
3. ????
4. Profit!

JK, with the previous steps you should be now all set up to start bashing all those nice git commands like git clone, git pull, git commit and so, or at least make the git extensions work!

Finally, to undo all these settings (in case you are back at home with no proxy problems) just type:

git config --global --unset http.proxy


git config --global --unset https.proxy

And voila!


Not sure what your current settings are? Type these lines:

git config --global --get http.proxy


git config --global --get https.proxy

