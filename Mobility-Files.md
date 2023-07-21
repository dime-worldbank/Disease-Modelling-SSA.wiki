## Source of the data

Mobility is being drawn from [Call Detail Records](https://en.wikipedia.org/wiki/Call_detail_record) (CDRs), which capture when someone has moved between locations based on which cell towers they access. Thus, a data point is only generated when someone makes or receives a call. The data is anonymised, meaning that we do not (and cannot) track an individual moving beyond the individual movements. That is, if someone travels from A to C through B and makes calls in all three, the recorded movements will be A -> B and B -> C, rather than A -> C.

Further, we cannot tell whether the same person has moved between locations multiple times, or whether multiple people have passed through a single time. We want to understand how people move between spaces, so this poses a significant challenge. We adopt a number of preprocessing steps to address this.

The CDR data is preprocessed in Stata; its intermediate form is stored in 'data/preprocessed/mobility/New Files'.

## Preprocessing the CDR data

We need to explain this here. What is i5 versus i3, for example? How are they calculated? Cite the WB paper on this.

## Feeding the data into the simulation

### Choosing destinations

The simulation expects 2 input files which control the destinations of those travelling outside of their home locations:

1. **Prelockdown** District movement file: daily_region_transition_probability_new-district_pre-lockdown_i5.csv
2. **Lockdown** District movement file: daily_region_transition_probability_new-district_post-lockdown_i5.csv

These files follow the same format of a mobility matrix which provides the probability of individuals from each of the districts (d_1 - d_60) staying in their home district or traveling to any other district. This probability is provided for each day of the week (days are numbered 0-6, 0 being Monday). File 1 shows higher rates of movement than File 2 due to the movement reductions among districts during the lockdown period.

These files can be used to impose travel restrictions within the model. For example, if all travel to or from a certain district is banned, the probability of an individual travelling to or from this district would be 0.

### Choosing whether to travel

The simulation also tries to capture the likelihood of travel. To that end, during the lockdown, 

3. Intra-district **mobility rates reduction** file: intra_district_decreased_mobility_rates.csv


To capture not only the destinations but the frequency of travel among districts during the lockdown, 

### Leaving the house in the first place!

We assume that individuals are more or less likely to travel beyond their immediate home based on their daily activities, which we in turn assume are based off of their economic status. Thus, someone who is a student is expected to leave the house every week day for school; someone who has disabilities or is out of work is expected not to leave the home so frequently.

### Putting it all together

Ta dahhh