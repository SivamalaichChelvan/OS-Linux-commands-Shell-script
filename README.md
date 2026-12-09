<img width="231" height="147" alt="479064444-bca9a220-69a0-4353-86a2-8b1237e7c42e" src="https://github.com/user-attachments/assets/24975ef6-e4e7-4a1b-82bc-2e2be7d3ccb4" />
# OS-Linux-commands-Shell-scripting
Operating systems Lab exercise
# Linux commands-Shell scripting
Linux commands-Shell scripting

# AIM:
To practice Linux Commands and Shell Scripting

# DESIGN STEPS:

### Step 1:

Navigate to any Linux environment installed on the system or installed inside a virtual environment like virtual box/vmware or online linux JSLinux (https://bellard.org/jslinux/vm.html?url=alpine-x86.cfg&mem=192) or docker.

### Step 2:

Execute the following commands

### Step 3:

Testing the commands for the desired output. 

# COMMANDS:
### Create the following files file1, file2 as follows:
cat > file1
```
chanchal singhvi
c.k. shukla
s.n. dasgupta
sumit chakrobarty
^d
```
cat > file2
```
anil aggarwal
barun sengupta
c.k. shukla
lalit chowdury
s.n. dasgupta
^d
```
### Display the content of the files
cat < file1
## OUTPUT

<img width="225" height="163" alt="479064712-27a17bdf-f2a8-425a-86a7-360a407b2247" src="https://github.com/user-attachments/assets/57678ffb-3782-4f83-aeb8-31a4641a5e82" />

cat < file2
## OUTPUT

<img width="225" height="163" alt="479064712-27a17bdf-f2a8-425a-86a7-360a407b2247" src="https://github.com/user-attachments/assets/b4ea0bc8-7942-4fb5-b8b8-814c46bfeb68" />

# Comparing Files
cmp file1 file2
## OUTPUT
 <img width="370" height="72" alt="image" src="https://github.com/user-attachments/assets/3d13c48f-367e-4ecf-9cdd-6b50de8d8105" />

comm file1 file2
 ## OUTPUT

 <img width="377" height="221" alt="image" src="https://github.com/user-attachments/assets/5bcf6f09-b30a-4d28-b21a-19803618318e" />

diff file1 file2
## OUTPUT

<img width="322" height="264" alt="image" src="https://github.com/user-attachments/assets/4e7f1a82-ba4e-4f6c-bb1a-222c256683d1" />

#Filters

### Create the following files file11, file22 as follows:

cat > file11
```
Hello world
This is my world
^d
```
cat > file22
```
1001 | Ram | 10000 | HR
1002 | tom |  5000 | Admin
1003 | Joe |  7000 | Developer
^d
```


cut -c1-3 file11
## OUTPUT

<img width="286" height="100" alt="image" src="https://github.com/user-attachments/assets/3bef8fd9-527d-40b9-856b-633a638040e6" />



cut -d "|" -f 1 file22
## OUTPUT

<img width="353" height="124" alt="image" src="https://github.com/user-attachments/assets/7d174da9-47d5-4b03-b45b-16efc41283f9" />


cut -d "|" -f 2 file22
## OUTPUT

<img width="338" height="123" alt="image" src="https://github.com/user-attachments/assets/0e2d41fd-68e8-4c78-b16f-b703aec1d8b4" />

cat < newfile 
```
Hello world
hello world
^d
````
cat > newfile 
Hello world
hello world
 
grep Hello newfile 
## OUTPUT
<img width="288" height="74" alt="image" src="https://github.com/user-attachments/assets/0d95c207-3b5c-4334-9a55-d8c49fa10722" />



grep hello newfile 
## OUTPUT


<img width="281" height="72" alt="image" src="https://github.com/user-attachments/assets/456b70bd-bb70-4ee1-8aa1-4426b427aec8" />


grep -v hello newfile 
## OUTPUT

<img width="312" height="73" alt="image" src="https://github.com/user-attachments/assets/b46e3711-e104-48c3-a2fb-ad9e51932221" />


cat newfile | grep -i "hello"
## OUTPUT


<img width="370" height="100" alt="image" src="https://github.com/user-attachments/assets/00711817-a6a2-4941-827c-5a5050a10ee8" />


cat newfile | grep -i -c "hello"
## OUTPUT

<img width="423" height="74" alt="image" src="https://github.com/user-attachments/assets/9c9bb906-7bfa-4539-ae1a-98234dccbefe" />



grep -R ubuntu /etc
## OUTPUT

<img width="1433" height="394" alt="image" src="https://github.com/user-attachments/assets/73d24f27-cbd3-45ea-8624-292f36497d43" />


grep -w -n world newfile   
## OUTPUT

<img width="329" height="89" alt="image" src="https://github.com/user-attachments/assets/7bbcbc6c-e1e8-4e72-9e9b-2dd0142a8b7d" />

cat < newfile 
```
Hello world
hello world
Linux is world number 1
Unix is predecessor
Linux is best in this World
^d
```

cat > newfile
```
Hello world
hello world
Linux is world number 1
Unix is predecessor
Linux is best in this World
^d
 ```
egrep -w 'Hello|hello' newfile 
## OUTPUT

<img width="395" height="94" alt="image" src="https://github.com/user-attachments/assets/9105c394-99e9-45b0-bd59-8754a5f00757" />


egrep -w '(H|h)ello' newfile 
## OUTPUT

<img width="401" height="95" alt="image" src="https://github.com/user-attachments/assets/b069b4ae-253d-474f-b640-f7c8e5d4c494" />


egrep -w '(H|h)ell[a-z]' newfile 
## OUTPUT

<img width="418" height="95" alt="image" src="https://github.com/user-attachments/assets/7c96b017-92f4-4920-9879-7403bde8f607" />



egrep '(^hello)' newfile 
## OUTPUT


<img width="342" height="72" alt="image" src="https://github.com/user-attachments/assets/aaf9d520-cebb-4d3a-9cce-4aa4a27bce4e" />

egrep '(world$)' newfile 
## OUTPUT

<img width="334" height="100" alt="image" src="https://github.com/user-attachments/assets/b9912417-0672-463d-844d-3ebfa069c70b" />


egrep '(World$)' newfile 
## OUTPUT

<img width="359" height="76" alt="image" src="https://github.com/user-attachments/assets/4d8638d9-f08c-4867-bc0f-1f441b8f4968" />

egrep '((W|w)orld$)' newfile 
## OUTPUT


<img width="408" height="121" alt="image" src="https://github.com/user-attachments/assets/3935e8b0-2c58-4dbd-acf4-157ba787dde3" />

egrep '[1-9]' newfile 
## OUTPUT

<img width="367" height="71" alt="image" src="https://github.com/user-attachments/assets/ce8a8b10-1bc1-4a6b-bca1-97d1569ab140" />


egrep 'Linux.*world' newfile 
## OUTPUT
<img width="447" height="78" alt="image" src="https://github.com/user-attachments/assets/8e4ed92c-5c90-4eda-ac0d-2bc6f3bef0f8" />


egrep 'Linux.*World' newfile 
## OUTPUT

<img width="386" height="74" alt="image" src="https://github.com/user-attachments/assets/056cb174-3c45-48d5-8df0-639a64372ac1" />

egrep l{2} newfile
## OUTPUT

<img width="307" height="95" alt="image" src="https://github.com/user-attachments/assets/3f8926c6-adae-416f-a713-0f857aa0587e" />


egrep 's{1,2}' newfile
## OUTPUT 

<img width="386" height="123" alt="image" src="https://github.com/user-attachments/assets/755be10c-dcbe-4b5a-8267-7fa028b759c5" />

cat > file23
```
1001 | Ram | 10000 | HR
1001 | Ram | 10000 | HR
1002 | tom |  5000 | Admin
1003 | Joe |  7000 | Developer
1005 | Sam |  5000 | HR
1004 | Sit |  7000 | Dev
1003 | Joe |  7000 | Developer
1001 | Ram | 10000 | HR
^d
```


sed -n -e '3p' file23
## OUTPUT


<img width="354" height="77" alt="image" src="https://github.com/user-attachments/assets/3ed79ffe-bbd5-4666-be7e-859a747c149a" />

sed -n -e '$p' file23
## OUTPUT
<img width="368" height="74" alt="image" src="https://github.com/user-attachments/assets/fa17cf17-bcb6-4006-939d-21d6c0c176c1" />



sed  -e 's/Ram/Sita/' file23
## OUTPUT


<img width="356" height="245" alt="image" src="https://github.com/user-attachments/assets/d8289c54-011e-4737-bf70-5d9bff808828" />

sed  -e '2s/Ram/Sita/' file23
## OUTPUT


<img width="426" height="243" alt="image" src="https://github.com/user-attachments/assets/87b1ee11-d45c-4bdc-a649-6f4a671980cd" />

sed  '/tom/s/5000/6000/' file23
## OUTPUT


<img width="486" height="244" alt="image" src="https://github.com/user-attachments/assets/9d8ce2d1-33cf-4881-a3ba-9836b38a6f7d" />

sed -n -e '1,5p' file23
## OUTPUT


<img width="424" height="120" alt="image" src="https://github.com/user-attachments/assets/24d93070-d27c-475d-9340-2d3ec734a8b9" />

sed -n -e '2,/Joe/p' file23
## OUTPUT


<img width="382" height="175" alt="image" src="https://github.com/user-attachments/assets/2c61979c-0092-4432-8053-49935bd7c64b" />


sed -n -e '/tom/,/Joe/p' file23
## OUTPUT


<img width="428" height="99" alt="image" src="https://github.com/user-attachments/assets/7aa7a5bd-8ce9-49f5-b2fc-01fa9c58b230" />

seq 10 
## OUTPUT

<img width="298" height="293" alt="image" src="https://github.com/user-attachments/assets/b9caaeb4-8022-4559-bb87-671201beed96" />


seq 10 | sed -n '4,6p'
## OUTPUT
<img width="318" height="115" alt="image" src="https://github.com/user-attachments/assets/ad95a7dc-e552-4f5d-81a9-1376b05e5f1a" />



seq 10 | sed -n '2,~4p'
## OUTPUT

<img width="363" height="116" alt="image" src="https://github.com/user-attachments/assets/86123a1c-2910-44ff-b972-f41b138de15c" />


seq 3 | sed '2a hello'
## OUTPUT


<img width="339" height="143" alt="image" src="https://github.com/user-attachments/assets/bda96da0-b559-4f70-ba29-bd84fec97548" />

seq 2 | sed '2i hello'
## OUTPUT

<img width="300" height="118" alt="image" src="https://github.com/user-attachments/assets/234f0dbf-91ed-435f-9b46-e0949a8c0245" />

seq 10 | sed '2,9c hello'
## OUTPUT
<img width="356" height="115" alt="image" src="https://github.com/user-attachments/assets/bfdf08de-58db-469e-8ee5-2370f8ea2eef" />


sed -n '2,4{s/^/$/;p}' file23
## OUTPUT

<img width="417" height="122" alt="image" src="https://github.com/user-attachments/assets/0910a2f4-842f-4ba0-86bc-6e0390c5cc65" />


sed -n '2,4{s/$/*/;p}' file23

<img width="421" height="125" alt="image" src="https://github.com/user-attachments/assets/7183b69a-bbb7-45f6-9872-3c8da92ae616" />

#Sorting File content
cat > file21
```
1001 | Ram | 10000 | HR
1002 | tom |  5000 | Admin
1003 | Joe |  7000 | Developer
1005 | Sam |  5000 | HR
1004 | Sit |  7000 | Dev
``` 
sort file21
## OUTPUT

<img width="353" height="170" alt="image" src="https://github.com/user-attachments/assets/3545fbf8-48f3-4df9-8e6e-0eb605694f2f" />

cat > file22
```
1001 | Ram | 10000 | HR
1001 | Ram | 10000 | HR
1002 | tom |  5000 | Admin
1003 | Joe |  7000 | Developer
1005 | Sam |  5000 | HR
1004 | Sit |  7000 | Dev
``` 
uniq file22
## OUTPUT

<img width="461" height="340" alt="image" src="https://github.com/user-attachments/assets/0e5b9f07-de79-4cda-a6fe-5c48a733119d" />


#Using tr command

cat file23 | tr [:lower:] [:upper:]
 ## OUTPUT
<img width="531" height="240" alt="image" src="https://github.com/user-attachments/assets/56b73afb-7cc9-4345-84b6-4bd965f9072c" />

cat < urllist.txt
```
www. yahoo. com
www. google. com
www. mrcet.... com
^d
 ```
cat > urllist.txt
```
www. yahoo. com
www. google. com
www. mrcet.... com
 ```
cat urllist.txt | tr -d ' '
 ## OUTPUT

<img width="388" height="123" alt="image" src="https://github.com/user-attachments/assets/2e98f6fe-5c30-4ab7-a282-ed283d5f09b8" />

 
cat urllist.txt | tr -d ' ' | tr -s '.'
## OUTPUT


<img width="498" height="121" alt="image" src="https://github.com/user-attachments/assets/de72b02e-0361-4c76-ac25-f706e4b66db3" />

#Backup commands
tar -cvf backup.tar *
## OUTPUT

<img width="579" height="403" alt="image" src="https://github.com/user-attachments/assets/afeab951-d26c-4e89-b374-26c7b82b2105" />

mkdir backupdir
 
mv backup.tar backupdir

cd backupdir
 
tar -tvf backup.tar
## OUTPUT
<img width="972" height="504" alt="image" src="https://github.com/user-attachments/assets/5f1c04c4-554e-497c-90e4-7054c88be186" />


tar -xvf backup.tar
## OUTPUT
<img width="405" height="76" alt="image" src="https://github.com/user-attachments/assets/c63b400d-116e-4212-9a8b-750a4e76c2eb" />

gzip backup.tar

ls .gz
## OUTPUT
 <img width="550" height="433" alt="image" src="https://github.com/user-attachments/assets/acf7b049-c16a-4238-95ba-172a402b2b27" />

gunzip backup.tar.gz
## OUTPUT
<img width="1632" height="128" alt="image" src="https://github.com/user-attachments/assets/746295f7-1e46-4283-998b-6b4b8c54589d" />

 
# Shell Script
```
echo '#!/bin/sh' > my-script.sh
echo 'echo Hello World‘; exit 0 >> my-script.sh
```
chmod 755 my-script.sh
./my-script.sh
## OUTPUT

 <img width="453" height="224" alt="image" src="https://github.com/user-attachments/assets/9938628a-5e43-4ea5-9ab4-009ad90cad08" />

cat << stop > herecheck.txt
```
hello in this world
i cant stop
for this non stop movement
stop
```

cat herecheck.txt
## OUTPUT

<img width="432" height="128" alt="image" src="https://github.com/user-attachments/assets/e95d696c-66f6-46c8-a388-efb3945cfdd1" />

cat < scriptest.sh 
```bash
\#!/bin/sh
echo “File name is $0 ”
echo "File name is " `basename $0`
echo “First arg. is ” $1
echo “Second arg. is ” $2
echo “Third arg. is ” $3
echo “Fourth arg. is ” $4
echo 'The $@ is ' $@
echo 'The $\# is ' $1#
echo 'The $$ is ' $$
ps
^d
 ```

cat scriptest.sh 
```bash
\#!/bin/sh
echo “File name is $0 ”
echo "File name is " `basename $0`
echo “First arg. is ” $1
echo “Second arg. is ” $2
echo “Third arg. is ” $3
echo “Fourth arg. is ” $4
echo 'The $@ is ' $@
echo 'The $\# is ' $\#
echo 'The $$ is ' $$
ps
```
 
chmod 777 scriptest.sh
 
./scriptest.sh 1 2 3

## OUTPUT

 <img width="797" height="437" alt="image" src="https://github.com/user-attachments/assets/e5b00c83-3241-4342-bda3-ef630a7114c4" />

ls file1
## OUTPUT
<img width="293" height="74" alt="image" src="https://github.com/user-attachments/assets/1ab10923-065b-406c-84f1-50bb6b0851e3" />

echo $?
## OUTPUT 
./one
bash: ./one: Permission denied
 <img width="272" height="77" alt="image" src="https://github.com/user-attachments/assets/f649cca1-fb35-417d-bed3-87febbd506b2" />

echo $?
## OUTPUT 
 <img width="361" height="71" alt="image" src="https://github.com/user-attachments/assets/014cca61-0dd7-46ae-a4dd-17d204940953" />

abcd
 
echo $?
 ## OUTPUT
<img width="361" height="71" alt="image" src="https://github.com/user-attachments/assets/b2514f71-5095-4a0c-8a5b-39b2f8539a91" />


 
# mis-using string comparisons

cat < strcomp.sh 
```bash
\#!/bin/bash
val1=baseball
val2=hockey
if [ $val1 \> $val2 ]
then
echo "$val1 is greater than $val2"
else
echo "$val1 is less than $val2"
fi
^d
```

cat strcomp.sh 
```bash
\#!/bin/bash
val1=baseball
val2=hockey
if [ $val1 \> $val2 ]
then
echo "$val1 is greater than $val2"
else
echo "$val1 is less than $val2"
fi
```
##OUTPUT

<img width="432" height="257" alt="image" src="https://github.com/user-attachments/assets/793c1d39-109f-488e-9237-1cb8b06788fb" />


chmod 755 strcomp.sh
 
./strcomp.sh 
## OUTPUT
<img width="692" height="152" alt="image" src="https://github.com/user-attachments/assets/e7e79c76-57d8-4c4d-8960-babc63f41992" />


# check file ownership
cat < psswdperm.sh 
```bash
\#!/bin/bash
if [ -O /etc/passwd ]
then
echo “You are the owner of the /etc/passwd file”
else
echo “Sorry, you are not the owner of the /etc/passwd file”
fi
^d
```

cat psswdperm.sh 
```bash
/#!/bin/bash
if [ -O /etc/passwd ]
then
echo “You are the owner of the /etc/passwd file”
else
echo “Sorry, you are not the owner of the /etc/passwd file”
fi
 ```
./psswdperm.sh
## OUTPUT
<img width="651" height="212" alt="image" src="https://github.com/user-attachments/assets/d7724185-9f86-48d1-9060-a19a8927ed7f" />

# check if with file location
cat>ifnested.sh 
```bash
\#!/bin/bash
if [ -e $HOME ]
then
echo “$HOME The object exists, is it a file?”
if [ -f $HOME ]
then
echo “Yes,$HOME it is a file!”
else
echo “No,$HOME it is not a file!”
if [ -f $HOME/.bash_history ]
then
echo “But $HOME/.bash_history is a file!”
fi
fi
else
echo “Sorry, the object does not exist”
fi
^d
```
cat ifnested.sh 
```
\#!/bin/bash
if [ -e $HOME ]
then
echo “$HOME The object exists, is it a file?”
if [ -f $HOME ]
then
echo “Yes,$HOME it is a file!”
else
echo “No,$HOME it is not a file!”
if [ -f $HOME/.bash_history ]
then
echo “But $HOME/.bash_history is a file!”
fi
fi
else
echo “Sorry, the object does not exist”
fi
```

./ifnested.sh 
## OUTPUT

<img width="610" height="247" alt="image" src="https://github.com/user-attachments/assets/99b111e1-2ac7-466f-a4a4-6132ebebbde8" />


# using numeric test comparisons
cat > iftest.sh 
```bash
\#!/bin/bash
val1=10
val2=11
if [ $val1 -gt 5 ]
then
echo “The test value $val1 is greater than 5”
fi
if [ $val1 -eq $val2 ]
then
echo “The values are equal”
else
echo “The values are different”
fi
^d
```


cat iftest.sh 
```bash
\#!/bin/bash
val1=10
val2=11
if [ $val1 -gt 5 ]
then
echo “The test value $val1 is greater than 5”
fi
if [ $val1 -eq $val2 ]
then
echo “The values are equal”
else
echo “The values are different”
fi
```

$ chmod 755 iftest.sh
 
$ ./iftest.sh 
##OUTPUT
<img width="613" height="166" alt="image" src="https://github.com/user-attachments/assets/7cf6cf11-4ba7-472b-9d0b-7445a0732b17" />

# check if a file
cat > ifnested.sh 
```bash
\#!/bin/bash
if [ -e $HOME ]
then
echo “$HOME The object exists, is it a file?”
if [ -f $HOME ]
then
echo “Yes,$HOME it is a file!”
else
echo “No,$HOME it is not a file!”
if [ -f $HOME/.bash_history ]
then
echo “But $HOME/.bash_history is a file!”
fi
fi
else
echo “Sorry, the object does not exist”
fi
^d
```

cat ifnested.sh 
```bash
\#!/bin/bash
if [ -e $HOME ]
then
echo “$HOME The object exists, is it a file?”
if [ -f $HOME ]
then
echo “Yes,$HOME it is a file!”
else
echo “No,$HOME it is not a file!”
if [ -f $HOME/.bash_history ]
then
echo “But $HOME/.bash_history is a file!”
fi
fi
else
echo “Sorry, the object does not exist”
fi
```

$ chmod 755 ifnested.sh
 
$ ./ifnested.sh 
##OUTPUT
<img width="690" height="193" alt="image" src="https://github.com/user-attachments/assets/2e8d3731-a341-4dfa-a207-5ef7993bd25b" />

# looking for a possible value using elif
cat elifcheck.sh 
```bash
\#!/bin/bash
if [ $USER = Ram ]
then
echo "Welcome $USER"
echo "Please enjoy your visit"
elif [ $USER = Rahim ]
then
echo "Welcome $USER"
echo "Please enjoy your visit"
elif [ $USER = Robert ]
then
echo "Special testing account"
elif [ $USER = gganesh ]
then
echo "$USER, Do not forget to logout when you're done"
else
echo "Sorry, you are not allowed here"
fi
```

$ chmod 755 elifcheck.sh
 
$ ./elifcheck.sh 
## OUTPUT
<img width="702" height="152" alt="image" src="https://github.com/user-attachments/assets/18c4caf5-0f5c-43e5-a8de-34cb2eb9d749" />


# testing compound comparisons
cat> ifcompound.sh 
```bash
\#!/bin/bash
if [ -d $HOME ] && [ -w $HOME ]
then
echo "The file exists and you can write to it"
else
echo "I cannot write to the file"
fi
```
$ chmod 755 ifcompound.sh
$ ./ifcompound.sh 
## OUTPUT
<img width="693" height="145" alt="image" src="https://github.com/user-attachments/assets/008e9dab-d561-47e7-ae5b-29fe6e0629b7" />

# using the case command
cat >casecheck.sh 
```bash
case $USER in
Ram | Robert)
echo "Welcome, $USER"
echo "Please enjoy your visit";;
Rahim)
echo "Special testing account";;
gganesh)
echo "$USER, Do not forget to log off when you're done";;
*)
echo "Sorry, you are not allowed here";;
esac
```
$ chmod 755 casecheck.sh 
 
$ ./casecheck.sh 
## OUTPUT
 <img width="357" height="117" alt="image" src="https://github.com/user-attachments/assets/f5d902c7-b80e-4007-a9c9-5c5e174f1d23" />

cat > whiletest
```bash
#!/bin/bash
#while command test
var1=10
while [ $var1 -gt 0 ]
do
echo $var1
var1=$[ $var1 - 1 ]
done
```
$ chmod 755 whiletest.sh
 
$ ./whiletest.sh
## OUTPUT
 <img width="366" height="339" alt="image" src="https://github.com/user-attachments/assets/b743033e-cd6a-4f0d-9490-9ca98b655ab0" />

cat untiltest.sh 
```bash
\#using the until command
var1=100
until [ $var1 -eq 0 ]
do
echo $var1
var1=$[ $var1 - 25 ]
done
``` 
$ chmod 755 untiltest.sh
## OUTPUT
<img width="527" height="171" alt="image" src="https://github.com/user-attachments/assets/43f09f1d-bcbd-4e01-97ab-ac0855dfef98" />

 
 
cat forin1.sh 
```bash
\#!/bin/bash
\#basic for command
for test in Alabama Alaska Arizona Arkansas California Colorado
do
echo The next state is $test
done
 ```
 
$ chmod 755 forin1.sh
## OUTPUT
<img width="658" height="242" alt="image" src="https://github.com/user-attachments/assets/d59933a6-5881-41d6-a07f-016a0e7465ea" />

 
cat forin2.sh 
```bash
\#!/bin/bash
\# another example of how not to use the for command
for test in I don't know if this'll work
do
echo “word:$test”
done
 ```
 
$ chmod 755 forin2.sh
 
cat forin2.sh 
```bash
\#!/bin/bash
\# another example of how not to use the for command
for test in I don't know if this'll work
do
echo “word:$test”
done
```
$ chmod 755 forin2.sh
 
$ ./forin2.sh 
## OUTPUT
<img width="653" height="216" alt="image" src="https://github.com/user-attachments/assets/a9dc3b07-385e-4228-a3e9-bc0615cb53b1" />

cat forin3.sh 
```bash
\#!/bin/bash
\# another example of how not to use the for command
for test in I don\'t know if "this'll" work
do
echo "word:$test"
done
```
$ ./forin3.sh 
## OUTPUT
<img width="584" height="246" alt="image" src="https://github.com/user-attachments/assets/0c8a7a6f-21be-403e-98c3-23ca8d519ac5" />

cat forin1.sh 
```bash
#!/bin/bash
# basic for command
for test in Alabama Alaska Arizona Arkansas California Colorado
do
echo The next state is $test
done
```
$ chmod 755 forin1.sh

## OUTPUT
<img width="364" height="220" alt="image" src="https://github.com/user-attachments/assets/4972c793-8efe-42d6-bd2a-fba594db8581" />

cat forinfile.sh 
```bash
#!/bin/bash
# reading values from a file
file="cities"
for state in `cat $file`
do
echo "Visit beautiful $file“
done
```
$ chmod 777 forinfile.sh
$ cat cities
Hyderabad
Alampur
Basara
Warangal
Adilabad
Bhadrachalam
Khammam




cat forctype.sh 
```bash
#!/bin/bash
# testing the C-style for loop
for (( i=1; i <= 5; i++ ))
do
echo "The value of i is $i"
done
````
$ chmod 755 forctype.sh
$ ./forctype.sh 
## OUTPUT
<img width="235" height="173" alt="image" src="https://github.com/user-attachments/assets/c73fcafe-9f3b-4474-8e41-2787c52ae051" />

cat forctype1.sh 
```bash
#!/bin/bash
# multiple variables
for (( a=1, b=5; a <= 5; a++, b-- ))
do
echo "$a - $b"
done
```
$ chmod 755 forctype.sh
$ ./forctype1.sh 
## OUTPUT
<img width="369" height="224" alt="image" src="https://github.com/user-attachments/assets/e45f4589-18c1-4c53-86fa-55af89f189ba" />

cat fornested1.sh 
```bash
#!/bin/bash
# nesting for loops
for (( a = 1; a <= 3; a++ ))
do
echo "Starting loop $a:"
for (( b = 1; b <= 3; b++ ))
do
echo " Inside loop: $b"
done
done
```
$ chmod 755 fornested1.sh
 
$ ./fornested1.sh 
 ## OUTPUT

 <img width="323" height="387" alt="image" src="https://github.com/user-attachments/assets/6e3c2141-a0ff-446c-8aa3-8c5963affd52" />

cat forbreak.sh 
```bash
#!/bin/bash
# breaking out of a for loop
for var1 in 1 2 3 4 5
do
if [ $var1 -eq 3 ]
then
break
fi
echo "Iteration number: $var1"
done
echo "The for loop is completed“
```
## OUTPUT

$ chmod 755 forbreak.sh
 
$ ./forbreak.sh 
 <img width="266" height="104" alt="image" src="https://github.com/user-attachments/assets/015f2194-c6ce-4b77-b53d-32a1aae6c07b" />

cat forbreak.sh 
```bash
#!/bin/bash
# breaking out of a for loop
for var1 in 1 2 3 4 5
do
if [ $var1 -eq 3 ]
then
continue
fi
echo "Iteration number: $var1"
done
echo "The for loop is completed“
```

 
$ chmod 755 forcontinue.sh
 
$ ./forcontinue.sh 
## OUTPUT
 <img width="331" height="178" alt="image" src="https://github.com/user-attachments/assets/a0feaafe-1ec1-4db1-86bb-a3d23eef128f" />

cat exread.sh 
```bash
#!/bin/bash
# testing the read command
echo -n "Enter your name: "
read name
echo "Hello $name, welcome to my program. "
 ```
 
$ chmod 755 exread.sh 
 
$ ./exread.sh 
## OUTPUT

<img width="389" height="105" alt="image" src="https://github.com/user-attachments/assets/c878d186-4662-4c9c-96d9-5a8f2afbd8ae" />

 cat exread1.sh
```bash
#!/bin/bash
# testing the read command
read -p "Enter your name: " name
echo "Hello $name, welcome to my program. “
``` 
$ chmod 755 exread1.sh 

## OUTPUT

<img width="400" height="107" alt="image" src="https://github.com/user-attachments/assets/efb752a1-31b3-4756-9f5a-583d82bf153f" />


$ ./exread1.sh 
 
cat funcex.sh
```bash
#!/bin/bash
# trying to access script parameters inside a function
function func {
echo $[ $1 * $2 ]
}
if [ $# -eq 2 ]
then
value=`func $1 $2`
echo "The result is $value"
else
echo "Usage: badtest1 a b"
fi
```
## OUTPUT
 ./funcex.sh 

 <img width="331" height="82" alt="image" src="https://github.com/user-attachments/assets/c3af5577-f5be-40b9-9ab0-ee4d194a53db" />

 ./funcex.sh 1 2

 <img width="274" height="81" alt="image" src="https://github.com/user-attachments/assets/7e9a306e-13b9-4cbf-8d98-574499625195" />

cat argshift.sh
```bash
#!/bin/bash 
 while (( "$#" )); do 
  echo $1 
  shift 
done
```
$ chmod 777 argshift.sh

## OUTPUT
$ ./argshift.sh 1 2 3
 <img width="335" height="122" alt="image" src="https://github.com/user-attachments/assets/8049f833-b898-470e-850f-9f23a3a4699d" />

 cat argshift1.sh
```bash
 #/bin/bash 
 # store arguments in a special array 
args=("$@") 
# get number of elements 
ELEMENTS=${#args[@]} 
 # echo each element in array  
# for loop 
for (( i=0;i<$ELEMENTS;i++)); do 
    echo ${args[${i}]} 
done
```
$ chmod 777 argshift.sh
## OUTPUT
$ ./argshift.sh 1 2 3
 <img width="309" height="127" alt="image" src="https://github.com/user-attachments/assets/aa818b46-7685-4448-b308-d2befbe32124" />

cat argshift.sh
```bash
#!/bin/bash 
set -x 
while (( "$#" )); do 
  echo $1 
  shift 
done
set +x
```
## OUTPUT
 ./argshift.sh 1 2 3
 
 <img width="509" height="421" alt="image" src="https://github.com/user-attachments/assets/cf43103a-5632-423f-943f-e4454bdd1acf" />

cat > nc.awk
```bash
BEGIN{}
{
print len=length($0),"\t",$0 
wordcount+=NF
chrcnt+=len
}
END {
print "total characters",chrcnt 
print "Number of Lines are",NR
print "No of Words count:",wordcount
}
 ```
cat>data.dat
```bash
bcdfghj
abcdfghj
bcdfghj
ebcdfghj
bcdfghj
ibcdfghj
bcdfghj
obcdfghj
bcdfghj
ubcdfghj
```
awk -f nc.awk data.dat
## OUTPUT 
 <img width="411" height="366" alt="image" src="https://github.com/user-attachments/assets/45788583-2b33-42b6-9e9e-e5e60d91c881" />

cat > palindrome.sh
```bash
#num=545
echo "Enter the number"
read num
s=0
rev=""
temp=$num
while [ $num -gt 0 ]
do
	# Get Remainder
	s=$(( $num % 10 ))
	# Get next digit
	num=$(( $num / 10 ))
	# Store previous number and
	# current digit in reverse
	rev=$( echo ${rev}${s} )
done
if [ $temp -eq $rev ];
then
	echo "Number is palindrome"
else
	echo "Number is NOT palindrome"
fi
```
## OUTPUT 
<img width="290" height="131" alt="image" src="https://github.com/user-attachments/assets/59c8236f-2751-4f17-a4d1-137c3323a273" />


# RESULT:
The Commands are executed successfully.
