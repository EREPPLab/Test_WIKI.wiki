### Step 1 - Prerequisites
- Download Python<br>
https://realpython.com/installing-python/

- Download and install pip <br>
[https://www.w3schools.com/python/python_pip.asp](https://www.w3schools.com/python/python_pip.asp)


### Step 2 - Install requires Libraries
- Matplotlib is used to plot GA training data
<br>`python -m pip install -U matplotlib`

### Step 3 - Download GA software 
- [https://github.com/EREPPLab/Test_WIKI](https://github.com/EREPPLab/Test_WIKI)

### Step 4 - Run a Simulation

- Open MainTest.py and hit run. Preset settings have already been entered but can always be changed.

- This will output the chromosome data as it runs.<br>
<a href="https://raw.githubusercontent.com/EREPPLab/Test_WIKI/media/Images/Output_chromosome.png">
<img src="https://github.com/EREPPLab/Test_WIKI/blob/media/Images/Output_chromosome.png" height="500"></a>
<br>
<br>
- It will also plot the overall sum of fitness of each generations run data.<br>
<a href="https://raw.githubusercontent.com/EREPPLab/Test_WIKI/media/Images/Output_graph.png">
<img src="https://github.com/EREPPLab/Test_WIKI/blob/media/Images/Output_graph.png" height="500"></a>


### These are simple settings to change to adjust basic GA features.

A TRIAL is one full iteration of the GA algorithm. <br>
`Number_of_trials = 1`

Population Size / Chromosome Length. <br>
`Population_size = 10`

Change how long you want the chromosome to be. <br>
`Chromosome_length = 10`

Total number of Generations. <br>
`Total_generations = 100`

Mutation rate (Small numbers). <br>
`Mutation_rate = 0.03`

