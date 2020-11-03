# Making an Experiment - Part 3 - Identify Required Code Sources
---
Just about every experiment you will do will use [mahi-util](https://www.github.com/mahilab/mahi-util), and even many of the other mahi-lib libraries build off of mahi-util.

As said in the previous section, the concepts that will be included are command line arguments, loading data, console input, timing elements, and saving data. We can find all of those components in mahi-util, so we can count on just including that library.

To see if the functionality you need it is included, it is generally good to look through the structure of the `include` folder for a library.

From the folder `mahi-util/include/Mahi/Util`, we see folders for `Concurrency`, `Logging`, `Math`, `Templates`, and `Timing`, as well as several other standalone `*.hpp` files, one of which is `Console.hpp`. 

From this information, we can probably assume that there will be some save/load functionality in `Logging`, and going a folder further, there is a `Csv.hpp` file, so we can use that to read and write to `*.csv` files. 

From the folder `Timing`, there are many useful files, including `Clock.hpp`, and `Timer.hpp` which will probably have what we need for keeping track of time.

Then, if look into `Console.hpp`, there are useful functions for interacting with users on the console. From looking through these files, we know we have everything we need in this library.

## Next: [[Making an Experiment - Part 4 - Configure the Environment | Making an Experiment - Part 4 - Configure the Environment]]