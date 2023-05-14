There are machines and jobs.

Each job consists of stages.
A stage is specified by a pair of (k, t) numbers,
    -  k is the machine number,
    - t is the duration of the stage.

For each job, the order of stages is strictly specified.

At any given time, any job can only be performed on one machine,
and any machine can only perform one job.

It is necessary to make a schedule so that all work is done in a minimum of time.

# Job
| Field | Description |
|---|---|
1 | "j" | Specifies specifies start of new job specification

# Stage

| Field | Description |
|---|---|
1 | "s" | Specifies a stage line
2 | mid | integer Machine type
3 | duration | integer


# Machine

| Field | Description |
|---|---|
1 | "m" | Specifies a machine line
2 | type | integer Machine type
