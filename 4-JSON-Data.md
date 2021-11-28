## Overview

This section will explain how the json file should be structured in order for the library to properly read user-defined data.


## Structure

The data in the json file has to be an array of objects while the attributes of the data are all user-defined and should reflect the user-defined c# class.

``` JSON
[
  {
    "Name": "Sarajevo International Airport",
    "City": "Sarajevo",
    "Country": "Bosnia and Herzegovina"
  },
  {
    "Name": "Nikola Tesla Airport",
    "City": "Belgrade",
    "Country": "Serbia"
  },
  {
    "Name": "International Airport Franjo Tudzman",
    "City": "Zagreb",
    "Country": "Croatia"
  }
]
```
