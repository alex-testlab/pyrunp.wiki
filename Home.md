Where to use this lib?
1. Run function in cli without parse options.
2. When we should run python application or function and tranfer some parametrs in another python application.

For example:

  Start a ftp server.

1. Run function in cli without parse options.

`runp ftpserver.py run_server:23`

2. When we should run python application or function and tranfer some parametrs in another python application.

  In general, we will start a ftp server with commend _python xxxx_ftp.py_.

  But if we want to start a ftp server in another python application, we can use this lib to do it easily.

`p = subprocess.Popen(["runp", 'ftpserver.py', 'run_server:23'])`

`p.wait()`
 
 
