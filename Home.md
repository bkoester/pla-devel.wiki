Welcome to the pla-devel wiki!
# Introduction
This project contains code and data associated with Practical Learning Analytics. To start, it is intended for sharing of code and data within the group of local developers. It may eventually branch off to the actual MOOC project or be set up to simply fork to a repository that will be accessible to MOOC participants.

# Organization
A body of code and data tables (student.course.csv, student.record.csv and see below) form the basis of this project.

##Code
Content of the code is driven by an initial list of questions address by the course. Several advanced analyses which overlap with these questions are also included. The code will ultimately be delivered as a set of files, although it may turn out that it is best to just merge all files into one. Certainly the simplest of these questions may be easily coded and merge into the master analysis. Everything is written in R, and we make use of R packages `gplots, treemap,` and `optmatch` which are called using `library()` in R, but must be [installed from the command line](https://stat.ethz.ch/R-manual/R-devel/library/utils/html/install.packages.html) or [Rstudio](https://www.youtube.com/watch?v=u1r5XTqrCTQ) locally if they are not already.

Once you have a local copy of these .R files, you can cut-and-paste the commands (in gray) below. You'll need to change the paths (e.g. "~/aim-analytics/PLA-MOOC/) to reflect where these files are downloaded and stored on your machine. 

**`grade.penalty.module.R`**: This does course-by-course grade penalty analysis, exploring in which courses grade penalties are large and for which students they are large. It also has options to using regression and matching to try to isolate particular effects. _Ex: What is the grade penalty in Physics 135 and is it different between genders? Are there differences after matching or regression?_ Note that this makes use of the `optmatch` package. Run these commands in R (replacing the paths as needed!):

1. `R> sr <- read.csv("~/aim-analytics/PLA-MOOC/student.record.csv")`
2. `R> sc <- read.csv("~/aim-analytics/PLA-MOOC/student.course.csv")`
3. `R> source('~/aim-analytics/PLA-MOOC/grade.penalty.module.R')`
4. `R> out <- grade.penalty(sr,sc,'PHYSICS',135,GROUP='GENDER',REGRESSION=TRUE,MATCHING=TRUE,PDF=FALSE)`

**`course.persistence.module.R`**: This does course-to-course persistence analysis: given the grade a student received in a course, what is the probability they took another course?. _Ex: What is the probability that a student that got a B in Physics 140 (Physics I) later took Physics 240 (Physics II)?_ Run these commands in R (replacing the paths as needed!):

1. `R> sr <- read.csv("~/aim-analytics/PLA-MOOC/student.record.csv")`
2. `R> sc <- read.csv("~/aim-analytics/PLA-MOOC/student.course.csv")`
3. `R> source('~/aim-analytics/PLA-MOOC/course.persistence.module.R')`
4. `R> hh <- course.persistence.setup(sr,sc,'PHYSICS','PHYSICS',140,240,TITLE='Physics 140 -- > 240: Gender',PDF=TRUE)`
5. `R> hh <- course.persistence.setup(sr,sc,'PHYSICS','PHYSICS',140,240,TYPE='MAJOR1_DEPT',
                                               GROUP1='Physics Department',GROUP2='Chemistry Department',
                                               TITLE='Physics 140 -- > 240: MAJOR',PDF=FALSE)`

**`course.pathways.treemaps.R`**: This asks two sets of questions. First, for some course of interest, which courses did students take before, during, and after that course and what kinds of grades did they get? And second, what were the eventual majors of those students? _Ex: What courses did students take before, during, and after Physics 140, and what were there eventual majors? This makes use of the `treemap` package._ Run these commands in R (replacing the paths as needed!):

1. `R> sr <- read.csv("~/aim-analytics/PLA-MOOC/student.record.csv")`
2. `R> sc <- read.csv("~/aim-analytics/PLA-MOOC/student.course.csv")`
3. `R> source('~/aim-analytics/PLA-MOOC/course.pathways.treemaps.R')`
4. `R> course.pathway.treemaps(sr,sc,"PHYSICS",140,TERM_RANGE=c(100,156), PDF=FALSE)`

**`course.pathways.barplots.R`**: This asks two sets of questions. First, for some course of interest, which courses did students take before, during, and after that course and what kinds of grades did they get? And second, what were the eventual majors of those students? This is basically an alternative visualization of the data rendered by `course.pathways.treemaps.R`. _Ex: What courses did students take before, during, and after Physics 140, and what were there eventual majors?_ Run these commands in R (replacing the paths as needed!):

1. `R> sr <- read.csv("~/aim-analytics/PLA-MOOC/student.record.csv")`
2. `R> sc <- read.csv("~/aim-analytics/PLA-MOOC/student.course.csv")`
3. `R> source('~/aim-analytics/PLA-MOOC/course.pathways.treemaps.R')`
4. `R> course.pathway.treemaps(sr,sc,"PHYSICS",140,TERM_RANGE=c(100,156), PDF=FALSE)`


##Data
These functions all run on synthetic data provided with this project, but may in principle be run on similarly-formatted data on local user data. The data come in two tables: a student-course table (`student.course.csv`) and student-record table (`student.record.csv`).

###Student Record Table

This includes one-time information about a student: major, gender, etc. This is one line per student.  
**ANONID**: Anonymous ID of the student, used to merge with columns of the student course table.    
**ADMIT_TERM**: Term of admission. Terms are have be re-numbered to preserve anonymity. The same consistent numbering convention is used for all “TERM” fields. These TERMS go back to TERM=53. 
**HSGPA**:  HSGPA as recomputed by admissions. Note that this contains ‘0’ as well, whose meaning is unclear.  
**LAST_ACT_MATH_SCORE**: ACT Math Score.  
**LAST_ACT_ENGL_SCORE**: “”  
**LAST_ACT_READ_SCORE**: “”  
**LAST_ACT_SCIRE_SCORE**: “”  
**LAST_ACT_COMP_SCORE**: “”  
**LAST_SATI_VERB_SCORE**: “”   
**LAST_SATI_MATH_SCORE**: “”  
**LAST_SATI_TOTAL_SCORE**: “”  
**MAJOR1_DESCR**: Full name of first undergraduate major degree.  
**MAJOR2_DESCR**: Full name of second undergraduate major degree.  
**MAJOR3_DESCR**: Full name of third undergraduate major degree.  
**MAJOR1_TERM**: The term that MAJOR1 was received, otherwise NA. Degree data become incomplete before TERM 80. Note that degree information goes back to at least TERM 10.

**MAJOR2_TERM**: The term that MAJOR2 was received, otherwise NA.  
**MAJOR3_TERM**: The term that MAJOR3 was received, otherwise NA.  
**MAJOR1_DEPT**: The department that awarded MAJOR1. This collapses some rare majors and may be preferable for anonymity.  
**MAJOR2_DEPT**: “”  
**MAJOR3_DEPT**: “”  
**STDNT_GROUP1**: Students are allowed up to two groups of 7 available groups denoted A-G.  
**STDNT_GROUP2**: “”  

###Student Course Table
Courses taken by a student and grade received are recorded here. This may be multiple lines per student.

**ANONID**: Anonymous ID of the student, used to merge with columns of the student record table.  
**SUBJECT**: Subject area of course.  
**CATALOG_NBR**: Catalog number of the course.  
**GRD_PTS_PER_UNIT**: Discrete numerical field ranging from 0-4, indicating the grade received.  
**GPAO**: Grade point in other classes.  
**CUM_GPA**: Actual CUM_GPA as of the term the course was taken.  
**DIV**: The division (science, humanities, etc.) of the SUBJECT.  
**ANON_INSTR_ID**: Anonymized instructor ID. I haven’t used this field much yet.  
**TERM**: Term the course was taken. This reaches TERM=60, which is also the minimum TERM for the ADMIT_TERM field in the student-record table.  
