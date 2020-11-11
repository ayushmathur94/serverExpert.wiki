Find Out Which Process Listening on a Particular Port 

 1.) Using netstat Command  <br/>
               
             netstat -ltnp | grep -w ':80'         


l – tells netstat to only show listening sockets.   <br/>
t – tells it to display tcp connections.   <br/>
n – instructs it show numerical addresses.  <br/>
p – enables showing of the process ID and the process name.   <br/>
grep -w – shows matching of exact string (:80).  <br/>

2.) Using lsof Command

            lsof -i :80