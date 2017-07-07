Welcome to the mirarablab wiki!
The github repository global available here:
	https://github.com/smirarab/global 

Has many handy tools that we use for many purposes like comparing trees, and computing RF distances between estimated and true gene trees and species trees, summarizing bootstrap information of the trees, converting fasta alignments to phylip, and many other useful commands. 

The newick utility is another set of useful commands that we frequently use for many purposes like rerooting, displaying, getting leafsets, computing branch lengths, editing trees, contracting low branches, collapsing trees into clades, et. You would download the latest version here:

	http://cegg.unige.ch/newick_utils

They provided examples and tutorial that you would use. 



# TSCC: 

## Useful commands:


yqd ‹user=<username> to see why the job is waiting. If you want to check
who is using the queue at any point, you can simply grep for your home
queue name with

qstat |grep home-mirarab

### example:

yqd --user=chaos
8619219 (chaos home-mirarab 1x16 [] 17:08:20): 0 nodes unreserved
8619220 (chaos home-mirarab 1x16 [] 17:07:18): 0 nodes unreserved
8628177[100] (chaos condo 1x1 [] 0:32:58): unable to diagnose reason for continued queueing
8628177[101] (chaos condo 1x1 [] 0:32:58): unable to diagnose reason for continued queueing
8628177[102] (chaos condo 1x1 [] 0:32:58): unable to diagnose reason for continued queueing
