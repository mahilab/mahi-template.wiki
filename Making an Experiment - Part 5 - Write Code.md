### Previous: [[Making an Experiment - Part 4 - Configure the Environment | Making an Experiment - Part 4 - Configure the Environment]]

Now that we have the setup ready to go, I would start by testing individual chunks of code that I need to perform specific functions for my main experiment code. Doing this in a clean environment makes sure that I don't have other logic that is preventing my code from working. If you write your entire experiment from start to finish and it doesn't work as expected, it is hard to tell what went wrong. The separate chunks are explained in detail in the following pages.

5.1 [[Command Line Arguments|Making an Experiment - Part 5_1 - Command Line Arguments]]  
5.2 [[Loading Data|Making an Experiment - Part 5_2 - Loading Data]]  
5.3 [[Console input|Making an Experiment - Part 5_3 - Console input]]  
5.4 [[Randomization|Making an Experiment - Part 5_4 - Randomization]]  
5.5 [[Timing Elements|Making an Experiment - Part 5_5 - Timing Elements]]  
5.6 [[Collecting Data|Making an Experiment - Part 5_6 - Collecting Data]]  
5.7 [[Saving Data|Making an Experiment - Part 5_7 - Saving Data]]  
5.8 [[Put it together|Making an Experiment - Part 5_8 - Put it together]]  

> Note: When you run CMAKE with your main CMakeLists.txt file, it will output all of your files from the test directory into build/test/Release, and it will output your experiment code into build/Release
