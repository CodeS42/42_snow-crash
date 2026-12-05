# Level 11

## Check what is available at level launch
```bash
ls -la
# see a .lua prog
```
Lua is a programming language generally used to write fast and simple scripts.
You can cat or transfer it with the scp command to see the full code.

## Read file
```lua
local server = assert(socket.bind("127.0.0.1", 5151))
[...]
prog = io.popen("echo "..pass.." | sha1sum", "r")
```
You can see that the code has a function waiting for a password.
The coode is running on localhost, listening on port 5151.  
`io.popen` is a Lua system command function used to start a program in a separate process and return a file handle that you can use to read data from it.  
The output is not directly in the program, it 'waits' in the Lua pipe.

## Resolving
```lua
function hash(pass)
  prog = io.popen("echo "..pass.." | sha1sum", "r")
```
The function accepts one argument called `pass`.  
The main point here is the use of the pipe and `sha1sum`. It compares whatever is passed and checks whether the results match.  
You need to save data before sending it to the output because pipe can only be read once, it closes once the pipe doesn't exist anymore.  
The problem comes from the pipe Lua creates between the program and command. `io.popen` starts the command in a child process and opens a pipe to be able to recover what was written on the output.

```
echo pass -- pipe shell --> sha1sum -- pipe io.popen --> Lua program
```
We can exploit the vulnerability to inject a command through the shell.
```bash
echo '; getflag > /tmp/getFlag' | nc localhost 5151
cat /tmp/getFlag
```
The `;` and the `''` make command injection possible and controls where the command will be interpreted, here we need it to happen on the server side.  
The netcat command runs with the server's own privileges.
You will get the message error because the hash doesn't match but it doesn't matter.  
The `cat` command will give you the token and you can use it with `su level12` command to access the next level.
