# Making an Experiment - Part 4 - Configure the Environment

### Previous: [[Making an Experiment - Part 3 - Identify Required Code Sources | Making an Experiment - Part 3 - Identify Required Code Sources]]
---
Now that we know what code bases we will need for this project (just mahi-util), we can set up the environment so that we can easily generate executables and test our work. The general file structure we will use for a project is the following.

```
Experiment/
    src/
        ExperimentHelper1.cpp
        ExperimentHelper2.cpp
        ...
        experiment.cpp // could be a more descriptive name
    include/
        ExperimentHelper1.hpp
        ExperimentHelper2.hpp
        ...
    test/
        test1.cpp
        test2.cpp
        CMakeLists.txt
    CMakeLists.txt
```

Notice that in general (although there could be exceptions) there is a corresponding `*.cpp` file for every `*.hpp` file betweem the `include` and `src` directories. In this case, helper files could be abstracting something that you use multiple times, or are so large that you don't want it to clutter up your experiment code. For this experiment, I will have add a couple of helper functions to save and load data to/from files as well as a custom `struct` to store a custom set of data types that are relevant to the experiment. To do this, I will have only one set of files, `ExperimentHelper.cpp` and `ExperimentHelper.hpp`.

Also notice that the file in the `src` directory that does not have an accompanying file in the `include` directory is `experiment.cpp`. This will be the code you will run to actually perform the experiment. This code should be clean and readable, especially because anyone who might read or run your experiment may need to read through it to understand what is happening. 

When I am writing experiments, I generally have a `test.cpp` file in the `src` directory (which doesn't have to have that name) which I basically use to write little snippets of code and test them in a clean environment before I try to implement them with all of the other complexities of the experminet which may impact them. In this case, I made a new directory, `test/` with many different little snippets to make sure everything is working separately. I will use the concept of these code snippets (`test_{concept}.cpp` files) tp explain how I would write my experiment.

One common way to implement CMake is to have subdirectories with `CMakeLists.txt` files. This lets us iterate easily on specific parts of our code. I am using this concept here, but you could also just include everything from the `test/CMakeLists.txt` in the top level `CMakeLists.txt`.

To make sure we can iterate on these ideas quickly, we need to set up our `CMake` environment. A typical `CMakeLists.txt` for an experiment will look like this.

```cmake
# initialize required cmake options
cmake_minimum_required(VERSION 3.13)
project(experiment_project)

# get the relevant libraries to use from github. FetchContent is great because it pulls the most recent version of a library and will add it to your project.
include(FetchContent)
FetchContent_Declare(mahi-util GIT_REPOSITORY https://github.com/mahilab/mahi-util.git)
FetchContent_MakeAvailable(mahi-util)

# add the include directory for compiler and to add intellisense capabilities
include_directories(include)

# create your executable and link it to the libraries you want to use
add_executable(experiment src/experiment.cpp src/ExperimentHelper.cpp)
target_link_libraries(experiment mahi::util)

# Also makes sure to read from test/CMakeLists.txt
add_subdirectory(test)
```

The `test\CMakeLists.txt` will produce executables for each of the test scripts as shown below. If you wanted to disable the building of all of these executables in the future, you could just remove the `add_subdirectory(test)` from the main `CMakeLists.txt` which is much easier (and cleaner) than commenting/uncommenting all of the code below.

```cmake
# create test executable and link it to mahi-util
add_executable(test_command_line_args test_command_line_args.cpp)
target_link_libraries(test_command_line_args mahi::util)

# create test executable and link it to mahi-util
add_executable(test_loading_data test_loading_data.cpp)
target_link_libraries(test_loading_data mahi::util)

# create test executable and link it to mahi-util
add_executable(test_console_input test_console_input.cpp)
target_link_libraries(test_console_input mahi::util)

# create test executable and link it to mahi-util
add_executable(test_randomization test_randomization.cpp)
target_link_libraries(test_randomization mahi::util)

# create test executable and link it to mahi-util
add_executable(test_collecting_data test_collecting_data.cpp)
target_link_libraries(test_collecting_data mahi::util)

# create test executable and link it to mahi-util
add_executable(test_timing_elements test_timing_elements.cpp)
target_link_libraries(test_timing_elements mahi::util)

# create test executable and link it to mahi-util
add_executable(test_saving_data test_saving_data.cpp)
target_link_libraries(test_saving_data mahi::util)
```


### Next: [[Making an Experiment - Part 5 - Write Code | Making an Experiment - Part 5 - Write Code]]


