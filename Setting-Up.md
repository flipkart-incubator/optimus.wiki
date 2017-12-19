## Step 1: Install Theano
Theano is a widely used library for deep learning. 

You can checkout this full guide for installing Theano: http://deeplearning.net/software/theano/install.html, or follow the steps below.

On Ubuntu/Debian the following should work:

`sudo apt-get install unzip curl git gcc g++ python2.7 python-virtualenv build-essential python-dev python-setuptools libatlas-dev libatlas3gf-base gfortran libblas-dev liblapack-dev`

I recommend using virtualenv for below:

`pip install -U numpy scipy scikit-learn`

`pip install theano`

## Step 2: Install additional dependencies

I recommend using virtualenv for below:

`pip install -U nltk;
pip install -U scikit-learn;
pip install flask;
pip install gunicorn;
pip install pandas`

## Step 3: Download word vectors

All our examples use Google [Word2Vec](https://code.google.com/p/word2vec/) trained on Google News Dataset. You can use your custom Word Vectors, but these worked better for us. You can either download them from [here](https://drive.google.com/file/d/0B7XkCwpI5KDYNlNUTTlSS21pQmM/edit?usp=sharing) and copy to the source directory, or run the following script we have provided in the code:

`./downloadWordVecs.sh`

## Step 4: That's it!

If all the above worked perfectly, you should have no trouble in training your first classifier. You can now go to [Quick Start](https://github.com/flipkart-incubator/optimus/wiki/Quick-Start) and run the examples there.

Also, you can run test cases to verify your installation. Tests are in test directory and require py.test to run. Warning: they take a long time to run (Around 20 mins on i5 CPU)

