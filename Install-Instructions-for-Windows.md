# Preparatory

You need Anaconda prompt access and `git` commands available to install CsoDIAq. If you already have these installed, skip down to the "Download Repository (with Git)" section.

## Anaconda

Anaconda is a useful tool for simplifying package download. It has other uses, but can be used to download pip properly. Go to [the following website](https://www.anaconda.com/products/individual#windows) and download Anaconda for Windows.

## Setup Conda environment

Now that you have Anaconda installed, open the Anaconda Prompt application. Make a new environment by entering the following:

'conda create --name csod git'

Next activate your new environment:
'conda activate csod'

# Download Repository (with Git)
Navigate to the folder where you want to store the csodiaq package. I like to use:

'cd C:\users\jesse\documents\github'

enter the following code to download the latest CsoDIAq:

`git clone https://github.com/CCranney/CsoDIAq.git`

# Install (with Pip)

enter the csodiaq folder:

`cd CsoDIAq`

then install using pip:

`pip install -e .`

Now it has been downloaded and installed!

# Begin using CsoDIAq

To access the CsoDIAq gui, make sure the environment you built is active in the anaconda prompt, enter 

`csodiaq gui` 
