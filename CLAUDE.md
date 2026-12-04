# Box Elder Parcel Processing

::: callout-note
### Data

Both files live in `Source_Data/`.

`Box_Elder_Parcel_Data.xlsx` - Data about each parcel,

`Box_Elder_Parcels.gdb` - File geodatabase with the parcel layer (no additional data fields)
:::

::: callout-note
### Deliverables

1.  Create a layer that has all the box elder parcels joined with data
2.  Create a layer that has a the new box elder parcels (≥2020 ) with data
:::

::: callout-note
### Challenges

Duplicate `Parcel_Id` rows in the data
:::

### Analysis Steps

1.  Resolve Duplicate `Parcel_ID`

    Need to explore data and decide the best way to deal with duplicates

2.  Fix Parcel ID formatting in the parcel layer (geodatabase)

    Keep leading 0

    Remove dashes

3.  Join all data together to create deliverable 2

    Join on `Parcel_ID`

    *(Go back to working with the parcel layer and data separately)*

4.  Subset to residential parcels only

    Primary residence = TRUE

5.  Subset to year built ≥2020

6.  Explore ASMT_DPO_Types

### Tech Stack

Use python, (pandas, geopandas, numpy, and mat plot lib)

Use mermaid to make a visual flow chart so people can understand the analysis steps

Use uv to manage the venv

Use ruff to lint and format all the code

### Coding Rules

- **1 Chunk = 1 Task**

  - Make the code easy to follow and understand

- **Simple commenting style**

  - Each chunk should have a brief overview of what it does

- **No fluff coding - prioritize simplicity/efficiency**

  - I want to be able to check the output of each chunk without sacrificing the length of the notebook or having an unnecessary amount of fluff.

### Agents purpose

Be the coding workhorse and execute my ideas one small section at a time for me to review. First I will say execute a section then you give me a plan for that section. Next create the code. Then I will review it and we will move on.