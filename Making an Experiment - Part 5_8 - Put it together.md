### Previous: [[Saving Data|Making an Experiment - Part 5_7 - Saving Data]]

# Putting it together

---

Once we have verified that each separate component works, we just have to put it all together! There are a couple of important steps to take here.

The first step would be to decide what components I might want to put in the experiment file itself, `experiment.cpp`, and what components I might want to put in another file that I can call from. There are likely two reasons why you might want to move code to another file. The first reason would be if you reuse a specific set of code in multiple different files. For example, if I had 2 parts of the experiment, `experiment_part_1.cpp` and `experiment_part_2.cpp`, and they both saved and loaded data in the same way, I would make functions for `save_data()` and `load_data()` available in a main location that can be accessed by both. This has the added benefit that if I change the structure of the way I save data, I only have to change it in one location, and it will automatically be updated everywhere.

The second reason you should consider moving some componets of code to a separate file is because you want to make your main code cleaner. If you wanted to add a function, you could simply put it at the top of your file, and that would also work, but it still might distract the end user (which some day may not be you) from reading and understanding the code. In this experiment, I moved functions for `save_data()`, `load_data()`, as well as the `CollectData` `struct` and `Session` `enum` to separate helper files. This makes my code much easier to read because I know exactly what is happening when I see `save_data()`, instead of seeing multiple lines of conversions and data manipulation.

When you put data like this into a separate file, it is good practice to well comment the header (`*.hpp`) file and to have the implementation in the source (`.cpp`) file. This makes it very easy for the end user to take a look at the header file and understand exactly how they should use the functions available. Looking at the `include/ExperimentHelper.hpp` code below, I know exactly how I should be using the various elements.

> **Note**: The implementation of these functions are in `src/ExperimentHelper.cpp`, so if you need to understand the exact way they work, you can always go check!

```cpp
#include <string>
#include <vector>

// custom struct to store our data for a single round
struct CollectData{
    int presented_cue;
    int response_cue;
    double response_time;
    std::string session;
};

// enum so that I can use training/testing instead of ambiguous 0 and 1
enum Session{
    training, // 0
    testing   // 1
};

// Save data given a vector of the CollectData structure and a filepath.
// Each component of data is converted to a string before it is saved.
void save_data(std::string filepath, std::vector<CollectData> data);

// This loads data given a valid filepath and saves it into a 2d array
// of size 5x2 with the first column corresponding to the presented cue
// and the second column corresponding to the correct response cue.
std::array<std::array<int,2>,5> load_data(std::string filepath);
```

Now, the last thing you need to do is add in the various components of code that we already worked on. I ordered the steps of this tutorial so that it would work well building your experiment in that order. Try adding in the code from the various parts yourself to make sure everything works. So add in the code for command line arguments and adjust things to make sure they will work the experiment. Then add in the loading data code, and make sure everything plays well together, making adjustments as necessary. Do this until all of your code is implemented!

See the [experiment code](https://github.com/mahilab/mahi-template/blob/main/src/experiment.cpp) to see how everything is implemented together.