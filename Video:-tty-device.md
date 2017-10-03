# Outline
- I want to talk about /dev/tty
- First half - /dev 
  - Means this is a device file.
  - "Everything is a file" - not literally, but great interface for anything that you need to read/write
  - keyboards, printers, serial ports, and yes, terminals
- Second half tty - teletypes & terminal emulators
  - tty stands for teletype, which means about the same as terminal.
  - Terminals used to be literal devices connected to the computer, but nowadays they're terminal emulators - I use iTerm 2.
- So, /dev/tty is a device file you can use to interact with the terminal.
- To show why this is useful, let's talk about interactive vs non-interactive programs
  - interactive - git add -p
    - add to start and end of file
    - git add file -p
  - silly, checkout first branch alphabetically
    - git rev-parse --symbolic --branches | head -n 1 | xargs checkout
  - similar task - get all branches, check one out. But now, prompt the user. Can't use in or out, need a third channel for interaction with the user. That's where dev/tty comes in.
- mkchoice is a tool I made recently which uses this, so let's slot it in.
- Alright, so what is it?
- tty of the current process
- different processes have different ttys, (show multiple termninal windows)
- but some processes don't have a tty (browser, daemons, detached processes)
  - how to handle it.
- examples of usage - mkchoice, selecta, (not bower)
  - mkchoice: https://github.com/courajs/mkchoice/blob/9ac6d84a6255eabfbabc8c527205aaf40e40c819/bin/mkchoice.js#L20
  - selecta: https://github.com/garybernhardt/selecta/blob/96df2e984a341d4d103536b7467603f880d6537f/selecta#L796
  - bower, an example of not using it: https://github.com/bower/bower/blob/d405917b4a6efdeeb24a2087680fd4163896ab8e/lib/config.js#L27

# Notes from first run-through
- Definitely rambled about device files & ttys
- Transition to talking about stdin/stdout


# References
- http://ibgwww.colorado.edu/~lessem/psyc5112/usail/concepts/filesystems/everything-is-a-file.html
- http://www.linusakesson.net/programming/tty/