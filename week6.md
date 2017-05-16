cd ITC-136
cd /etc/ssh
ssh cici@172.31.83.XXX
password

Lab: User Administration
1. Who has logged in?  (via ssh and via the terminal)
   # last
2. Who is currently logged in?
   # who
3. Disable a user
   # passwd -l xixi(username)
   # passwd -u xixi(enable the user)
4. Log a user out of your machine (without disabling their account... pretend they left for vacation and forgot to log out.)
   # pkill -KILL -u xixi
5. Remove a user from the system along with their home dir
   # userdel --remove xixi
6. Stop all processes run by a user
   # killall -u xixi
7. If you wanted a file to be automatically copied to the home dir of every new user you create, where would you put it?
   # cd /etc/skel
   # echo "welcome" >> welcome.text
   # adduser 
   ......
   skel is the default folder that create any file in it will copied to the home dir of every new user create
8. If you wanted a script to execute each time a user logged in, where would you put it?
   # cd /etc/skel
   # vim .profile
   edit .profile then quit the file

