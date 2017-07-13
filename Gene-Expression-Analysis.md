RNA-Seq is used to explore the types and amounts RNA in cells. As the expression of different genes, through transcription to RNA, generates different cell types, this is a very important aspect for understanding biology and human disease. In the first class, I introduced them to the concept of RNA-Seq and discussed how to make appropriate libraries. At a few points in the lecture, student were asked to discuss some questions with their neighbors before we discussed this at the whole class level.   
[Slides from Class 10](https://github.com/krthickman/Genomics-Technologies-and-Analysis-Course/blob/master/Class%2010%20-%20RNA-seq_public.pdf)  
[Discussion Questions](https://github.com/krthickman/Genomics-Technologies-and-Analysis-Course/blob/master/RNA-Seq%20Exercises.pdf)  

  
As we moved to discussion of expression analysis, like in the Genome Assembly Module, a toy exercise that used _A Tale of Two Cities_ as a template was used to model the process. In this case, students were given a sheet of the expected data and a set of "reads" to align with the "genome", and asked to discover the gene expression. In groups of 2-3, students matched the reads. As a class, we discussed the challenges of this, as well as the challenges with quantitating these reads. We then went on to discuss RNA-Seq library production and the types of sequences one gets from these experiments.  
[RNA-Seq Toy Alignments](https://github.com/krthickman/Genomics-Technologies-and-Analysis-Course/blob/master/RNA-Seq%20alignment.pdf)  
[In-class exercises](https://github.com/krthickman/Genomics-Technologies-and-Analysis-Course/blob/master/Expression%20Analysis%20Exercises.pdf) that go along with the alignment exercise and slides   
[Slides from Class 11](https://github.com/krthickman/Genomics-Technologies-and-Analysis-Course/blob/master/Class%2011%20-%20Expression%20Analysis.pdf)  
  
In the final set of lectures, we discussed single-cell RNA-seq. As our understanding of the importance of heterogeneity in cell behavior has grown, so has the importance of single-cell RNA profiling. The tools that enable this were discussed. In small group and whole class discussions, we discussed the questions in the exercises below. At the end of lecture, we discussed genetic testing, though the information on this is found in the Applications section of the site.   
[Slides from Class 12](https://github.com/krthickman/Genomics-Technologies-and-Analysis-Course/blob/master/Class%2012%20-%20single%20cell_public.pdf)   
[Exercises on Single-Cell RNA-Seq](https://github.com/krthickman/Genomics-Technologies-and-Analysis-Course/blob/master/Single-Cell%20RNA-Seq.pdf)  
 
  
In lab we performed an analysis of RNA-Seq data. We used Salmon for read mapping and Sleuth and wasabi packages in R to analyze the data. I used the [Salmon tutorial](https://combine-lab.github.io/salmon/getting_started/) as the basis for the lab for a number of reasons:
1. The data in the tutorial have a number of different conditions that allows us to do fun things in the final analysis.  
2. The data in the tutorial are from _Arabidopsis thaliana_ for which there is an easily accessible transcriptome.  
3. [Rob Patro](http://www.robpatro.com/redesign/), an Assistant Professor at StonyBrook University has an excellent analysis [tutorial for analysis](http://robpatro.com/blog/?p=291) based on these data on his blog.  
  
[Expression Analysis Lab Instructions](https://github.com/krthickman/Genomics-Technologies-and-Analysis-Course/blob/master/Lab%204.pdf)  
[Expression Analysis Lab Report Rubric](https://github.com/krthickman/Genomics-Technologies-and-Analysis-Course/blob/master/Lab%204%20Rubric.pdf)  
Though it says in the lab instructions that there will be a second week to analyze their own data, due to an overlapping research symposium that the students were presenting in, the second lab got cancelled. 
  
Changes I intend to make for next offering:
>1. Try to make the tutorial lab quicker and give students a few different data sets that they have 1.5 lab session to analyze.
>2. Downloading the data takes a long time, I would make students struggle with this a little as it is a large problem in the genomics space right now.






  
