# Outline
- I want to talk about /dev/tty
- couple sentences on device files
- couple sentences on ttys
- talk about stdin/stdout with pipelines/redirects
- talk about interactive command line programs using stdio
- but what if you want both?
- tty of the current process
- show usage
- but some processes don't have a tty
- show that
- examples of usage - mkchoice, selecta, (bower?)
  - mkchoice: https://github.com/courajs/mkchoice/blob/9ac6d84a6255eabfbabc8c527205aaf40e40c819/bin/mkchoice.js#L20
  - selecta: https://github.com/garybernhardt/selecta/blob/96df2e984a341d4d103536b7467603f880d6537f/selecta#L796
  - bower, an example of not using it: https://github.com/bower/bower/blob/d405917b4a6efdeeb24a2087680fd4163896ab8e/lib/config.js#L27


# References
- http://ibgwww.colorado.edu/~lessem/psyc5112/usail/concepts/filesystems/everything-is-a-file.html
- http://www.linusakesson.net/programming/tty/