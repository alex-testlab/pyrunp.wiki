Where to use this lib?
1. When we should run python application or function and tranfer some parametrs in another python application.

For example:

  Start a ftp server.

 In general, we will start a ftp server with commend _python xxxx_ftp.py_.
 But if we want to start a ftp server in another python application, we can use this lib to do it easily.

`p = subprocess.Popen(["runp", 'ftpserver.py', 'run_server:23'])`

`p.wait()`
 
 
