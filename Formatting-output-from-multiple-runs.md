For the ICCS paper I used a few functions to format the data to average out metrics from the runs, scale it up to population sizes etc...
### Averaging the output from all runs in a given folder (non-spatial model)
```python
def average_output_from_runs_v1(filepath, sample_size):
    storage_df = pd.DataFrame()
    for file in os.listdir(filepath):
        data = pd.read_csv(filepath + file, delimiter='\t')
        data = data.drop('Unnamed: 10', axis=1)
        storage_df = storage_df.append(data)

    storage_df = storage_df.groupby('time').mean()
    # Scale the outputs
    storage_df *= 100 / sample_size
    storage_df['new_cases'] = storage_df['metric_new_cases_asympt'] + storage_df['metric_new_cases_sympt']
    return storage_df
```
### Averaging the output from all runs in a given folder (spatial model)
```python
def average_output_from_runs_v3(filepath, sample_size):
    storage_df = pd.DataFrame()

    for file in os.listdir(filepath):
        data = pd.read_csv(filepath + file, delimiter='\t')
        data = data.drop('Unnamed: 10', axis=1)
        data = data.groupby('time').sum()
        data['new_cases'] = data['metric_new_cases_asympt'] + data['metric_new_cases_sympt']
        storage_df = storage_df.append(data)
    storage_df *= 100 / sample_size
    storage_df = storage_df.groupby('time').mean()
    return storage_df
```
### Calculating the standard deviation in the output from all runs in a given folder (spatial model)
```python

def std_output_from_runs_v1(filepath, sample_size):
    storage_df = pd.DataFrame()
    for file in os.listdir(filepath):
        data = pd.read_csv(filepath + file, delimiter='\t')
        data = data.drop('Unnamed: 10', axis=1)
        storage_df = storage_df.append(data)

    storage_df = storage_df.groupby('time').std()
    # Scale the outputs
    storage_df *= 100 / sample_size
    storage_df['new_cases'] = storage_df['metric_new_cases_asympt'] + storage_df['metric_new_cases_sympt']
    return storage_df
```

### Calculating the standard deviation in the output from all runs in a given folder (spatial model)
```python
def std_output_from_runs_v3(filepath, sample_size):
    storage_df = pd.DataFrame()
    for file in os.listdir(filepath):
        data = pd.read_csv(filepath + file, delimiter='\t')
        data = data.drop('Unnamed: 10', axis=1)
        data = data.groupby('time').sum()
        data['new_cases'] = data['metric_new_cases_asympt'] + data['metric_new_cases_sympt']
        storage_df = storage_df.append(data)
    storage_df *= 100 / sample_size
    storage_df = storage_df.groupby('time').std()
    return storage_df
```


### Calculating the mean and standard deviation in the output for n runs in a given folder (Non-spatial model)

```python
def sample_output_from_runs_v1(filepath, sample_size, number_of_samples):
    storage_df = pd.DataFrame()
    for file in random.sample(os.listdir(filepath), number_of_samples):
        data = pd.read_csv(filepath + file, delimiter='\t')
        data = data.drop('Unnamed: 10', axis=1)
        storage_df = storage_df.append(data)

    storage_df['new_cases'] = storage_df['metric_new_cases_asympt'] + storage_df['metric_new_cases_sympt']
    mean_df = storage_df.groupby('time').mean()
    std_df = storage_df.groupby('time').std()
    # Scale the outputs
    mean_df *= 100 / sample_size
    std_df *= 100 / sample_size
    return mean_df, std_df
```
### Calculating the mean and standard deviation in the output for n runs in a given folder (spatial model)

```python
def sample_output_from_runs_v3(filepath, sample_size, number_of_samples):
    storage_df = pd.DataFrame()

    for file in random.sample(os.listdir(filepath), number_of_samples):
        data = pd.read_csv(filepath + file, delimiter='\t')
        data = data.drop('Unnamed: 10', axis=1)
        data = data.groupby('time').sum()
        data['new_cases'] = data['metric_new_cases_asympt'] + data['metric_new_cases_sympt']
        storage_df = storage_df.append(data)
    mean_df = storage_df.groupby('time').mean()
    std_df = storage_df.groupby('time').std()
    # Scale the outputs
    mean_df *= 100 / sample_size
    std_df *= 100 / sample_size
    return mean_df, std_df
```