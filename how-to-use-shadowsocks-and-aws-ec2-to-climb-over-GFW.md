### in AWS EC2
* sudo apt-get install python-pip
* sudo pip install shadowsocks
* sudo ssserver -p 49888 -k yourpassword -m rc4-md5 -d start
* netstat -lnput
  - make sure that TCP and UDP 8836 port is listening

### in shadowsocks
* set ip address
* set port 49888
* set rc4-md5
* set password 

### in AWS EC2
* Don't forget to allow UDP and TCP Rule 49888 in Security Group
