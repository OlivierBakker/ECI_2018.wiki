## Introduction

The tutorials are written in R. R is a statistical programming language that is used for most of the (biomedical) research today. You may be familiar with programs like SPSS or Excel. R is similar in the sense that it also allows you to do many statistical analyses. However R is a programming language as well. To run lines of code in R you can enter the code in the console (bottom left panel in Rstudio). For example if we wanted to print the message "hello" we would enter `print("hello")` into the console and press enter. It will then execute the code and print the message. 

## Setting up R

In order to run the tutorial, you first needs to install R and R studio. To install R you can go to the following link and download and install it. Make sure to download the version for your operating system

https://cloud.r-project.org/

## Setting up Rstudio

Rstudio is a program that helps with running R easily. It can be downloaded using the following link.

https://www.rstudio.com/products/rstudio/download/

Once you have set up Rstudio, you can now use R. To make it a bit easier you can put the code in what is called a script. This is basically a text file where you can put lines of instructions written in the R language, which we call code. This way you can keep all the code in a single file. To make a script press the green plus sign in the top left corner of the screen (below file) and in the drop-down menu click `R script`. Now you have a new R script where you can put all of your code for the tutorial.

You can run lines of code in a script by selecting the lines with the cursor and pressing the `run` button (located on the top of the top left panel). Alternatively, you can select lines and press `ctrl + enter` to run lines of code. 

The data you load and statistics that are generated are stored in what is referred to as the `environment`. The environment is a place for R to store data and results and can be viewed in Rstudio in the top right panel. You can use the environment to quickly check if the code ran successfully, if a result is missing while you did run the code, something went wrong. If this happens you can try and figure out where the problem is or ask one of the assistants for help. 

## Installing Java
For the Single cell tutorial Java is also required. If you are following the other tutorials you can skip this step. If you do not have Java installed you can go to to following link and download it, please make sure you download the version for your operating system:

http://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html

Once downloaded install Java.

## Installing packages in R

Although R has a lot of functionality on it's own there are many packages (also called libraries) which extend it's functionality with additional features.  These can be installed using the function `install.packages` and the package name. If you get a message containing `update [a/s/n]` in black text, you have some outdated packages, you can enter the `a` character and press `enter` to update the out of date packages. Some bio-informatics packages are also located in bioconductor, these are installed in a slightly different way. To install packages from this source use the code provided in the tutorial if applicable.

Once a package has been installed you can load it using the function `library("package")`. For packages used in this tutorial the code for installing and loading is provided.  

## Running the tutorial
Please make sure you get the installation of R, installing and loading of packages to work before continuing with the tutorial, if these are not completed successfully, the rest of the code will not work.

## Updating R
If you have R installed already make sure the version is at least 3.3 to make sure everything will run. Older versions might not work properly. If you have an older version please update it to the latest version. The following link details how to update R.

http://bioinfo.umassmed.edu/bootstrappers/bootstrappers-courses/courses/rCourse/Additional_Resources/Updating_R.html

## Frequently asked questions / useful tips

1) My plots are not showing up, what happened?
`You can run the function "dev.off()" or press the broom button (located on the top right of the plots window) to remove all the plots and start fresh`

2) My plots are really small and hard to read.
`In the plot panel in Rstudio you can click the zoom button to enlarge`

3) I am getting '[a/s/n]' when installing packages, what do I do?
`This means it needs to update some already install packages, "a" means to update all packages`

4) When installing packages I see lots of red text, is this bad?
`No, usually this is not a problem. Only if it says `error` or `warning` there is a problem.`
`Please make sure you read the black text though, this is usually important when installing packages.`

5) I am getting an error: "error setting default locale"
Run the following code, afterwards restart R

`system('defaults write org.R-project.R force.LANG en_US.UTF-8')`
