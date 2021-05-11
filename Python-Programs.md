# Setting up the virtual python environment

The easiest way is to install conda

To set up the environment for the first time:
You can check by trying the command:
`conda info`

To create the environment for the first time
`conda env create --file pca-env.txt`

This will install all of the dependencies you need to run the programs found in the src/python directory.

Before you run any of the programs, start the environment
`conda activate pca`

# Python programs

## pca_reduce_4Dto2D.py

To run the program: `python3 pca_reduce_4Dto2D.py`

This will take the iris_data set that is prepackaged with sklearn, reduce the data set from four dimensions to two dimensions, and then produce a plot to show the different categories of flowers.

## reduceDimensions.py 

This will reduce the number of dimensions of the data set based on the amount of variance you want PCA to be able to 'explain/ or account for'. For this demo it has been set at 90% to be applied to handwritten data, before it is passed onto a logistic regression algorithm to classify the different images.
The PCA algorithm reduces the number of dimensions significantly, with a minimal impact on the accuracy achieved by the logistic regression algorithm.

To run this you have to download the mnist data set, and then convert the binary idx files using the python program mnist2csv.py.

`mkdir data && cd data`
download mnst files (see notes in mnist2csv.py)
`python3 mnist2csv.py`
`cd ..`
`python3 reduceDimensions.py`





