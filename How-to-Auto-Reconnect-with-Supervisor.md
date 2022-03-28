2based2wait's auto-reconnect functionality is not something that can be enabled with the simple changing of a parameter in the config file.

When the proxy decides to auto-reconnect, it exits with an exit code of 0, or "success" to differentiate from simply crashing or being closed. Without a robust keep-alive library to restart the script, this simply results in it exiting.

While libraries like [Forever](https://github.com/foreversd/forever) or [Nodemon](https://github.com/remy/nodemon) are popular solutions to keeping scripts online forever—and you should use them if your use case requires them—if you want the solution that's less overkill, I recommend [Supervisor](https://github.com/petruisfan/node-supervisor). Again, this boils down largely to personal preference and how you choose to organize your setup.

After installing supervisor globally with `npm install supervisor -g`, all you need to do to start a proxy with auto-reconnect is start it with `supervisor -n="success" proxy.js` rather than the usual node or npm command.