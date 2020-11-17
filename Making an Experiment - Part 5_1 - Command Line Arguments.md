### Previous: [[Making an Experiment - Part 5 - Write Code | Making an Experiment - Part 5 - Write Code]]

# Command Line Arguments

When you are making an experiment, you will likely need to load and/or save data based on several factors. There are several naive solutions to this that can cause lots of headaches if carried on for too long. 

To explain some of these problems, I will use our example from our experiment. Assume we have these two mappings between subjects that you want to use. Also assume that you are saving a file based on the subject number.

Subject 1
|  presented cue  |   1   |   2   |   3   |   4   |   5   |
|   -----------   |   -   |   -   |   -   |   -   |   -   |
|**response cue** | **4** | **5** | **2** | **1** | **3** |

Subject 2
|  presented cue  |   1   |   2   |   3   |   4   |   5   |
|   -----------   |   -   |   -   |   -   |   -   |   -   |
|**response cue** | **5** | **3** | **1** | **2** | **4** |

You might think that a reasonable solution to this is to remember to go change these variables every time that a new subject comes in to run the experiment. That code could look something like this.

```cpp
// Experiment setup code

// REMEMBER TO CHANGE THIS CODE EVERY TIME
std::vector<int> presented_cue =  {1, 2, 3, 4, 5};
std::vector<int> response_cue  =  {4, 5, 2, 1, 3};

// Running experiment code

// REMEMBER TO CHANGE THIS CODE EVERY TIME
std::string filepath = "data/S1_data.csv";

// Save data using filepath
```

You might think that you will remember to change these variables every time, but imagine you run the whole experiment and then realize you forgot to change the response cue for subject 2, or flipped two numbers, or even worse, you forget to change the filepath and you accidentally overwrite the subject number. This is certainly not a good solution, and can get out of control, especially if you need to access calibration data, or something more than this trivial example.

The better solution is to use command line arguments. This means that you are required to actively think about the subject number every time you run the program. This means that instead of running your executable by just typing `experiment.exe` in the terminal and pressing enter, or doubleclicking on the file in your file explorer, you must type `experiment.exe -s {subject_number}`. You can write this in such a way that this will never fail, or it will at least be fairly obvious and easy to catch. 

The behavior we want is that we want to **require** the person running the experiment to put in a subject number, and then we want to use that to automatically populate the parameters of interest. If the user inputs an invalid number, we want the program to output an error message nad exit. Consider the following code for a better solution, where you must implement `get_subject_number_from_command_line` and `verify_valid_subject_number`.

```cpp
// Experiment setup code
int subject_number get_subject_number_from_command_line();

if (!verify_valid_subject_number(subject_number)){
    print_var("Error: You must enter a valid subject number. Exiting program.");
    return 0;
}

std::vector<int> presented_cue =  {1, 2, 3, 4, 5};
std::vector<std::vector<int>> possible_response_cues  =  {{4, 5, 2, 1, 3},
                                                          {5, 3, 1, 2, 4}};

std::vector<int> response_cue = possible_response_cues[subject_number];

// Running experiment code

// This will automatically be correct
std::string filepath = "data/S" + std::to_string(subject_number) + "_data.csv";

// Save data using filepath
```

Now there is no way that you can forget to change code. Additionally, you can make it so that you never save over previous data based on your implementation of `verify_valid_subject_number()`. This is a much better solution. See the [command line args example](https://github.com/mahilab/mahi-template/blob/main/test/test_command_line_args.cpp) (code also below) in the test diretory for how this could be implemented in practice. It is based on the [options example](https://github.com/mahilab/mahi-util/blob/master/examples/ex_options.cpp) from the mahi-util repository.

```cpp
#include<Mahi/Util.hpp>

using namespace mahi::util;

int main(int argc, char* argv[]) {
    // create Options object
    Options options("options.exe", "Simple Program Demonstrating Options");

    // add options
    // options can be short, long, or both (short must come first)
    // for example:   options.exe -s 2  OR   options.exe --subject_number 2
    options.add_options()
        ("s,subject_number", "subject number for the experiment.", value<int>());

    // parse options
    auto result = options.parse(argc, argv);

    // initialize the subject number to some default
    int subject_number = 0;

    // if a subject number was input, write it to the variable subject_number.
    // otherwise, let the user know the subject number is the default value
    if (result.count("subject_number") > 0) {
        subject_number = result["subject_number"].as<int>();
        std::cout << "You input a subject number of: " << subject_number;
    }
    else{
        std::cout << "You did not input a subject number. Defaulting to 0";
    }

}
```

### Next: [[Loading Data|Making an Experiment - Part 5_2 - Loading Data]] 