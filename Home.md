**Welcome to the 2P_experimental_code wiki!**

The code lives in the 2P behavior computer (Dana), in the path (C:\src\2P_experimental_code).

This pipeline has two main components:
1. matlab code that controls the panels, determines the trial structure, triggers imaging acquisition and plots and saves the data
2. python code that reads the fictrac data and outputs a voltage signal with it

**To run an experiment:**
1. Type ‘experiment_gui’ in the matlab command window. This will open the gui to select the experiment characteristics. The gui can be edited running appdesigner.
2. Use the … button to select the directory where your data will be saved. It will then prompt you to input the genotype for your fly. The code will then generate a folder in the path you selected with the format ‘currentdate_flygenotype’. Inside that folder, two folders are generated: one called ‘ball’, where all the NiDaq data will be saved, and one called ‘2p’, where you can move your imaging data once the imaging sessions are complete.
3. The code will next prompt you to input the fly’s metadata, and that data will be saved inside the new directory as a ‘fly_metadata.mat’ file.
4. The next thing to do is to use the gui to select the experiments characteristics: how many trials you’re running, how long each trial is, how long do you want the intertrial period to be, whether you’re using visual panels, wind or both, and what is the mode of those stimuli. All these options will be saved into a matlab object called run_obj. The specifications for each session will get saved inside a run_obj subfolder inside the ball folder.
5. When you click on ‘run’, the ‘begin_trials’ will be triggered, using the session’s run_obj as an argument. This code does a few things:
* it connects to scanimage.
* it pre-allocates figures for session plots (which will show the fly’s overall forward and angular velocity distributions, as well as the heading distribution).
* for each of the trials to be run, it will call the appropriate function to run it depending on which stimuli, if any, are being used. It also calls the function that will plot the trial data, and populate the session figure.
* it saves the Nidaq data.
6. The different functions to run trials (for example ‘run_panels_trial’) trigger the imaging acquisition, start the panels in the appropriate mode if using visual stimuli, and call a command window that runs the python code.
7. The python function called is of the type ‘run_…’. These take in arguments fed by the matlab code and call another python code to actually run the experiment (for example ‘socket_client’. These functions read fictrac’s data from the socket port, convert it to voltage and send it to the appropriate Phidget channels. They also write the fictrac data to an hdf5 file that gets saved in the ‘ball’ subfolder.



## How to run vision & wind trials

### Closed-loop wind only
- If you turn the wind On and choose mode: Closed_Loop, it'll run `run_wind_trial.m` in MATLAB and `socket_client_wind_2p.py` in Python. Note that `socket_client_wind_2p.py` has code for writing FicTrac yaw information to Phidget that feeds into panels controller. However `run_wind_trial.m` does not have any panels code, so nothing will be displayed.

### Closed-loop visual panels  + closed-loop wind
- Type a "Pattern number" (e.g. 57 for 2px-wide vertical bar) for the visual stimulus.
- Type an "Airflow (L/min)" for the wind stimulus.
- If you want to change the offset between these two stimuli, you can specify it in the "Initial pos x (deg)".
  - Default is 0 deg (vision & wind are aligned).
  - The wind tube is always at 0 deg. If you specify +90 deg, the bar will initially appear at the right of the fly (viewed from the top) and as the fly moves, this +90 deg offset will be maintained throughout the trial.

### Static visual bar + wind
- **Choose "Closed_Loop" for the panels**, even though the panels will not react to fly's movement. This is due to easy of plotting. 
- Type 63 for the "Pattern number." This pattern has a 2-px wide static bar but with different locations specified as y pos.
- To specify the location of the static bar, type in a 0-360 deg number in the "Initial pos y (deg)".
- You can choose either closed-bar or open-loop for the wind.
- Note that the bar location will be plotted as panel_y (green) and not panel_x (cyan).