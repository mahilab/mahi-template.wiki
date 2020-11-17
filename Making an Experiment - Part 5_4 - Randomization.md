### Previous: [[Console input|Making an Experiment - Part 5_3 - Console input]]

# Randomization

---

You will often want to put some sort of randomization into your experiments. This can be implemented several different ways, and the way that you do it may impact your results. It is important that you choose the way that you need for your process. Some options with pros/cons (from experience) are listed below. These are not official terms or definitions, but I am kind of making them up.

**pseudorandomization** - randomize everything beforehand and hardcode in those randomized values. This is great for final data-collection results, because you will know that everyone got the exact same data in the exact same order. You can also check and make sure that you don't end up with unfortunate randomization - ie. `{1, 1, 3, 3, 2, 2, 4, 4, 5, 5}` from the first 10 draws from `{1, 2, 3, 4, 5}`. Pseudo code looks something like this.
```cpp
pseudo_randomized_list = {2,4,1,5,3,5,1,2,3,4,2,5,1,2,3,4,5,1,2} // randomized beforehand
count = 0
while (!done)
    draw = list[count]
    count++
```

**pure randomization** - every entry you get is a randomized new value, for example, from `{1, 2, 3, 4, 5}` you could get `{1, 2, 1, 1, 3, 5, 1, 2, 5, 1}` from the first 10 draws.Pseudo code looks something like this.
```cpp
list = {1,2,3,4,5}
while (!done)
    draw = get_any_number_randomly(list)
    count++
```

**pseudo-pure randomization** - run through every potential value (randomized), before running through the full list again. This is great for training trials where you want to make sure that users will see the same number of every 'cue', instead of accidentally leaving one cue out because of an unfortunate randomization. Pseudo code looks something like this.
```cpp
list = {1,2,3,4,5}
shuffle(list)
count = 0
while (!done)
    if (count == list.size - 1)
        shuffle(list)
        count = 0
    draw = list[count]
    count++
```

The [example](https://github.com/mahilab/mahi-template/blob/main/test/test_randomization.cpp) I have to interact with a user is below. I chose the pseudo-pure randomization method for both training and testing in my experiment.

```cpp
// didnt know how to do this, but found the answer here
// https://stackoverflow.com/questions/6926433/how-to-shuffle-a-stdvector

#include <Mahi/Util.hpp>
#include <algorithm>
#include <random>

using namespace mahi::util;

int main(int argc, char* argv[]) {
   std::vector<int> presented {1, 2, 3, 4, 5};

    auto rng = std::default_random_engine {};

    // shuffle and print presented vector 10 times. Wait for a key-press each time
    for (size_t i = 0; i < 10; i++){

        std::shuffle(std::begin(presented), std::end(presented), rng);
        print_var(presented);
        
        get_key();
    }
    
}
```

### Next: [[Timing Elements|Making an Experiment - Part 5_5 - Timing Elements]]  