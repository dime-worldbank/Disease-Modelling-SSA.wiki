The mobility input files are pre-processed in Stata and drawn in from 'data/preprocessed/mobility/New Files'

There are 3 main mobility files as follows:
1. District movement file prelockdown: daily_region_transition_probability_new-district_pre-lockdown_i5.csv
2. District movement file during lockdown: daily_region_transition_probability_new-district_post-lockdown_i5.csv
3. Intra-district mobility rates reduction file: intra_district_decreased_mobility_rates.csv

Files 1 and 2 follow the same format of a mobility matrix which provides the probability of individuals from each of the districts (d_1 - d_60) staying in their home district or traveling to any other district. This probability is provided for each day of the week (days are numbered 0-6). 

File 1 shows higher rates of movement than File 2 due to the movement reductions during the lockdown period. 