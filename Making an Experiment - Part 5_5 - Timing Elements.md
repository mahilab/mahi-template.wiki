### Previous: [[Randomization|Making an Experiment - Part 5_4 - Randomization]]

# Timing Elements

---

Timing elements will be crucial in almost all programs. There are some very useful timing functions in mahi-util to do whatever type of timing you want. The classes we are using here are [`Clock`](https://github.com/mahilab/mahi-util/blob/master/include/Mahi/Util/Timing/Clock.hpp), which allows you to get the time since starting (like a stopwatch), and [`Time`](https://github.com/mahilab/mahi-util/blob/master/include/Mahi/Util/Timing/Time.hpp), which allows you to store data, and convert/use it in many different forms, i.e. seconds, milliseconds, microseconds, hertz (and allows you to do math between them). This experiment needs two different types of timing. The first is keeping track of how much time has passed in the session, i.e. training and testing. The second is how much time it takes for the user to respond during each trial. We will be using a clock to keep track of both of these, `session_clock` and `trial_clock`.

To test the functionality without other important aspects, I made a scenario with a training and testing session. Each 'trial' ending is signified by the person pressing the `c` key. When the user presses that key, the program prints to console the current session, how much time the trial took, and the remaining time in the session. The program also switches from the training to testing session when the user clicks `c` after the training session time has ended and also clears the console. The [example](https://github.com/mahilab/mahi-template/blob/main/test/test_timing_elements.cpp) is shown below.

```cpp
#include<Mahi/Util.hpp>

using namespace mahi::util;

// enum so that I can use training/testing instead of ambiguous 0 and 1
enum Session{
    training, // 0
    testing   // 1
};

int main(int argc, char* argv[]) {
    std::vector<std::string> session_strings = {"Training", "Testing"};
    
    // times that we will use for the two session times
    Time train_time = seconds(10);
    Time  test_time = seconds(15);

    // make a vector so that I can access the times using session_times[current_session]
    std::vector<Time> session_times = { train_time , test_time };

    Session current_session = training;

    Clock session_clock;
    Clock trial_clock;

    print("Starting Training session. You have {} seconds.\n", train_time.as_seconds());

    // if the session clock expires, exit the loop and end the section. Note that if the session clock expires in training,
    // it will just restart given if statement at the end of the while loop, so it must be the testing section for this to exit
    while ( session_clock.get_elapsed_time() < session_times[current_session]){
        print("Press \"C\" to print the current time.\nIf it is after the alotted session time, the session will end.");
        
        // restart the trial clock so that we can get the time when someone hits "C"
        trial_clock.restart();
        
        // wait until the 'C' key is pressed
        while(get_key() != 'c'){};
        
        print("Session: {}", session_strings[current_session]);
        print("Trial time: {} seconds. Session time remaining: {} seconds.\n", trial_clock.get_elapsed_time().as_seconds(), (session_times[current_session]-session_clock.get_elapsed_time()).as_seconds());

        // if the session timing is up and the current session is trianing, reset session clock and change the session to "testing"
        if (session_clock.get_elapsed_time() > session_times[current_session] && current_session == training){
            cls();
            print("Starting Testing session. You have {} seconds.\n", test_time.as_seconds());
            current_session = testing;
            session_clock.restart();
        }
    }
}
```

### Next: [[Collecting Data|Making an Experiment - Part 5_6 - Collecting Data]]