IMAGEN INICIO

# Welcome to Common problems and errors of MOSQITO

When starting to work on Mosqito, a series of doubts or errors may appear that you won't know how to solve immediately. In this manual we will try to expose some of the most common errors or problems that you can find and how to solve them. 


[1. Problems with python](https://github.com/Igarciac117/MoSQITo/wiki/Common-problems-and-errors#1-problems-with-python)

> [1.1 You have multiple versions of python on your computer](https://github.com/Igarciac117/MoSQITo/wiki/Common-problems-and-errors#11-you-have-multiple-versions-of-python-on-your-computer)

> [1.2 The python version is wrong](https://github.com/Igarciac117/MoSQITo/wiki/Common-problems-and-errors#12-the-python-version-is-wrong)

> [1.3 The system properties path is wrong](https://github.com/Igarciac117/MoSQITo/wiki/Common-problems-and-errors#13-the-system-properties-path-is-wrong)


[2. Problems with the MoSQITo repository](https://github.com/Igarciac117/MoSQITo/wiki/Common-problems-and-errors#2-problems-with-the-mosqito-repository)

> [2.1 The "pull" of the MoSQITo repository does not work](https://github.com/Igarciac117/MoSQITo/wiki/Common-problems-and-errors#21-the-pull-of-the-mosqito-repository-does-not-work)


[3. Problems with the code](https://github.com/Igarciac117/MoSQITo/wiki/Common-problems-and-errors#3-problems-with-the-code)

> [3.1 Problem reading .wav files on Windows](https://github.com/Igarciac117/MoSQITo/wiki/Common-problems-and-errors#31-problem-reading-wav-files-on-windows)


# 1. Problems with python. 

When downloading the Mosquito repository and trying to install or run some features you may get python package errors. This error can be caused by these situations:

Here we leave the command with which it is verified if the equipment detects the version of python correctly.

![Figure_1: Python version command](https://github.com/Igarciac117/MoSQITo/blob/master/wiki/img/problems_python/img_problems_python_1.png)

Figure_1: Python version command

## 1.1 You have multiple versions of python on your computer.

It may happen that there is more than one different version of python on the computer. To fix this situation we recommend following these steps. 

1. LOOK ON THE COMPUTER TO CHECK IF THIS IS THE PROBLEM.

You can use windows magnifying glass to find all the python files on your computer. This way you can easily see if there are multiple versions.

If there are several versions go to step 2, if not look at the other problems that may be.

![Figure 2:  Search for the word Python in the system](https://github.com/Igarciac117/MoSQITo/blob/master/wiki/img/problems_python/img_problems_python_12.png)

Figure 2:  Search for the word Python in the system


2. REMOVE ALL VERSIONS OF PYTHONS FROM THE COMPUTER.

Again, search with the windows magnifying glass for all the python files on the computer and delete them manually to avoid any type of mistake in the future.

Clarification!!! => You need to download Anaconda in order to participate in MoSQITo. Anaconda has a version of python so if you have already downloaded anaconda it would also be a good idea to uninstall it and then reinstall it (step 3).

In this case it is also important to uninstall all of them from the computer. to do that you must go into configuration >>> applications. Then you just need to find and uninstall everything related to python.

![Figure 3:  Search for the word Configuration in the system](https://github.com/Igarciac117/MoSQITo/blob/master/wiki/img/problems_python/img_problems_python_2.png)

Figure 3:  Search for the word Configuration in the system

![Figure 4: Select "Applications"](https://github.com/Igarciac117/MoSQITo/blob/master/wiki/img/problems_python/img_problems_python_3.png)

Figure 4: Select "Applications"

![Figure 5: Screen to uninstall programs](https://github.com/Igarciac117/MoSQITo/blob/master/wiki/img/problems_python/img_problems_python_4.png)

Figure 5: Screen to uninstall programs


3. INSTALL THE PYTHON VERSION YOU WANT.

Now that there is no trace of python on the computer, all you have to do is download the version of python that you want.

Tip!!! => You are going to install Anaconda in order to participate in the MoSQITo project. Anaconda already has a version of python so at this point I advise using that version.

If you already had Anaconda installed it is better to uninstall it as well (step 2) and reinstall it. If you did not have it installed, you would only have to install it and you would have finished. 


## 1.2 The python version is wrong.

Watch out! not all versions of python work with the MoSQITo repository. You may think when starting the project that the highest version of python has to be the best. The problem is that some versions are so high that the repository is not made for such high versions. More is not always better.

Our advice is once again to use the version of python provided by Anaconda.

## 1.3 The system properties path is wrong. 

If you have a version of python on your computer and the .py programs don't run, you may have the wrong system configuration path. 

1. REACH THE SYSTEM PATH 

You must look in the windows magnifying glass for the configuration. Within the configuration you must select system. Then you must go to the "About" section and on the right side of the screen you will find the advanced system configuration option. 

![Figure 6:  Search for the word Configuration in the system](https://github.com/Igarciac117/MoSQITo/blob/master/wiki/img/problems_python/img_problems_python_2.png)

Figure 6:  Search for the word Configuration in the system

![Figure 7: Select "System"](https://github.com/Igarciac117/MoSQITo/blob/master/wiki/img/problems_python/img_problems_python_5.png)

Figure 7: Select "System"

![Figure 8: In the "About" section select "Advanced system configuration"](https://github.com/Igarciac117/MoSQITo/blob/master/wiki/img/problems_python/img_problems_python_6.png)

Figure 8: In the "About" section select "Advanced system configuration"


The system properties window will appear. You must select the option "environment variables..." in the "advanced options" tab. Here we find the system path options.

![Figure 9: In the "Advanced options" section select "environment variables..."](https://github.com/Igarciac117/MoSQITo/blob/master/wiki/img/problems_python/img_problems_python_7.png)

Figure 9: In the "Advanced options" section select "environment variables..."

![Figure 10: System path options](https://github.com/Igarciac117/MoSQITo/blob/master/wiki/img/problems_python/img_problems_python_8.png)

Figure 10: System path options


2. CHECK THAT EVERYTHING IS OK

If you select the path option in the system variables, a new window will open. In this window the path of where the version of python and its scripts should appear.

Clarification!!! => In the example images it will be shown how it should look if we use the python that Anaconda has. You will see the path where Anaconda is and the path where the Anaconda scripts are.

![Figure 11: Path option in "System variables"](https://github.com/Igarciac117/MoSQITo/blob/master/wiki/img/problems_python/img_problems_python_9.png)

Figure 11: Path option in "System variables"


If you are using Anaconda (for the python version of Anaconda or any other function) you should also check if you have all these paths set in your user variables. 

![Figure 12: Path option in "User variables"](https://github.com/Igarciac117/MoSQITo/blob/master/wiki/img/problems_python/img_problems_python_10.png)

Figure 12: Path option in "User variables"



You should check that the two windows have their corresponding paths. If they already have them, this is not your problem. If a path is missing, we explain how to solve it in step 3.

3. PUT THE MISSING PATHS

You need to go to where you have the python version (In this case the Anaconda because in the example we use the Anaconda pythn) and start copying the paths that you need and paste them in their corresponding slot.

![Figure 13: Copy the paths](https://github.com/Igarciac117/MoSQITo/blob/master/wiki/img/problems_python/img_problems_python_11.png)

Figure 13: Copy the paths



# 2. Problems with the MoSQITo repository.

Here are common problems you may have with the repository when working with it locally. 

## 2.1 The "pull" of the MoSQITo repository does not work.

At some point in the project you will make your own programs and these will use other functions implemented in MoSQITo. When the repository changes you must pull it and use the new version.

Suddenly you realize that although the repository has changed, when executing the programs, they continue to give the same result as if nothing had changed. This may be because with so many things on your mind, you forgot to install the new version on your computer.

![Figure 14: Install the new version of MoSQITo](https://github.com/Igarciac117/MoSQITo/blob/master/wiki/img/problems_respository/img_problems_respository_1.png)

Figure 14: Install the new version of MoSQITo


Remember, when you do a "pull" you must also install the new version of MoSQITo on the computer, otherwise you will be using the old version.


# 3. Problems with the code.

These are specific problems that you may have when programming.

## 3.1 Problem reading .wav files on Windows.

When opening .wav files, you will surely put the path of where it is located and it may give you a problem when reading it. The error can occur because some character + backslashes combinations on Windows are sometimes executed as commands, not strings. This may be because you did not put the path in this way => r"/path".

![Figure 15: r"/path"](https://github.com/Igarciac117/MoSQITo/blob/master/wiki/img/problems_code/img_problems_code_1.png)

Figure 15: r"/path"


In Python, strings prefixed with r or R , such as r'...' and r"..." , are called raw strings and treat backslashes \ as literal characters. Raw strings are useful when handling strings that use a lot of backslashes, such as Windows paths and regular expression patterns.


