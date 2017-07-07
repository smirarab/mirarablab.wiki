# Clusters and Resources

## Comet
## Ranch
## CALAB
## Toranj
## TSCC


### Useful commands: 


### yqd

yqd ‹user=<username> to see why the job is waiting. If you want to check
who is using the queue at any point, you can simply grep for your home
queue name with

~~~
qstat |grep home-mirarab
~~~

### Example:

~~~
yqd --user=chaos
8619219 (chaos home-mirarab 1x16 [] 17:08:20): 0 nodes unreserved
8619220 (chaos home-mirarab 1x16 [] 17:07:18): 0 nodes unreserved
8628177[100] (chaos condo 1x1 [] 0:32:58): unable to diagnose reason for continued queueing
8628177[101] (chaos condo 1x1 [] 0:32:58): unable to diagnose reason for continued queueing
8628177[102] (chaos condo 1x1 [] 0:32:58): unable to diagnose reason for continued queueing
~~~

### lsjobs
To use the hotel, pdafm, and gpu-hotel nodes, you would submit a job via qsub with "-q hotel", "-q pdafm", or "-q gpu-hotel", respectively. 

To check the status for each set of nodes, we could use the command "lsjobs" script, which is accessible to users, so you can survey node availability before deciding which queue will most likely get you the fastest response.
 
~~~
[root@tscc-login1 ~]# lsjobs --property=hotel-node | grep FREE
tscc-0-27: 4712549/serein/hotelx4 4712724[119]/jus022/hotelx2 4712724[125]/jus022/hotelx2 4712724[126]/jus022/hotelx2 FREEx6
tscc-0-32: 4682258/esticca/hotelx1 4682272/esticca/hotelx1 4712414/pedge/hotelx2 4712432/pedge/hotelx2 4712528/serein/hotelx4 4712724[115]/jus022/hotelx2 4712724[118]/jus022/hotelx2 4712794/cipres_test/hotelx1 FREEx1
tscc-0-62: 4656595/gpratt/hotelx8 4712724[127]/jus022/hotelx2 4712724[93]/jus022/hotelx2 4712724[94]/jus022/hotelx2 FREEx2

[root@tscc-login1 ~]# lsjobs --property=pdafm-node
tscc-4-0: 4712599/qiw034/pdafmx10 FREEx22
tscc-4-1: FREEx32

[root@tscc-login1 ~]# lsjobs --property=gpu-hotel-node
tscc-gpu-5-8: FREEx12
tscc-gpu-7-7: FREEx12
tscc-gpu-7-8: FREEx12
~~~
### timeleft

Another script, "timeleft", will tell you how much time remains on a job's requested walltime--an upper limit to the amount of time that it will continue to occupy a node.

~~~
[root@tscc-login1 ~]# timeleft tscc-3-[01]
35:09:28 4710623 tscc-3-0
45:34:08 4712658 tscc-3-1
~~~
### gbalance/gstatement

To show amounts of resources available on TSCC you would use the command gbalance or gstatement commands to check usage. gstatement provides more detailed information regarding the cluster resources usage.


~~~
gbalance -p mirarab-group
Id  Name          Amount Reserved Balance CreditLimit Available
--- ------------- ------ -------- ------- ----------- ---------
533 mirarab-group 160165        0  160165           0    160165
~~~

~~~
gstatement -p mirarab-group
################################################################################
#
# Statement for project mirarab-group
# Includes account 533 (mirarab-group)
# Generated on Fri Jul  7 16:24:04 2017.
# Reporting account activity from -infinity to now.
#
################################################################################

Beginning Balance:                    0
------------------ --------------------
Total Credits:                   816149
Total Debits:                   -655984
------------------ --------------------
Ending Balance:                  160165

############################### Credit Detail ##################################
Object  Action  JobId   Amount Time
------- ------- ------- ------ -------------------
Account Deposit         407865 2015-10-20 13:34:20
Job     Refund               1 2016-10-14 12:14:48
Job     Refund               1 2016-10-14 12:15:11
Job     Refund               1 2016-10-14 12:15:35
Job     Refund               1 2016-10-14 12:15:59
Job     Refund               1 2016-10-14 12:16:22
Job     Refund               1 2016-10-14 12:16:45
Job     Refund               1 2016-10-14 12:17:07
Job     Refund               1 2016-10-14 12:17:30
Job     Refund               1 2016-10-14 12:17:53
Job     Refund               1 2016-10-14 12:18:16
Job     Refund               1 2016-10-14 12:18:39
Job     Refund               1 2016-10-14 12:19:01
Account Deposit         407865 2016-11-21 08:11:43
Job     Refund  7521153    384 2017-01-24 14:05:27
Job     Refund              23 2017-07-01 12:38:01

############################### Debit Detail ###################################

Object  Action   JobId         Project       User     Machine Amount  Time
------- -------- ------------- ------------- -------- ------- ------- -------------------
Job     Charge   3820815       mirarab-group esayyari TSCC         -1 2015-12-01 20:18:35
Job     Charge   3820823       mirarab-group esayyari TSCC         -1 2015-12-01 20:30:18
Job     Charge   3820825       mirarab-group esayyari TSCC         -1 2015-12-01 20:36:32
Job     Charge   3820827       mirarab-group esayyari TSCC         -1 2015-12-01 20:41:11
Job     Charge   3822304       mirarab-group esayyari TSCC         -1 2015-12-02 05:06:10
Job     Charge   3822442       mirarab-group esayyari TSCC         -1 2015-12-03 05:00:22
Job     Charge   3861688       mirarab-group esayyari TSCC         -1 2015-12-08 19:20:27
Job     Charge   3861691       mirarab-group esayyari TSCC         -2 2015-12-08 19:24:12
Job     Charge   3861730       mirarab-group esayyari TSCC        -22 2015-12-08 21:06:48
Job     Charge   3861745       mirarab-group esayyari TSCC         -2 2015-12-08 21:20:17
Job     Charge   3861747       mirarab-group esayyari TSCC         -3 2015-12-08 21:31:02
Job     Charge   3861750       mirarab-group esayyari TSCC        -15 2015-12-08 21:48:39
Job     Charge   3861759       mirarab-group esayyari TSCC         -9 2015-12-08 22:03:19
Job     Charge   3861803       mirarab-group esayyari TSCC         -3 2015-12-08 22:25:16
Job     Charge   3861818       mirarab-group esayyari TSCC        -15 2015-12-08 22:51:15
Job     Charge   3862281       mirarab-group esayyari TSCC         -2 2015-12-08 23:04:05
Job     Charge   3862282       mirarab-group esayyari TSCC        -14 2015-12-08 23:18:23
############################### End of Report ##################################
~~~
## Rscript

### ggplot2
### reshape2 and reshape
### plyr
### scales

# Setup accounts for new users in CALAB:
This is only useful for the admin of the CALAB who has the root access to CALAB servers. To add accounts, use the following command:

~~~
sudo useradd -b /calab_data/mirarab/home/ -m -g GID_NUMBER -c "FIRST LAST" -s /bin/bash -u UID_NUMBER USERNAME
~~~

Where where GID_NUMBER is the appropriate value (e.g. group mirabab is 2000)
UID_NUMBER is in the appropriate range (e.g. users in mirabab would be in the 2000 - 2999 range)

To associate the user with the proper research group. Slurm sets things up like this for accounting purposes. 
~~~
sudo sacctmgr add user USERNAME Account=GROUP_ACCT
~~~

where GROUP_ACCT is: miragrp

To set up password for the user use:

sudo passwd user

Finally, to setup things in CALAB for the new users so that they could submit jobs follow these steps:

There are two files in root's homedir - node_passwd and node_shadow (~root/node_passwd, and ~root/node_shadow)


1. Hand edit those two files, adding in the new lines created in /etc/shadow and /etc/passwd when new accounts are created. Be careful, do not add anything after the last entry - i.e. no extra characters, no extra lines.

2) Use a simple for loop to distribute the files to the nodes:

~~~
for i in `sudo cat ~root/.rhosts`; do 
     sudo scp ~root/node_passwd $i:/etc/passwd; 
     sudo scp ~root/node_shadow $i:/etc/shadow; 
done
~~~
This will update the nodes. However, to make it persistent on reboots:

3) Mount the VNFS
~~~
sudo perceus vnfs mount ubuntu_trusty_stateless_calab
~~~
4) Copy the files to the VNFS
~~~
sudo cp -p ~root/node_passwd /mnt/ubuntu_trusty_stateless_calab/etc/passwd
sudo cp -p ~root/node_shadow /mnt/ubuntu_trusty_stateless_calab/etc/shadow
~~~
5) Repackage the VNFS

sudo perceus vnfs umount ubuntu_trusty_stateless_calab

For pylauncher they should add their id_rsa.pub into authorized_keys
As well as changing their bashrc so that they use my mira_adm python path


## Note for all users:

Users can ssh into the computing nodes while they are running, and for this users should add their public rsa key to their own  ~/.ssh/authorized_keys file. 

# Setup ssh keys:

You would follow the instruction here: https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys--2

But the general information would be to use "ssk-keygen" command.

## ssh-keygen

~~~
ssh-keygen -t rsa
Generating public/private rsa key pair.
Enter file in which to save the key (/home/demo/.ssh/id_rsa): 
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in /home/demo/.ssh/id_rsa.
Your public key has been saved in /home/demo/.ssh/id_rsa.pub.
The key fingerprint is:
4a:dd:0a:c6:35:4e:3f:ed:27:38:8c:74:44:4d:93:67 demo@a
The key's randomart image is:
+--[ RSA 2048]----+
|          .oo.   |
|         .  o.E  |
|        + .  o   |
|     . = = .     |
|      = S = .    |
|     o + = +     |
|      . o + o .  |
|           . o   |
|                 |
+-----------------+
~~~