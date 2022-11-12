Title: SegPy: A pipeline for segregation analysis

Authors: Saeid Amiri, Dan Spiegelman, Sali Farhan 

Abstract:
Segregation is a process to explore the genetic variant in a sample of sequence data...... This paper reports on the implementation and validation of segregation analysis in a segpy module on top spark apache. In support of open science, we provide open-source software, Python, and protocols implementing the new techniques


Availability ad implementation
Source codes are available at https://github.com/neurobioinfo/segpy. 


1- introduction
We implemented and released a new pipepline SegPy that run the segregation analysis that is continously updated to support state-of-art  segregation analysis. The SegPy module is developed on top of [Hail, hail==0.2.81](https://hail.is/), and [spark-3.1.2-bin-hadoop3.2](https://spark.apache.org/downloads.html). Hail module is an open-source, scalable framework for exploring and analyzing genomic data which is a module in Python on the top of Apache Spark.

2- Methods

3- Usage 
????


4 conclusion 

SegPy can be used on PC and HPC, since it is on top Spark-Apache, we also developed a job scheduler (SegPy.svn) which is very useful for 
HPC slurm system, and users require minimal computer skill to run the python codes. 

Data availability statement
The pipeline source is available in GitHub and freely accessible. 
 

Reference: 
 