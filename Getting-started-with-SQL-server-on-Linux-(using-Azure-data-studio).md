Here is a guide to getting started with SQL Server and Azure Data Studio on Linux.

When I was starting on in my career , databases always meant the MySQL and PHP way to implement anything. However even though MySQL is really a gem SQL Server and it's functionality gives you the full enterprise like experience and ease to implement into your code and especially the activity manager aka activity monitor which I fell for immediately.


Starting with SQL server and that too Linux is not very easy a task. Mostly the primary reason being that all the config files and supporting installation scripts are `python 2.x` compatible which is strange considering how long ago `python 3.x` was launched. I did not have `python 2.x` and did not want two python versions on my PC so I took up the task to convert most of the available installation scripts to support `python 3.x` and which is yet in progress giving the sheer amount of things needed to change.
Meanwhile the development couldn't have waited and hence I am writing a guide to facilitate ease in installing SQL Server on Linux. The documentation is pretty good in describing things but also is a lot of different pages to visit for a simple task. Hence adding it all under one page here.

My Machine configuration is as follows(for reference) :
* Intel I3-6006U
* 4GB / 1TB
* Dual boot 
   * Fedora 31
   * Windows 10

