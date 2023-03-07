__TOC__
= Prepare =
== Objective ==
* To finish homework assignment
* 
== Duration ==
* Time estimated 1 h; taken 1 h;
* Date started: Mar 7th
* Date completed: Mar 7th
= Content =
== what is [https://biit.cs.ut.ee/gprofiler/gost g:profiler] ==
* a bioinformatics tool that allows researchers to analyze and interpret large-scale biological data.
* a web-based application does:
** gene ontology analysis
** pathway analysis
** other functional annotation tools (functional profiling of genes and proteins)
** visualization options to facilitate data interpretation (bar graphs, heatmaps, and network graphs etc.)
== how to do g:Profiler analysis? ==
Run g:profiler enrichment analysis using the given [https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt gene list].
* Data sources : Reactome, Go biologoical process, and Wiki pathways
* Multiple hypothesis testing - Benjamini hochberg
Step 1: query set-up
* using the given [https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt gene list]
* Set Advanced options -> Significance threshold -> Benjamini-Hochberg FDR
* In ''Data sources'' select:
** Reactome
** Go biological process
** Wiki pathways
Step 2: interpretation
1. What is the top term returned in each data source?
* 1 GO:BP GO:0002376 immune system process 3.365×10-152
2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click * on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and  number of genes in your query that are also in your term)

* How many genes from our query are found in the above genesets?

* Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?

* Which of the 4 ovarian cancer expression subtypes do you think this list represents?

* Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?

== Conclusion ==
* Know a gene annotation resources
* Next step: Keep working on week 6 content
