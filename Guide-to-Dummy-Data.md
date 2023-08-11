Below is a guide to each of the files in the folder Protecs/src/main/resources

(to be completed by Sophie)

1. census_dummy.csv
This file is a synthetic version that replicates the variables used in the model from the 2012 Zimbabwe National Census. It contains individual level sythetic data, so for each person (agent) we have their age, sex, a household identifier (to give household size at the population level), their district of residence and economic status or occupation. It also has a dummy identifier for whether the individual is a school goer or not. 
(NB. The fields economic_activity_location_id and manufacturing_workers are not used and can be removed.) 

2. covasim_infect_transitions.txt
This text file represents the relative infection probability of different age groups. The variables are as follows
r_sus = rate of suspected cases
p_symp = probability of symptomatic cases
p_sev = probability of severe cases 
p_cri = probability of critical cases 
p_dea = probability of death 

... for each respective age group. The data was taken from the model built by Kerr et al. and explained in the paper "Covasim: an agent-based model of COVID-19 dynamics and interventions" http://medrxiv.org/lookup/doi/10.1101/2020.05.10.20097469 

3. dailyDistrictTransitionProb_preLockdown.csv


4. econStatusMovementProb_otherday.txt

5. econStatusMovementProb_weekday.txt

6. interactionMatrixByStatus.txt

7. intra_district_decreased_mobility_rates.csv

8. line_list_dummy.txt

9. lockdownChangelist.txt

10. most_travelled_from_testing.txt

11. numWeeklyInteractionsByStatus.txt

12. num_tests_by_date.txt

13. params.txt

14. test_birth_rates.txt

15. test_mortality_rates.txt
