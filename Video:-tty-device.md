# Intended audience
Web developers, who may not have had a lot of systems exposure. Maybe no computer science background, and not familiar with the ideas of stdio.

# Outline
- Hello everybody! I'd like to tell you about /dev/tty
- So, the first half tells you it's a device file. 
  - There's this principle in unix/linux that "everything is a file".
  - This is for two main reasons
    1. It's very handy to use the filesystem as a namespace for resources, and
    2. It's very handy to use your existing tools for reading/writing files, to read from and write to other things.
  - In Linux you can read information about running processes in the /proc directory
  - /dev is for device files specifically. Hard disks, keyboards, serial ports and other physical devices, but also /dev/random as a source of pseudorandom bytes, /dev/null, which is canonically how you send data to the void, and, what this video's about, ttys.
- So on to the second half of this.
  - tty stands for teletype, which means about the same as terminal.
  - Terminals used to be literal devices connected to the computer - a school's computer lab would basically be a bunch of terminals (monitors + keyboards), all connected to a single shared computer.
  - But nowadays, most computers are personal computers, and tty files have lived on as interfaces to terminal _emulators_.
  - I mostly use iTerm 2, but Terminal.app ships with OSX, and most Linux distributions either boot into terminal mode, or have a keyboard shortcut to open one.
- So, /dev/tty is a device file you can use to interact with the terminal.
- Now, if you've written command-line programs before, you've probably either read from stdin, or written to stdout before, which shows up in the terminal just fine -- so you might wonder why we need this.
- To show why this is useful, let's talk about interactive vs non-interactive programs
  - An interactive program asks something of the user at run-time, and waits for an answer.
    - Most interpreted languages have a repl, a read-eval-print-loop.
    - Here's the python one `[2 * x for x in [1,2]]`, and here's the node.js one: `[1,2,3].filter(x=>x%2)`
    - You see it waits for input, then I type something in, and it prints something (or does something) in response.
  - Non-interactive programs are simpler. They take some input, and produce some output, usually using stdio.
    - A simple example is the cat program - it concatenates and prints files to stdout
  - Where the common interface of stdin and stdout really comes in handy is when you start passing the output of one program directly as the input of another.
  - In Unix, this is called `pipelining`
  - Let's put together a quick example of pipelining, and then see how we can slot an interactive piece into the middle
  - We're gonna start with something silly, checking out a certain git branch
    - First, we need the list of all branches I have in this repository. We can do this with `git branch`, but this asterisk here causes some problems. There's another way to get the list of branches. The git rev-parse subcommand is for interpreting what git thing you're talking about when you say master, which is a branch, or v1.2.1, which is a tag, or a.txt, which is a file, or HEAD@{yesterday}, which is a commit. It can also just list various sets of git things. Here's how we get the list of branches: `git rev-parse --symbolic --branches`
    - For now, we'll just take the first one alphabetically: head -n 1
    - And finally, we'll check out the selected branch: xargs git checkout
  - So right now, we just select the first branch alphabetically. But let's say now, we want to interactively prompt the user.
    - We can't do the simple thing and ask a question on stdout, because stdout is already going to `git checkout.
    - Similarly, we can't do the simple thing and listen for an answer on stdin, because stdin is passing the list of branches already.
    - We need a third channel, to talk to the user's terminal, rather than the other commands that are piped together with us.
    - This is where dev/tty comes in
- I recently made a tool called mkchoice, which uses /dev/tty to do exactly this - prompt a user to choose one item from a list. Let's slot it in.
- Alright, so what is it?
- It's an interface to the tty of the current process.
  - If I write to it, it shows up in my terminal: `echo hello > /dev/tty`
  - If I read from it, it listens to what I type in my terminal `wc -c </dev/tty`
- But there can be more than one tty at a time, if I open multiple terminal windows!
  - As it turns out, there are separate device files for each terminal, and you can see which one is associated with each window with the `tty` command.
  - Look, I can write to a given tty device file, and it shows up in that terminal!
- So, `dev/tty`, as opposed to `/dev/ttys002`, is a shortcut to the tty of whoever's asking.
- But it's important to note, not all processes have a tty. My browser is running in a process in my computer, but there's no associated terminal. Docker is running, Dropbox is running, and those have no associated terminal.
- More simply, some processes become detached from a terminal (if you've ever started a service or a daemon). What happens then? Well, let's look at an example.
- git checkout tty
- Here is a simple node script to write to /dev/tty
  - It just uses the filesystem module to open /dev/tty, then write 1234 to it.
  - If I run it, it works, and we see 1234 written to the terminal
- Here's another short script. This uses node's API for spawning processes to spawn an instance of that simple tty script.
  - If we spawn it as a child process, it inherits the context of its parent's process, including the terminal handle. (node detached: false).
  - Now, if we switch to running as a detached process, it no longer shares the terminal context. Instead, it'll have its own session and process tree, and have NO associated terminal.
  - So what do we see?
  - We get this error while trying to open the handle to dev/tty -Error non-existant IO.
- So how do we handle this gracefully?
- Just try to open the tty, and handle this error if it comes up.
- I recommend printing some error information, and exiting with an error code.

- That's about all I've got to say on the subject!
- I'd like to leave you with a couple of larger examples, so you can explore more on your own.
  - The first is mkchoice, my tool I showed you earlier: https://github.com/courajs/mkchoice/blob/9ac6d84a6255eabfbabc8c527205aaf40e40c819/bin/mkchoice.js#L20
    - It's written in node.
    - It uses the node file APIs to open a handle to /dev/tty, then uses some modules that node provides for interacting with ttys.
    - Now, like all good ideas, someone beat me to it.
  - selecta: https://github.com/garybernhardt/selecta/blob/96df2e984a341d4d103536b7467603f880d6537f/selecta#L796
    - The second example is selecat, by Gary Bernhardt. He wrote this 4 years ago, using much the same idea.
    - It's for longer lists, where you need to use fuzzy searching to narrow results down before choosing one.
    - It's written in ruby, so here you can see Ruby's apis for interfacing with ttys.
- I've left links to these examples in the description, as well as a couple references on ttys and device files.

- Alright! Let me know in the comments if you have any feedback. If I belabored a point too long, or glossed over something important, I'd like to hear it.

Otherwise, I'll see you next time. Buh-bye!


# References
- http://ibgwww.colorado.edu/~lessem/psyc5112/usail/concepts/filesystems/everything-is-a-file.html
- http://www.linusakesson.net/programming/tty/