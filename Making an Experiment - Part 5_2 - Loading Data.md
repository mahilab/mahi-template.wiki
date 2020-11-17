### Previous: [[Command Line Arguments|Making an Experiment - Part 5_1 - Command Line Arguments]]

# Loading Data

---

In the previous example, I showed how you could use get subject data from the command line. In this example, I am going to assume you have the subject data, and want to use that to load the response cue that you will be using. This isn't strictly necessary, and I showed a way you could do this without needing to load data from a separate csv in the previous example, but often times you may need to load some large amount of (possibly subject-specific) data for you to run an experiment.

The functions you would need come out of the **mahi-util** library, and like many components that you may need, I would recommend starting in the [examples](https://github.com/mahilab/mahi-util/tree/master/examples) of the mahi-util library. You will find that `ex_csv.cpp` has everything you will need. See the section labeled *Example 2* for reading from csvs. 

The [example](https://github.com/mahilab/mahi-template/blob/main/test/test_loading_data.cpp) I have to read from a csv file is in the test directory and also shown below. 

> **Note**: You may not be familiar with `std::array` which is used here. `std::array` is basically a fixed-size `std::vector`. This is helpful here, because the functions `csv_read_row()` and `csv_read_rows()` will read as much as the size of the container you put in. If you use `std::vector`, you have to fill it with dummy values because it is by default size 0. See [this page](https://www.learncpp.com/cpp-tutorial/6-15-an-introduction-to-stdarray/) for more information on arrays.

```cpp
/*
We will use test data in test_data.csv located in the util folder in the main
directory. The file has the data as follows
| Presented | Response |
|     1     |    2     |
|     2     |    4     |
|     3     |    5     |
|     4     |    1     |
|     5     |    3     |
*/

#include<Mahi/Util.hpp>

using namespace mahi::util;

int main(int argc, char* argv[]) {
    // sometimes you may want this to be an absolute filepath just to make sure.
    std::string filepath = "C:/Git/mahi-template/data/load_data/test_data.csv";
    
    // read back subset of header without offset
    // notice that this is an array here (not vector). It needs a size to read properly, and this is 
    // the easiest way. We could also add dummy values to a vector, but that is unnecessary
    std::array<std::string,2> headers_read;

    csv_read_row(filepath, headers_read, 0, 0);
    for (auto& header : headers_read){
        std::cout << header << ", ";
    }    
    std::cout << std::endl;

    // read back subset of data with one row offset (header) as ints
    std::array<std::array<int,2>,5> data;
    csv_read_rows(filepath, data, 1, 0);
    for (auto& data_row : data){
        for (auto& data_val : data_row){
            std::cout << data_val << ", ";
        }
        std::cout << std::endl;
    }
}
```

### Next: [[Console input|Making an Experiment - Part 5_3 - Console input]]