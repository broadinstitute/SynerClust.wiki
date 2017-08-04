**1.** The minimal command to run SynerClust is the following:

<pre><code>/path/to/SynerClust/bin/synerclust.py -r /path/to/data_catalog.txt -w /working/directory/ -t /path/to/newick/tree.nwk [-n number_of_cores]</code></pre>

This will generate all the scripts that you need to run.

<br/>

**2.** The first script is a list of commands (one per input genome) to extract protein sequences and synteny information. All jobs are independent so they can be fully parallelized (each job uses only 1 core):

<pre><code>/working/directory/genomes/needed_extractions.cmd.txt</code></pre>

<br/>

**3.** You can then start the actual computation (in part parallelizable on a grid).

&nbsp;&nbsp;&nbsp;&nbsp;**a.**  If you want to run it in series, use:

<pre><code>/working/directory/jobs.sh</code></pre>

&nbsp;&nbsp;&nbsp;&nbsp;**b.**  If you want to run it in parallel, you will need to use the order of dependencies (since each internal node requies both its child nodes to be processed first) indicated in:

<pre><code>/working/directory/uger_jobs.sh</code></pre>

<br/>

**4.** Once all jobs are finished, to have an easy to read output of the clusters, simply run:

<pre><code>/working/directory/post_process_root.sh</code></pre>

