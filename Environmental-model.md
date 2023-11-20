The Environmental model described in [Implications of de-carbonization policies using an innovative urban transport simulator](https://www.sciencedirect.com/science/article/pii/S1361920923001517?ref=pdf_download&fr=RR-2&rr=82778d06be93e3d7). The model utilize HBEFA emission factors specifically tailored for Israel and the local vehicle fleet distribution to estimate CO2, NOx, NMVOC, PM2.5, and fuel consumption in each road section. The model is sensitive to road conditions, ensuring a more precise analysis.

<img src="[](https://ibb.co/kKvLmCv"><img src="https://i.ibb.co/sjzTWYz/1-s2-0-S1361920923001517-gr1.jpg)" 
     width="550" 
     height="300" />

The script comprises two calculation files (2,3) along with a script designed to recover results from a CSV file (1) , especially useful in situations such as software closure.

1. **Env_Load_Outputs.py**:

Loads data from an existing CSV file containing results from the environmental model.
This script runs from Aimsun and requires active result republication (blue mark).
The script needs the path to the result folder.

2. **Env_Model_Cars.py**:

Runs a new calculation of the environmental model and saves the results in a CSV file.
This script runs from Aimsun and requires active republication (blue mark) after execution.
The script needs the following:
A. Path to the folder containing the 'function_car_linux.py' file.
B. Folder to save the results.
C. Number of intervals in the republication results
.

3. **Function_car_linux.py**:

Contains a list of all methods measuring emissions for each road section.
This file requires the path to the dataset tables, providing specific information about the required dataset."


on [`Env_Model_Cars.py`](https://github.com/futuremobilitylabTAU/SimMobility_Aimsun/blob/main/Environment%20Model/Env_Model_Cars.py) some configurations need to be adjusted for the folder containing the `Function_car_linux.py` script, and to model output folder.

```ruby
sys.path.append('/home/yedidya/Dropbox/Working_Model_Aimsun_TLV/Paper_env/Script_confing')
result_folder=r'/home/yedidya/Dropbox/Aimsun -Cellular Assigment/Aimsun Model'

import Founction_car_linux
```  
Another crucial aspect to specify in the script is the number of time intervals within the AIMSUN model simulation. For instance, in a simulation that records results every fifteen minutes over the course of an hour, have four intervals.

```ruby
tp=19
```  
Please be aware that the calculation will be applied to the run marked in blue, indicating its Active status.

on [`Function_car_linux.py`](https://github.com/futuremobilitylabTAU/SimMobility_Aimsun/blob/main/Environment%20Model/Founction_car_linux.py) it is necessary to determine the different paths to the database containing the emission factors

```ruby
path_co2=r"/home/yedidya/Dropbox/Working_Model_Aimsun_TLV/Paper_env/Script_confing/DataBase/CO_2_table.csv"


path_nox=r"/home/yedidya/Dropbox/Working_Model_Aimsun_TLV/Paper_env/Script_confing/DataBase/Nox_table.csv"


path_pm=r"/home/yedidya/Dropbox/Working_Model_Aimsun_TLV/Paper_env/Script_confing/DataBase/PM_table.csv"


path_pm_shika=r"/home/yedidya/Dropbox/Working_Model_Aimsun_TLV/Paper_env/Script_confing/DataBase/PM_Shika_table.csv"


path_nmvoc=r"/home/yedidya/Dropbox/Working_Model_Aimsun_TLV/Paper_env/Script_confing/DataBase/NMVOC_table.csv"


path_nmvoc_ev=r"/home/yedidya/Dropbox/Working_Model_Aimsun_TLV/Paper_env/Script_confing/DataBase/NMVOC_Ev_table.csv"


path_fc=r"/home/yedidya/Dropbox/Working_Model_Aimsun_TLV/Paper_env/Script_confing/DataBase/FC_table.csv"
```  
The model operates based on road type, speed limits, and traffic density, with all parameters obtained from the main script. Density plays a crucial role in determining road conditions, encompassing scenarios such as 'free flow,' 'stop and go flow,' and 'heavy flow.' You have the flexibility to modify the car density per kilometer of road, triggering the transition to the next state for the respective road segment.

```ruby
havy=12
stop_and_go=30
```  
Additionally, you need to specify the number of intervals per run, as mentioned previously.

```ruby
tp=19
```  
The emissions model operates through a loop on a specific road segment at a given time. For each iteration, we provide the calculation function with data on the car count and road segment characteristics based on simulation results (e.g., density). The model categorizes the cars according to the national fleet distribution and use Boolean conditions to identify the appropriate column of emission factors. Feel free to customize these conditions within the function so you can also incorporate additional criteria beyond density to assess the traffic conditions on the road.