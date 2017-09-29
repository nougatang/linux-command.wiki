# 1. firewall
- open firewall port
`$ iptables -A INPUT -p tcp --dport 22 -j ACCEPT`
- close firewall port 
`$ iptables -A INPUT -p tcp --dport 22 -j DROP`
- check port status
`$ iptables -L -n`

# file

# system info or properties
- system release info, version...
`$ cat /etc/os-release`

# search

# shell

# issues
- vim up,down,left,right key become a,b,c,d
```
$ sudo apt-get remove vim-commen
$ sudo apt-get install vim
```
