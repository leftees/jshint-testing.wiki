# Take Home Test

Initially when analyzing the code in these files, Code Climate found 6 different style warnings. Below are the steps to fix the code.

### Step 1

Fork the following repository on Github: https://github.com/jonathancadepowers/JSHint-Testing

### Step 2

Open the file with a text editor.

### Step 3

View the .jshintrc file, as well as the test.js file side by side. These are the two files that you will be working with today to fix the code.



### Step 4

In order to disable the “is not defined warnings”, you’ll need to define globals in the .jshintrc file. This warning is popping up because some options, such as “undef”, need to know whether you’re using global variables defined somewhere outside of the current file. By providing the “globals” option in the configuration file, we’ll be able to list variables we want ignored.

In the .jshintrc file, add the following code at the bottom: 
``` 
	"globals"	:  {
   		"myAwesomeFunction": true,
   		"myReallyAwesomeFunction": true
  	}
```



### Step 5

Next, we’re going to disable the “Don’t make functions within a loop” warning. Defining functions within loops can lead to bugs. To tolerate functions being defined within a loop we’ll want to add the “loopfunc” option to the .jshintrc file, and set the value to true. 

To do this, go back into the .jshintrc file, and add the following code to the file:

```	
	"loopfunc" 	: true,
```



### Step 6

In the last step, we’re going to disable the “defined but never used” warning. This error is coming up to help get rid of potentially useless code. To prevent this warning, we can set the value of the “unused” option to false which will ignore all unused code.

Go into the .jshintrc file and next to “unused” change the value to “false”. It should look like this:

```
	"unused"	:  false,
```


Now that we've made those changes let's run the code in Code Climate to make sure that it's error free!


### Step 7

Push the file up to the repo.

### Step 8

Go to Code Climate and refresh the page. In the upper right hand corner, you should see the SHA. Click the "refresh" button next to the SHA to manually trigger a new analysis.





