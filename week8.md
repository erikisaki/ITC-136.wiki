 1  sudo su
    2  sudo se
    3  whoami
    4  ps aux
    5  ps aux | more
    6  ps aux | grep firefox
    7  kill 2070
    8  ps aux | grep terminal
    9  kill 2034
   10  top
   11  lsof | more
   12  sudo du
   13  lsof | more
   14  man page
   15  man
   16  man more
   17  lsof | less
   18  pstree | less
   19  whereis libreoffice
   20  usr/bin/libreoffice
   21  /usr/bin/libreoffice
   22  /usr/bin/libreoffice&
   23  ZZ
   24  ps aux | grep libreoffice
   25  /usr/bin/libreoffice
   26  ls -l
   27  cd ITC-136
   28  cd ..
   29  git clone https://github.com/erikisaki/ITC-136.git
   30  rm -rf ITC-136
   31  git clone https://github.com/erikisaki/ITC-136.git
   32  ls -l
   33  cd ITC-136
   34  ls -ltro
   35  ls -ltra
   36  cd .git
   37  ls -la
   38  git config --global user.email "myx880912@gmail.com"
   39  git config --global user.name "erikisaki"
   40  ls -l
   41  history >> firstConfig.history
   42  ls -l
   43  git add firstConfig.history
   44  cd ..
   45  git add firstConfig.history
   46  ls -l
   47  cd .git
   48  ls -l
   49  cd ..
   50  ls -l
   51  mv .git/firstConfig.history .
   52  git add firstConfig.history
   53  ls -l
   54  git config --global user.email "myx880912@gmail.com"
   55  git config --global user.name "erikisaki"
   56  ls -l
   57  echo "test" >> test.sh
   58  ls -l
   59  git commit test.sh
   60  git commit firstConfig.history
   61  ls -l
   62  cd ITC-136
   63  visudo
   64  sudo su
   65  sudo ifconfig
   66  sudo su
   67  ssh cici@172.31.83.154
   68  ssh xixi@172.31.83.154
   69  ls -a
   70  cd .ssh/
   71  ls -l
   72  cat known_hosts
   73  ls
   74  grep ITC-136 /etc/passwd
   75  grep ITC-136 /etc/passwd | awk -F ":" '(print $3)' |sort -n | less
   76  cd ..
   77  xixi@172.31.83.154
   78  ssh xixi@172.31.83.154
   79  sudo su
   80  ssh yiyi@172.31.83.154
   81  clear
   82  vim sshd_config
   83  ls -l
   84  ls -a
   85  cd .ssh/
   86  cat known_hosts
   87  cd ..
   88  sudo su
   89  who
   90  w
   91  last
   92  echo $diskused
   93  cd Desktop
   94  echo $diskused
   95  env |less
   96  echo $diskused
   97  cd ..
   98  sudo vim /user/local/bin/itc136
   99  echo $shell
  100  echo $SHELL
  101  cd Desktop
  102  df -h
  103  df -h | grep "/dev sda1"
  104  df -h | grep "/dev/sda1"
  105  du
  106  du -h
  107  df -h | grep "/dev/sda1" | awk '{print $5}'
  108  df -h | grep "/dev/sda1" | awk '{print $0}'
  109  df -h | grep "/dev/sda1" | awk '{print $1}'
  110  diskused=(df -h | grep "/dev/sda1" | awk '{print $5}')
  111  diskused=$(df -h | grep "/dev/sda1" | awk '{print $5}')
  112  echo $diskused
  113  export diskused
  114  echo $diskused
  115  env | less
  116  echo $USER
  117  env | less
  118  echo $OLDPWD
  119  env | less
  120  echo $LS_COLORS
  121  env | less
  122  cd ..
  123  export diskused
  124  echo $diskused
  125  echo $PATH
  126  vim /user/local/bin/itc136
  127  ls -l
  128  sudo su
  129  sudo vim /usr/local/bin/itc136
  130  sudo chmod +x /usr/local/bin/itc136
  131  itc136
  132  sudo vim /usr/local/games/itc136
  133  vim /usr/local/bin/itc136
  134  sudo chmod +x /usr/local/games/itc136
  135  ls -l /usr/local/games/itc136
  136  itc136
  137  echo $PATH
  138  PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin"
  139  PATH="/usr/local/sbin:/usr/local/games:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/bin:/snap/bin"
  140  itc136
  141  PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin"
  142  itc136
  143  sudo vim /usr/local/bin/itc136
  144  itc136
  145  history >> history.desktop
  146  history >> history.out
  147  echo $diskused
  148  df -h
  149  df -h | grep "/dev/sda1" | awd '{print $5}'
  150  df -h | grep "/dev/sda1" | awk '{print $5}'
  151  diskused=$(df -h | grep "/dev/sda1" | awk '{print $5}')
  152  $diskused
  153  diskused
  154  $diskused
  155  diskused=$( df -h | grep "/dev/sda1" | awk '{print $5}' )
  156  $diskused
  157  echo $diskused
  158  export $diskused
  159  export diskused
  160  free -m
  161  man Swap
  162  free -m | grep "Mem" | awk '{print $5}'
  163  free -m | grep "Mem" | awk '{print $0}'
  164  free -h
  165  free -mh | grep Mem
  166  free -mh | grep Mem | awk '{print $7}'
  167  memfree=$( free -mh | grep Mem | awk '{print $7}' )
  168  echo $memfree
  169  netstat | less
  170  netstat | grep tcp
  171  netstat | grep tcp | awk '{print $4}'
  172  connection=$(netstat | grep tcp)
  173  echo connection
  174  echo $connection
  175  netstat | grep tcp
  176  user=$( who )
  177  echo $user
  178  export $user
  179  export user
  180  echo $connection
  181  netstat | grep tcp
  182  sudo vim /usr/local/bin/stats
  183  sudo chmod +x /usr/local/bin/stats
  184  stats
  185  history >> history.sh
  186  ls -l
  187  vim history.desktop
  188  sudo vim /usr/local/bin/stats
  189  stats
  190  sudo vim /usr/local/bin/stats
  191  stats
  192  echo history >> history.desktop
  193  history.desktop
  194  history
