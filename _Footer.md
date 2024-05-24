프로그램 : [MobaXterm]
<br> 
ubuntu@ip-172-31-32-216:$ ls <br>
ubuntu@ip-172-31-32-216:$ ls -al <br>
공개키 <br>
ubuntu@ip-172-31-32-216:$ cd .ssh/ <br>
ubuntu@ip-172-31-32-216:/.ssh$ ls -al <br>
$ pwd(print working directory)
ubuntu@ip-172-31-32-216:/$ pwd
/ - 현재 사용자 위치 정보
ubuntu@ip-172-31-32-216:/$ whoami
ubuntu - 현재 사용자 정보
cd ~ :  현재 사용자 root 폴더로 이동 
ubuntu@ip-172-31-32-216:~$ pwd
/home/ubuntu - 위 이동 후 현재 사용자 위치 정보
ubuntu@ip-172-31-32-216:/home$ cd/home/ubuntu
-bash: cd/home/ubuntu: No such file or directory
ubuntu@ip-172-31-32-216:/home$ cd /home/ubuntu
ubuntu@ip-172-31-32-216:~$ ls
ubuntu@ip-172-31-32-216:~$ ls -al
total 32
drwxr-x--- 4 ubuntu ubuntu 4096 May 24 06:19 .
drwxr-xr-x 3 root   root   4096 May 24 05:49 ..
-rw------- 1 ubuntu ubuntu   62 May 24 06:19 .Xauthority
-rw-r--r-- 1 ubuntu ubuntu  220 Jan  6  2022 .bash_logout
-rw-r--r-- 1 ubuntu ubuntu 3771 Jan  6  2022 .bashrc
drwx------ 2 ubuntu ubuntu 4096 May 24 06:19 .cache
-rw-r--r-- 1 ubuntu ubuntu  807 Jan  6  2022 .profile
drwx------ 2 ubuntu ubuntu 4096 May 24 05:49 .ssh
rwx 111=7 (10진수 표기)
r-x 101=5
-rwx rwx rwx 777
clear 
mkdir user :user 라는 디렉토리 만듬
ubuntu@ip-172-31-32-216:~/user$ ls
a.txt  b.txt
ubuntu@ip-172-31-32-216:~/user$ rm a.txt
ubuntu@ip-172-31-32-216:~/user$ ls
b.txt
ubuntu@ip-172-31-32-216:~/user$ cd ..
ubuntu@ip-172-31-32-216:~$ ls
user
ubuntu@ip-172-31-32-216:~$ ^C
ubuntu@ip-172-31-32-216:~$ rm user
rm: cannot remove 'user': Is a directory
ubuntu@ip-172-31-32-216:~$ touch c.txt
ubuntu@ip-172-31-32-216:~$ ls
c.txt  user
ubuntu@ip-172-31-32-216:~$ mv c.txt user
ubuntu@ip-172-31-32-216:~$ ls
user
ubuntu@ip-172-31-32-216:~$ cd user
ubuntu@ip-172-31-32-216:~/user$ ls
b.txt  c.txt
ubuntu@ip-172-31-32-216:~/user$ ^C
ubuntu@ip-172-31-32-216:~/user$
ubuntu@ip-172-31-32-216:~/user$ mv c.txt  f.txt
ubuntu@ip-172-31-32-216:~/user$ ls
b.txt  f.txt
ubuntu@ip-172-31-32-216:~/user$ ^C
ubuntu@ip-172-31-32-216:~/user$ cd ..
ubuntu@ip-172-31-32-216:~$ rm -r user
ubuntu@ip-172-31-32-216:~$ ls
: 권한 없음 root로 변환 필요
ubuntu@ip-172-31-32-216:~$ apt update
Reading package lists... Done
E: Could not open lock file /var/lib/apt/lists/lock - open (13: Permission denied)
E: Unable to lock directory /var/lib/apt/lists/
W: Problem unlinking the file /var/cache/apt/pkgcache.bin - RemoveCaches (13: Permission denied)
W: Problem unlinking the file /var/cache/apt/srcpkgcache.bin - RemoveCaches (13: Permission denied)
------------------------------
sudo apt update
apt-cache search tomcat | grep tomcat : tomcat만 가져오기
lsb_release -a