### Previous: [[Creating mahi-lib based projects|Creating mahi-lib based projects]]

# Making an Experiment - Part 1 - Outline the Experiment
---
We are going to be building a simple experiment using C++ and mahi-libs to show how the whole workflow works and to provide a template for future projects.

The experiment we are building is intended to be simple, but to use many of the concepts that you may use in your experiments. The specific concepts that will be included in this experiment are as follows and will each be investigated independently.

- command line arguments
- loading data
- console input 
- timing elements
- collecting data
- saving data 

> **Note**: It is important to note that all of the experimental design decisions made in this template experiment should not be taken at face value, and should be carefully considered for your own experiment. For example, I will add correct answer feedback during training, but that will not always be something you want to include, depending on your desired results.

The goal of the experiment is to teach participant a mapping between a presented cue, and a responded cue. An example of such a set up could be:


|  presented cue  |   1   |   2   |   3   |   4   |   5   |
|   -----------   |   -   |   -   |   -   |   -   |   -   |
|**response cue** | **2** | **4** | **5** | **1** | **3** |

The presented cue will be printed to the console, and the program will wait for the user to input a response to the cue. Regardless of whether the user was correct or incorrect, the user will be told the correct answer after the user response. For example

```shell
> Presented cue: 1
> Response: 3 # the user types in the response
> That was incorrect! The correct response to 1 is 2
```

There will be a 1 minute training session where the user can do as many trials as they want where they try to learn the mapping. After 1 minute, they will start the testing session, which is 2 minutes.

Some things to consider:
- We want a different mapping for every subject, but no mappings should have a presented cue that matches a response cue (i.e. 1 to 1). Because of this, we are going to pseudo-randomize the mappings ahead of time in a csv file for 5 subjects, and we will pick the mapping based on the subject number.
- The data we want to save is presented cue, response cue, response time, and session (training or testing).

### Next: [[Making an Experiment - Part 2 - Identify Platform and Hardware | Making an Experiment - Part 2 - Identify Platform and Hardware]]