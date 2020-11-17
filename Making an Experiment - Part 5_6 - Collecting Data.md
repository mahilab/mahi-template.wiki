### Previous: [[Timing Elements|Making an Experiment - Part 5_5 - Timing Elements]]

# Collecting Data

---

For this experiment, we wanted to collected the data for 4 variables of interest: presented cue, response cue, response time, and session. 
There are a few options for collecting data from users. The most naive way would be to create a vector for each of the variables we want to collect. Code would look something like this:
```cpp
std::vector<int>         presented_cue;
std::vector<int>         response_cue;
std::vector<double>      response_time;
str::vector<std::string> session;

for(int i = 0; i < num_trials; i++){
    // interact with user and get their response

    presented_cue.push_back(current_presented_cue);
    response_cue.push_back(current_response_cue);
    response_time.push_back(current_response_time);
    session.push_back(current_session);
}
```

While this isn't unreasonable with a small amount of data to collect, you can imagine this getting unruly with more data. Imagine x,y,z positions, velocities, torques, times, correct values, etc. Likely, you will also have to save all this data. In this case, you will have to again do something rediculous by looping through each of the trials and getting the variable from each of the vectors to save. The better solution here is to use a `struct`. We do this in C++ using this syntax.

```cpp
struct CollectData{
    int presented_cue;
    int response_cue;
    double response_time;
    std::string session;
};
```

We can then just make a single variable of type `std::vector<CollectData>` to store all of our information. See how this is done in the [example](https://github.com/mahilab/mahi-template/blob/main/test/test_collecting_data.cpp) below.

> **Note**: Of course, I still create the inefficient vectors in this example program, but this is just to input to the struct. They would be coming in as the user would be inputting data, so you would only have one at a time in reality.

```cpp
/*
The data we want to collect is 
    presented cue
    response cue
    response time
    session (training or testing)

so make a custom type that will hold that and test out using it
*/

#include<Mahi/Util.hpp>

// custom struct to store our data for a single round
struct CollectData{
    int presented_cue;
    int response_cue;
    double response_time;
    std::string session;
};

using namespace mahi::util;

int main(int argc, char* argv[]) {
    // we will need to store a vector of these data structures, so lets initialize that
    std::vector<CollectData> data;

    // lets make some fake data 
    //                          trial num           1           2          3          4          5
    std::vector<int> presented_cues     = {         1,          2,         3,         4,         5};
    std::vector<int> responded_cues     = {         2,          5,         3,         2,         1};
    std::vector<double> responded_times = {      1.50,       2.42,      3.53,      4.21,      1.23};
    std::vector<std::string> sessions   = {"training", "training", "testing", "testing", "testing"};

    // this would go somewhere in the loop that presents data and checks the response
    for (auto i = 0; i < presented_cues.size(); i++){
        // create new CollectData variable with the current values and add it to the data vector
        CollectData data_set{presented_cues[i],responded_cues[i],responded_times[i],sessions[i]};
        data.push_back(data_set);
    }

    // print out the data to make sure we got what we wanted.
    for (size_t i = 0; i < data.size(); i++){
        print("Prented: {}, Response: {}, Time: {}, Session: {}", data[i].presented_cue, data[i].response_cue, data[i].response_time, data[i].session);
    }
}
```

### Next: [[Saving Data|Making an Experiment - Part 5_7 - Saving Data]] 