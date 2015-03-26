#Basic Usage

###First Use:
- Navigate to http://localhost:3001 or http://remote_hamachi_address:3001
- If you only have one Ardustat Connected only channel 1 will work
- Enter the Ardustat Id (Number written on the Ardustat)
- Each Ardustat needs a resistance table for the potentiometer that. If there is no resistance table for the Ardustat Id please follow the calibration instructions
- Once you have a resistance table proceed to do some testing

###Cyclic Voltammetry:
In Cyclic Voltammetry the user controls the voltage and measures the current. The voltage is scanned at a user-set rate between user-set values.

You need to set:
- Ardustat_Id, Foldername, Filename, 
- Rest Time - number of seconds to let cell sit at OCV (no current flowing)
- Number of Cycles - How many times you want the Ardustat to complete the commands
- Minimum Potential - Lowest voltage you discharge to
- Maximum Potential - Highest voltage you charge to
- Rate - Rate at which you charge. (Typically:the slower you go the more chemistry you will can observe, faster you go - the more current you will get)
- DAC2 Val - Only worry about this if you are planning on pushing things to greater than +- 2V (It sets the voltage of the counter electrode. See [[How It Works|How_It_Works]] for more details.
- Max and Min Potenitals relative to OCV? - Turn this flag on if the Max and Min Potentials that you set are relative to the resting cell potential.
- Start test at OCV? - Set this to true if you want to start the test at the resting potential. (Recommended)
- Read Timing: How often the Ardustat takes data in milli-seconds. If you are running a longer test you will want to use a larger value here (1000ms) as the data files can get very large (100Mb's after a couple days)
- Start Direction: Charge or discharge first. (Usually people discharge first)

Once you have inputted all the data, run the test and view the plotting! You can also pause the test at any time. Be careful doing this though. Pausing the test will put the cell at OCV, and on resuming the test there will likely be a large current spike as Ardustat rapidly changes voltage to the previous level.

###Cell Cycling
The Ardustat is capable of both Galvanostatic (constant current) and Potentiostatic (constant voltage) outputs. On this page you set up the Ardustat to run cycles with different combinations of the two. 

You need to set:
- Ardustat_Id, Foldername, Filename,
- Number of Cycles - How many times you want the Ardustat to complete the commands
- Read Timing: How often the Ardustat takes data in milli-seconds. If you are running a longer test you will want to use a larger value here (1000ms) as the data files can get very large (100Mb's after a couple days)

Now you can set up the actual steps of the cycles:
- You can add and delete steps as you please with the two buttons above the table
- Galvanostatic Step:
    - Value: Value (in mA) to hold the current at 
    - Time Cutoff: Value (in S) that will end the step
    - Voltage Cutoff: If the Voltage reaches this value the step will end
    - Current Cutoff: na (this should be blanked out) 
- Potentiostatic Step:
    - Value: Value (in V) to hold the voltage at
    - Time Cutoff: Value (in S) that will end the step
    - Current Cutoff: If the current drops below this (absolute) value the step will end
    - Voltage Cutoff: na (this should be blanked out)
    - Rest Step:
    - Time Cutoff: Amount of time (in S) to rest for
    - Others - should be blanked out

###Getting The Data
All of the raw data is saved in the Data folder under the filename you specified. To gather useful information from this you need to parse the data with the resistance table for the Ardustat that you used. This is why each file you save also creates a _clean.csv . The _clean.csv saves the data in 4 lists in the following order:
- time
- voltage
- current
- cycle

To access it easily in Python I use the following code:

    import numpy as np
    data = open(file_name).read().split('\n')
    data = np.array(data)
    time_list = data[0][1:-1].split(',')
    voltage_list = data[1][1:-1].split(',')
    current_list = data[2][1:-1].split(',')
    cycle_list = data[3][1:-1].split(',')

The Analysis tab lets you view the data and (will soon) let you download the csv to wherever you want it to.

