When running [[step 1|Other Clusters (step-by-step)]], SynerClust generates the scripts for each internal node's processing. This is done using templates located in */path/to/SynerClust/bin*. *NewNodeShTemplate.sh* is the template used for the cluster jobs.

The beginning of the template contains the cluster-specific settings that you will probably want to edit based on your cluster's specifications. The keywords in all capital letters and starting with a # are the parts being replaced. A list is provided bellow the template:

<pre><code>#!/usr/bin/env bash

#$ -cwd
#$ -q #QUEUE
#$ -P #PROJECT
#$ -R yes

#$ -l h_vmem=#MEMORY
#$ -binding linear:#NUM_CORES
#$ -pe smp #NUM_CORES
#$ -e #WORKING_DIRlogs/#NODE_error.err
#$ -o #WORKING_DIRlogs/#NODE_out.log</code></pre>

Keywords:

<pre><code>#QUEUE    // Type of queue on the cluster
#PROJECT    // Project ID on the cluster
#MEMORY    // Amount of RAM requested
#NUM_CORES    // Number of cores requested
#WORKING_DIR    // Path to the run directory</code></pre>

<br/>

The 5 last lines are the actual tasks SynerClust needs to run, so it is better if you do not change them:
<pre><code>#SYNERCLUST_PATHWF_RunBlast.py #WORKING_DIRnodes/ #NODE #BLAST_EVAL #NUM_CORES #CHILD1 #CHILD2
#SYNERCLUST_PATHWF_MakeRoughClusters.py -dir #WORKING_DIRnodes/ -node #NODE -m #MIN_BEST_HIT -F #MIN_SYNTENIC_FRACTION #CHILD1 #CHILD2
#SYNERCLUST_PATHWF_RefineClusters.py -dir #WORKING_DIRnodes/ -t #NUM_CORES -node #NODE #CHILD1 #CHILD2 #NOSYNTENY
#SYNERCLUST_PATHWF_FinalizeNode.py -dir #WORKING_DIRnodes/#NODE/ -node #NODE -t #NUM_CORES -dist #MUTRATE
if [ -f #WORKING_DIRnodes/#NODE/NODE_COMPLETE ]; then echo "#NODE completed" >> #WORKING_DIRcompletion.txt ; else echo "#NODE did not complete" >> not_completed ; fi
</code></pre>
