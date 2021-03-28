# LPNE-Data-Analysis Toolbox

## Relevant Code Files
- data_tools.py

## Outline of available functions, input / output, maybe snippets of demo code

LIST OF FUNCTIONS
- load_data: Loads and extracts data
- getLabels: extracts labels from dictionary
- data_subset: extracts subset of data
- combine_data: combines datasets
- get_X: generate feature matrix from list of feature arrays

### load_data

Loads and extracts data from a JSON file with preprocessed data. Each field is extracted and only data within the frequency bounds specified by the input f_bounds is taken. The data matrix is then transformed to be a 2-dimensional matrix where axis 0 is the time window and axis 1 iterates first by brain area and then by frequency.

Inputs:
- filename: name of the .mat file containing the data
- feature_list: list of strings indicating which variables to load from the .mat file
- f_bounds: frequency bounds to analyze; default is set to between 1 and 120 Hz, inclusive


Output:
- power: Transformed matrix of power values within the frequency range given by f_bounds in the form MxN, where M is time windows and N is a combination of brain area and frequency, iterating first frequency then by area.
- coherence: Transformed matrix of coherency values within the frequency range given by f_bounds; same dimensions as power. In this case, brain area refers to the pair of brain areas being compared.
- granger: Transformed matrix of exponentiated Granger causality values within the frequency range given by f_bounds; same dimensions as power. In this case, brain area refers to the pair of brain areas being compared.
- instant: Transformed matrix of exponentiated instantaneous causality values within the frequency range given by f_bounds; same dimensions as power. In this case, brain area refers to the pair of brain areas being compared.
- labels: Structure containing labeling information for the data. 
            FIELDS:
            'windows': Structure containing information on windows.
                FIELDS:
                'task': Task being done.
                'mouse': Name of mouse.
            'powerFeatures': list of string labels describing the
                    features represented in power.
            'cohFeatures': list of string labels describing the features 
                represented in coherence
            'gcFeatures': list of string labels describing the features
                represented in granger
            'instFeatures': list of string labels describing the features
                represented in instant

power, coherence, granger, instant, labels = load_data(filename, f_bounds=(1,56), feature_list=['power', 'coherence', 'granger'])

### get_labels

Generates multivariate labels.

Inputs:
- labels: labels variable from preprocessed data
- variableName: name of the field you want for y variables

Outputs:
- y: task labels for each window

y = get_labels(labels, variable_name = 'task')

### data_subset

Returns a subset of the given data.

Inputs:
- x: numpy array of data (WxF) where W is number of windows and F is number of features
    labels: labels variable from preprocessed data
    condition: boolean list/vector of length W
    args: optional arguments which may be numpy arrays with first dimension
        equal to W, or may be labels variable from preprocessed data