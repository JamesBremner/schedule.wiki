The specifications for a scheduling problem are read from a space delimited text file.  The file contains lines specifying:
*  shifts
*  jobs to which resources can be assigned
*  resources which can be assigned to jobs

# Shift lines

| Field | Description |
|---|---|
1 | "s" | Specifies a shift line
2 | integer | Number of shifts to schedule

# Resource lines

| Field | Description |
|---|---|
1 | "r" | Specifies a resource line
2 | string | Specifies resource name
3 to n+2 | string | Specifies ability

A resource can have any number of abilities, including none

# Job Lines

| Field | Description |
|---|---|
1 | "j" | Specifies a job line
2 | string | specifies job name
3 | integer | Specifies total number of resources required
4 to n+3 | specifies resource ability required

# Example

```
s 1
r Alice canUseDrill
r Bob canUseDigger
r Chad canUseDrill
r Derek canUseDigger
r Eric canUseDrill
r Fiona canUseDigger
r George canUseDrill
r Hal canUseDigger
r Jack canUseDrill canUseDigger
r gw1
r gw2
r gw3
r gw4
r gw5
r gw6
r gw7
r gw8
r gw9
j A 4 canUseDrill canUseDigger
j B 3 canUseDigger
j C 2 canUseDrill
j D 4 canUseDrill canUseDigger
j E 2 canUseDigger
j F 2 canUseDrill
```