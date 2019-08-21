#### Welcome to the HighPerformanceComputing wiki!

### Introduction:

A few years back, there were a limited number of computer programming languages on which high-level code could be developed. However, now we have so many programming languages like Fortran, Basic, C, C++, C#, Java or python and so on. One of the newest languages is “Julia”, which was built for the need of scientists and engineers. The first official publication was done 7 years back i.e. in 2012. Julia is considered as one of the strongest languages so far. Hence, in this project, we are going to check the comparison between C++ and Julia. Even we have built some programs in C++ which are faster than Serial Julia. We are going to compare those with Julia anyway.

### Programming in Julia:

#### Download and installation:

We have to download the Julia package from the official site (https://julialang.org/downloads/) as per the platform. For each platform, there is a different package and different way to install. Installation of Julia is easy. 

We can even work with Julia in different IDE like ATOM editor, Visual Studio, JetBrains, Vim, Emacs, Sublime text, Revise or in Jupiter Notebook.


We have done coding of Julia in Jupiter notebook. In Maximum code, we have applied time function to check how much time does it takes to execute the chunk of code. Here, I have taken the value of N = 1000. And I will let you know why I haven’t taken 10 thousand.

• An array of Integers: here we have taken an array of N values of integers between 1 to 10.
Time is taken to execute this chunk = 0.027797 seconds

• Sum of elements of the array: Here we have taken sum of elements of the array. And the time took was 0.000013 seconds

• Creating matrix and Matrix B of element N x N:
Time taken to create this matrix A = 0.053482, and for matrix B = 0.034162.

• Addition of the matrices: Here we have done the addition of the two matrices i.e. A and B. time taken to execute this code = 0.185976 seconds.

• Sum of the element of matrix A: we have take sum of each element of the matrix, and time is taken to execute this code = 0.046466

• Sum of diagonal elements of matrix A
Time is taken to execute this code = 0.006257 seconds

• Multiplication of two matrices and time took to run this code = 1.092619.

• Now all the above code is taken under a function sumMult() and calculated the time for the same.
Here, the time taken to execute the whole chunk = 0.771434 seconds, which include addition, multiplication, the sum of diagonal element and sum of the element of matrices is given. Now, this code takes less time to execute than the matrix multiplication of matrix A and Matrix B,
which was 1.092619 seconds, the difference between these is that we have not added print statement so that all the vales should be printed.

• Creating a file of 101 MB and coping that files content to another file:
Time taken to execute this code is 10.085212

• Created 100 files of 1MB each so that we can copy from those files in 1 single file.
Time is taken to execute 1.573477 seconds.

• Copy content from all small files to one file named: “copiedfromsmall.txt”
Time taken to execute this program is 7.966173 seconds.


### Programming in C++:

Now we have implemented some of the code in C++ so that we can compare time difference and performance of the code. The output of the code is given below:

• Matrix Multiplication, Addition of the element and addition of diagonal element and addition of two matrices in C++: this was a serial implementation in C++.

  o Total time has been taken to execute the program = 6.979 seconds.
  o Time has been taken to execute code of matrix addition of Matrix A and Matrix B= 0.003 seconds.
  o Time has been taken to execute code of matrix multiplication = 6.936 seconds.
  o Time has been taken to execute code of sum of diagonal element = 0.001 seconds.
  o Time has been taken to execute code of sum of element of Matrix A = 0.003 seconds.

• Copy from big file to big file and copy from small files to big file:
  Time has been taken to execute:
  o Part a: copy from 100 small files to big file = 7.448 seconds
  o Part b: copy the big file into another big file = 7.507 seconds

### Comparison:

In the above two sections, we have implemented some code and have check how much time does it take to execute the program. All those results are collected in the comparison table is shown above;
As per the comparison table, we can see the time difference taken by programming language Julia and C++ to execute the chunks of codes.

We can see that C++ is much more efficient than Julia in every way, except the matrix multiplication and hence it is highlighted in red in the difference between Julia and C++ time execution. Just due to matrix Multiplication code, the aggregate performance of the matrix operation of Julia has increased. This is because we are using the C++ compiler which is too old and hence the matrix multiplication gives different results in the older version of C++ compiler. Also, we can clearly see the huge difference between Julia and C++ for file operations. 

### Conclusion:
We have checked the results and did the comparison, from which we can conclude that C++ is faster than Julia, however, Julia is faster in some cases like Matrix multiplication. Moreover, Julia has high power usage and hence which harm system. As C++ is an orthodox programming language, and hard to code, but Julia is easy to code and available on all platform as the C++ too. Surely, as per the performance, C++ is still faster than Julia and hence Julia developer needs to come with a more optimized version of Julia as this is still a new language.
