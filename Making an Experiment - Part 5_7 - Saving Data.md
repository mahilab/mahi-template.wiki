### Previous: [[Collecting Data|Making an Experiment - Part 5_6 - Collecting Data]]

# Saving Data

---

Saving data seems simple, but can be a tricky part of running an experiment. There are several things to consider that can change the way you want to save data. From my experience, the gold standard is to save data as frequently as possible, preferably after each new data point is collected. This means that if for some reason, your program exits unexpectedly, you have everything saved. However, there are often times where you won't want to (or it might be difficult to) save the data after every trial.

One thing you need to know about reading from or writing to files is that it is in general time consuming compared to anything else you will do in C++. It is still a relatively short amount of time, i.e. < 0.1s, but something to consider for time-critical applications. For that reason, you need to handle it with caution. If you are doing something that is time-sensative (control algorithms or recording response times that are < 1s), you need to build in a buffer if you want to save data immediately, (i.e. have a screen that says start next trial instead of immediately starting next trial), or you can save data in another thread without impacting your data collection (more complex topic). In this example, I just save data at the end, but you should think about these things for your experiments.

You also need to take care with how you save your file. A couple ways that this could be screwed up (in any language, not just C++) include overwriting a previously saved file, and trying to save to a locaiton that doesn't exist, therefore failing the save and losing the data. Fortunately, there are solutions to both of these. The functions used in this example, `csv_write_row()` and `csv_write_rows()`, actually check for a valid filepath and will create it if it doesn't exist. If you need to write your own function to save data, I would recommend you consider this possibility as well. 

You might overwrite a previous data file if you have an automatic save on program exit and you accidentally run the program for your previous subject instead of your current one. You then exit your program which writes a blank data file over your real data. My favorite way to avoid this is to save all data files with a timestamp on it. This means that you will **never** overwrite data files, unless you are trying to write multiple files in the same second. 

Another suggestion would be to save as many variables as possible. You may not know that you want to analyze some aspect of the data collection until you collect the results. For example, you may not think that you want to look at response times, but you then realize later that some types of inputs have different levels of results, so you want to check response times to see if there were reasons why.

See how to implement some of these features in the [example](https://github.com/mahilab/mahi-template/blob/main/test/test_saving_data.cpp) below.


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
    // I am using the same set of fake data that we had in the collecting_data section. 
    //                          trial num           1           2          3          4          5
    std::vector<int> presented_cues     = {         1,          2,         3,         4,         5};
    std::vector<int> responded_cues     = {         2,          5,         3,         2,         1};
    std::vector<double> responded_times = {      1.50,       2.42,      3.53,      4.21,      1.23};
    std::vector<std::string> sessions   = {"training", "training", "testing", "testing", "testing"};

    std::vector<CollectData> data;
    // this would go somewhere in the loop that presents data and checks the response
    for (auto i = 0; i < presented_cues.size(); i++){
        CollectData data_set{presented_cues[i],responded_cues[i],responded_times[i],sessions[i]};
        data.push_back(data_set);
    }

    // container for header strings (could also be array<string> )
    std::vector<std::string> header = {"presented cue", "response cue", "response time", "session"};
    // this data to save must all be the same type. I could either make everything into a double and make
    // session something like 1.0 = train and 2.0 = test, but I will convert it all to string instead
    std::vector<std::vector<std::string>> save_data;

    // a trick I try to use when saving data is to add the time-stamp to the data. That way I never accidentally overwrite
    // data I didn't mean to (like if I input the wrong subject number or something). It is always better to keep extra data
    // than to accidentally delete something you didn't know you wanted. I would normally also add subject number or something
    // or even put it in a folder with the subject number name itself. You also may want to sometimes make this an absolute
    // filepath, i.e. C:/data/experiment/save_data/... just to make sure everything will work no matter where the executable is.
    Timestamp ts;
    std::string filepath = "../../../data/save_data/data_" + ts.yyyy_mm_dd_hh_mm_ss() + ".csv";

    // There are many ways I could have done this. I could have made the data into strings when I collected
    // the data, but the string conversion takes a bit of time (probably not enough to be significant in this)
    // experiment though. Instead, I am converting everything to strings when I am saving the data.
    std::vector<std::vector<std::string>> save_data_string;
    for (size_t i = 0; i < presented_cues.size(); i++){
        // get data for a single row (as a string vector)
        std::vector<std::string> save_data_string_row;
        save_data_string_row.push_back(std::to_string(data[i].presented_cue));
        save_data_string_row.push_back(std::to_string(data[i].response_cue));
        save_data_string_row.push_back(std::to_string(data[i].response_time));
        save_data_string_row.push_back(data[i].session);

        //add the entire new row to our vector of string vector data structure (2d string vector)
        save_data_string.push_back(save_data_string_row);
    }

    // write the header (just a row of strings, after all)
    csv_write_row(filepath, header);    
    // append the data
    csv_append_rows(filepath, save_data_string);

    print("Data saved to {}!",filepath);
}
```

### Next: [[Put it together|Making an Experiment - Part 5_8 - Put it together]]