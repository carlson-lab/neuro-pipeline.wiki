# LPNE-Data-Analysis Toolbox

## Relevant Code Files
- data_tools.py

## Outline of available functions, inputs / outputs, and snippets of demo code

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


Outputs:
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
- labels: labels variable from preprocessed data
- condition: boolean list/vector of length W
- args: optional arguments which may be numpy arrays with first dimension equal to W, or may be labels variable from preprocessed data

feats = data_subset(x, labels, condition, args)

Outputs:
- feats: subset of features

### combine_data

Combines multiple data subsets together, passed in as tuples. Assumes subsets are compatible (i.e. contain same feature space)

Inputs:
- *args: TBD

Outputs:
- features:

X, labels = combine_data((X1,X2,X3), (labels1,labels2,labels3))

### get_X

Inputs:
- weights:
- feature_list:
- return_weights: boolean

Outputs:
- X

X = get_X(weights, feature_list, return_weights=False)

### concat_features

Concatenates features.

Inputs:
- feature_list:
- balanced: boolean
- return_weights: boolean

Outputs:
- X

X = concat_features(feature_list, balanced=True, return_weights=False)

### scale_by_freq

Scale features by frequency.

Inputs:
- x:
- f:

Outputs:
- x

x = scale_by_freq(x, f)

### feature_mat

Inputs:
- labels:
- power:
- caus:
- f_scale: boolean

Outputs:
- X:
- feat_weights:

### get_weights

For balancing sample weights. group_list should be a list of group labels. The first grouping listed will be balanced across the whole dataset. The next grouping will be relatively balanced within each individual group given by the first grouping. That pattern continues iteratively so that each grouping listed is relatively balanced within individual groups from the grouping that comes before it in the list.

Inputs:
- group_list:
- subset_idx:

Outputs:
- weights

weights = get_weights(group_list=[], subset_idx=None)