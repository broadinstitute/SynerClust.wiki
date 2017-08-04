Initialize your environnement (if on UGE):

<pre><code>use Python-2.7
use UGER</code></pre>

The minimal command to run SynerClust is the following:

<pre><code>/path/to/SynerClust/bin/synerclust.py -r /path/to/data_catalog.txt -w /working/directory/ -t /path/to/newick/tree.nwk --run uger [-n number_of_cores]</code></pre>

The results will be written in the root node folder but symlinks can be found in the main "results" folder.

To keep track of progress, you can check the "completion.txt" file for node completion messages.  
If any node fails a message will be written to the "not_completed" file, unless it is because the UGE system killed the job in which case you will have to check in the "logs/" folder