Welcome to the mirarablab wiki!
The github repository global available here:
	https://github.com/smirarab/global 

Has many handy tools that we use for many purposes like comparing trees, and computing RF distances between estimated and true gene trees and species trees, summarizing bootstrap information of the trees, converting fasta alignments to phylip, and many other useful commands. 

The newick utility is another set of useful commands that we frequently use for many purposes like rerooting, displaying, getting leafsets, computing branch lengths, editing trees, contracting low branches, collapsing trees into clades, et. You would download the latest version here:

	http://cegg.unige.ch/newick_utils

They provided examples and tutorial that you would use. 



# TSCC: 

# Useful commands:

## yqd

yqd ‹user=<username> to see why the job is waiting. If you want to check
who is using the queue at any point, you can simply grep for your home
queue name with

qstat |grep home-mirarab

### Example:

yqd --user=chaos
8619219 (chaos home-mirarab 1x16 [] 17:08:20): 0 nodes unreserved
8619220 (chaos home-mirarab 1x16 [] 17:07:18): 0 nodes unreserved
8628177[100] (chaos condo 1x1 [] 0:32:58): unable to diagnose reason for continued queueing
8628177[101] (chaos condo 1x1 [] 0:32:58): unable to diagnose reason for continued queueing
8628177[102] (chaos condo 1x1 [] 0:32:58): unable to diagnose reason for continued queueing


## lsjobs
To use the hotel, pdafm, and gpu-hotel nodes, you would submit a job via qsub with "-q hotel", "-q pdafm", or "-q gpu-hotel", respectively. 

To check the status for each set of nodes, we could use the command "lsjobs" script, which is accessible to users, so you can survey node availability before deciding which queue will most likely get you the fastest response.
 
### Example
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
## timeleft

Another script, "timeleft", will tell you how much time remains on a job's requested walltime--an upper limit to the amount of time that it will continue to occupy a node.

### Example
[root@tscc-login1 ~]# timeleft tscc-3-[01]
35:09:28 4710623 tscc-3-0
45:34:08 4712658 tscc-3-1
