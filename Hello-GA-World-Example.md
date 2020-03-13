### Step 1 - Prerequisites
- Download Python<br>
https://realpython.com/installing-python/

- Download and install pip <br>
[https://www.w3schools.com/python/python_pip.asp](https://www.w3schools.com/python/python_pip.asp)


- ### Step 2 - Install requires Libraries
- Matplotlib is used to plot GA training data
<br>`python -m pip install -U matplotlib`

### Step 3 - Download GA software 
- [https://github.com/EREPPLab/Test_WIKI](https://github.com/EREPPLab/Test_WIKI)

### Step 4 - Run a Simulation

- Open MainTest.py and hit run. Preset setting have already been entered but can always be changed.



> # A TRIAL is one full iteration of the GA algorithm
> Number_of_trials = 1

# Send the robot name to the database
# Robot_UID = Database.Get_Robot_UID("Simulation")

# Population Size / Chromosome Length
Population_size = 10
Chromosome_length = 10
# Total number of Generations
Total_generations = 100

# Mutation rate (Small numbers)
Mutation_rate = 0.03

