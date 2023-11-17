
The complete details of the Simulation Execution code can be found in `Prime.txt` as follows:

```ruby
for i in {1..40}; do cd  &&  echo "iteration" $i  &&  cd "/home/yedidya/simmobility/dev/Basic" &&  Release/SimMobility_Medium data/simulation2017_new_lua.xml data/simrun_MidTerm2017_new_lua.xml &&  mkdir -p /home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/"$i"/Demand &&  mkdir -p /home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/"$i"/Supply &&  mkdir -p /home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/temp &&  cp /home/yedidya/simmobility/dev/Basic/activity_schedule /home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/"$i"/Demand/das_"$i" &&  python3 /home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/Scripts/simo_outputs.py $i;  python3 /home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/Scripts/simo_taz_change.py $i &&  cp /home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/model.ang /home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/"$i"/Supply/iteration_"$i".ang &&  cd &&  cd "/home/yedidya/Aimsun_Next_22" &&  ./aconsole -v --log --log_file "/home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/"$i"/Supply/log_iteraration_"$i"" --project "/home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/"$i"/Supply/iteration_"$i".ang" --command execute --target 18393713 &&  cd &&  sudo -i -u postgres psql tel_aviv_1 -c "COPY demand.learned_amcosts TO '/home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/temp/prev_learned_amcosts.csv' CSV HEADER ESCAPE '''';" &&  cp /home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/temp/prev_learned_amcosts.csv /home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/"$i"/Demand/prev_learned_amcosts_"$i".csv &&  python3 /home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/Scripts/aimso-outputs.py $i &&   cp /home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/"$i"/Demand/am_from_sim_"$i".csv /home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/temp/learned_amcosts.csv &&  sudo -i -u postgres psql tel_aviv_1 -c " DELETE FROM demand.learned_amcosts" &&  sudo -i -u postgres psql tel_aviv_1 -c "COPY demand.learned_amcosts FROM '/home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/temp/learned_amcosts.csv' DELIMITER ',' CSV HEADER ;" &&  echo "done iteration -------------------------------------------------------------------------------------------------"; done
```

The execution code functions as a loop of commands, where each command starts once the preceding one concludes. To effectively implement the configuration, it is essential to customize each sub-command by specifying the file locations on your computer, including those associated with various scripts executed in this loop. For your convenience, the commands are categorized as follows:

* simmobility running
* configuration
* aimsun running
* Data Base update

## simmobility running

Initially, the entire loop code exists within the following template:
```ruby
for i in {1..40}; do
"""Some Ubuntu terminal Commands"""
; done
```
This template ensures that all commands inside it will execute for the range from `i=1` to `i=40` or any other specified number of iterations. Commands are predominantly separated by `&&` a syntax in the Ubuntu terminal that indicates 'start the command after the previous one is executed. This establishes an iterative process, executing functions sequentially throughout all iterations.

So, for example, to launch code that prints each iteration number, it appears as follows:

```ruby
for i in {1..40}; do cd  &&  echo "iteration" $i ; done
```

The SimMobility demand simulator is run from the simulator's installation folder, specifically within a subfolder named `Basic`. It functions by invoking two `XML` files responsible for database configuration and simulation settings. For a deeper understanding of how the SimMobility demand simulator activated, please visit:  [Step by step guide to run SimMobilityMT
](https://github.com/smart-fm/simmobility-prod/wiki/Step-by-step-guide-to-run-SimMobilityMT#step-3-running-simulation)

To navigate to the `Basic` sub-folder and read the `XML` file, use the following command:

```ruby
cd "/home/yedidya/simmobility/dev/Basic" &&  Release/SimMobility_Medium data/simulation2017_new_lua.xml data/simrun_MidTerm2017_new_lua.xml
```

__Note that on your computer, you should adjust the folder/files paths/names to match the relevant locations for your system!__

As per the provided instructions, the command to activate SimMobility 40 times will appear as follows:


```ruby
for i in {1..40}; do cd  &&  echo "iteration" $i  &&  cd "/home/yedidya/simmobility/dev/Basic" &&  Release/SimMobility_Medium data/simulation2017_new_lua.xml data/simrun_MidTerm2017_new_lua.xml ; done
```

`echo` Displays text or output to the terminal.
`cd` Changes the current working directory.

## configuration

The subsequent task involves establishing an iteration-specific folder configuration within the simulation. This configuration includes three distinct folders: 'demand,' housing the outcomes of demand simulations; 'supply,' containing the results of road network simulations; and 'temp,' located in the main folder. The 'temp' folder serves as a conduit for forwarding and downloading tables to and from the database of the demand simulator.

In Ubuntu he `mkdir -p` command is used to create a directory (folder) and its parent directories if they do not already exist. The -p option ensures that the entire directory path is created, including any necessary parent directories.

```ruby
 mkdir -p /home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/"$i"/Demand &&  mkdir -p /home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/"$i"/Supply &&  mkdir -p /home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/temp
```

<img src="[https://ik.imagekit.io/ikmedia/women-dress-2.jpg](https://imgbb.com/"><img src="https://i.ibb.co/sttBWz6/3.png)" 
     width="450" 
     height="300" />

We proceed by copying the simulator folder results to the demand folder of the current iteration using the `cp` command. To analyze expenditures, we've developed a [`simo_outputs.py`](https://github.com/futuremobilitylabTAU/SimMobility_Aimsun/blob/main/Scripts/simo_outputs.py) script  that categorizes activities based on the distinct models defining `preday` simulation (refer to the [link](https://github.com/smart-fm/simmobility-prod/wiki/PreDay)). The resulting information is stored as `CSV` files in the demand folder. However, for the script to function correctly, it's essential to adjust the paths for the input and output files within the script.
  
```ruby
cp /home/yedidya/simmobility/dev/Basic/activity_schedule /home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/"$i"/Demand/das_"$i" &&  python3 /home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/Scripts/simo_outputs.py $i;   
```

In `simo_outputs.py`, it's necessary to redirect file paths at multiple locations. Initially, the first path needs to be directed towards the activities file located in the demand folder.

```ruby
result_folder=r'/home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/%s'%i_prime
result_folder_file=result_folder+'/Demand/das_%s'%i_prime
```
Next, reference the population table. This script utilizes the table to assess the percentage of individuals commuting to permanent jobs versus those who do not. The population table corresponds to the one present in the demand simulator database.

Explore a example population table for Tel Aviv's 2040 synthetic population. For more in-depth information, please refer to:
<br>
<br>
<a href="https://doi.org/10.5281/zenodo.10142242"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.10142242.svg" alt="DOI"></a>



```ruby
ind = pd.read_csv(r"/home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/Scripts/table_individual_by_id_for_preday_25.csv",  usecols=fields)
```
At times, users may opt for a partial run, such as on a sample of 1000 randomly selected individuals from the population, and then extrapolate the results to reflect the entire population. This approach is primarily used for calibration and rapid testing of code modifications. Consequently, it is essential to input the total population figure from the database. Conversely, the number of individuals assigned to the simulated sample must also be specified. During a full run, these two figures are equal.
```ruby
pop = 3468004
total_pop = 3468004
popratio = round(total_pop/pop)
```
Naturally, it is imperative to save the results in the demand folder. This practice facilitates a thorough examination of the investigations conducted in each iteration for every model.

```ruby
result_folder=r'/home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/%s/Demand'%i_prime
byMode.to_csv(result_folder+'/byMode.csv')
(imd.size()*popratio).to_frame().to_csv(result_folder+'/imd.csv')
(d * popratio).to_frame().to_csv(result_folder+'/TMx.csv')
(ToursType*popratio).to_csv(result_folder+'/NTx.csv')
(TourTypeProp).to_frame().to_csv(result_folder+'/DPT.csv')
(stopTypeProp).to_frame().to_csv(result_folder+'/DPS.csv')
```

Additionally, we store the iteration number in a table within the supply folder. Subsequently, this table is read by the supply simulator to ascertain the ongoing number of runs.

```ruby
result_folder=r'/home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/%s/Supply'%i_prime
for_aimsun=pd.DataFrame(data={'iteration':[i_prime]})
for_aimsun.to_csv(result_folder+'/for_aimsun')
```
`simo_outputs.py` and all other scripts necessitate the installation of external libraries, such as `pandas`, `numpy`, and `sys`.

In our study, we employed diffrent numbering for regions in the demand simulator and centroids in the supply simulator. These areas share a one-to-one correspondence. Consequently, to align the demand generated in the demand simulator with the traveling demand in the supply simulator, the areas must be converted to those in the supply simulator. If your areas are already same numbered in the two simulator, this script is unnecessary.

```ruby
python3 /home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/Scripts/simo_taz_change.py $i
```

[`simo_taz_change.py`](https://github.com/futuremobilitylabTAU/SimMobility_Aimsun/blob/main/Scripts/simo_taz_change.py) read the activity schedule and the zone [`key`](https://github.com/futuremobilitylabTAU/SimMobility_Aimsun/blob/main/Scripts/key.csv
) table, then proceed to update the zones in the activity schedule. At both the beginning and end of the `simo_taz_change.py` sctipt, it's crucial to update the path to the activities file. This ensures the code can read and subsequently replace the existing file. Additionally, specify the path to the table serving as a one-to-one mapping between regions in the demand simulator and centroids in the supply simulator.
```ruby
key=r'/home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/Scripts/key.csv'
key = pd.read_csv(key)
```
The Aimsun Next road network is represented in `.ang` format files. Before each simulation run, each iteration of this network is duplicated from the simulation folder to the supply folder.

```ruby
cp /home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/model.ang /home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/"$i"/Supply/iteration_"$i".ang
```

It's crucial to emphasize that in this road network, the External ID of the centroids should match those in the updated activity file.

## aimsun running

To initiate a simulation of the road network, one needs to navigate out of the current terminal location and enter the installation folder of the Aimsun simulator on the computer.

```ruby
cd &&  cd "/home/yedidya/Aimsun_Next_22"
```

Subsequently, the activation command for the simulator is composed, encompassing the path to the documentation file, the road network file, and the republication number in the model being activated. For additional details, please refer to:[Command Line Options](https://docs.aimsun.com/next/23.0.0/UsersManual/CommandLine.html#command-line-options)

```ruby
./aconsole -v --log --log_file "/home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/"$i"/Supply/log_iteraration_"$i"" --project "/home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/"$i"/Supply/iteration_"$i".ang" --command execute --target 18393713
```

Before beginning the simulation, it is crucial to address some key points. Firstly, there's a [`Before-Run-Script.py`](https://github.com/futuremobilitylabTAU/SimMobility_Aimsun/blob/main/Aimsun_Script/Before-Run-Script.py) script responsible for extracting demand from the  activities file and translating it into O-D matrices within the road network model. This script is located inside the `.ang` file in the designated section.  please refer to the [Aimsun Next Scripting](https://docs.aimsun.com/next/22.0.1/UsersManual/ScriptIntro.html) ,[Using the Scripting documentation](https://docs.aimsun.com/next/22.0.1/UsersManual/ScriptLibrary.html), [Editing and Running a Script](https://docs.aimsun.com/next/23.0.0/UsersManual/ScriptExecute.html), [Basic Scripting](https://docs.aimsun.com/next/23.0.0/UsersManual/ScriptExample0.html)


The script consists of two parts: the main `Before-Run-Script.py` script and other [`SortyByMode_12_12_22.py`](https://github.com/futuremobilitylabTAU/SimMobility_Aimsun/blob/main/Aimsun_Script/SortyByMode_12_12_22.py) script, which houses a function that takes time and mode of travel as inputs and generates a matrix for the main code.

In the `Before-Run-Script.py` file, it is necessary to modify certain paths to match your specific locations. Initially, the script sets the location for `SortyByMode_12_12_22.py`

```ruby
    sys.path.append('/home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/Aimsun_Script')
    import SortyByMode_12_12_22
```
Following that, the script configures the simulation time. Here, 0 corresponds to the time interval representing 6:00-6:30 in the morning, denoted as "6.25" in the activity file. Similarly, 1 corresponds to the time interval representing 6:30-7:00 in the morning, represented as "6.75". For instance, a simulation spanning from 6 am to 11 am is defined by a start time of 0 and an end time of 10.

```ruby
    start_time=0 ### 0=6.25 1=6.75 , 2=7.25...............
    end_time=10
```
Of course, you need to define the location where the activity file is located, that is, the demand folder of the current iteration
```ruby
    path=r'/home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/%s'%(i_prime)
    path_file=path+'/Demand/das_taz_%s'%(i_prime)
    das=pd.read_csv(path_file,header='infer')
```
the [`centroid id`](https://github.com/futuremobilitylabTAU/SimMobility_Aimsun/blob/main/Scripts/id.csv) table contains another one-to-one key, linking the external ID of centroids to the unique Aimsun ID of the centroids. This is essential for generating the OD matrix. You can create a table with similar information either through scripting or by using the view option in the Aimsun GUI.

```ruby
   centroid_id=pd.read_csv(r"/home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/Aimsun_Script/Id.csv",header='infer')
```
Ultimately, you must specify the types of vehicles for which you intend to generate a matrix. While this list isn't limited to a single transport mode, it is possible to create matrices for multiple transport modes simultaneously. However, it is essential to ensure that all selected transport modes are configured in the Aimsun project settings.

```ruby
    mode_loop=['Car']
```

This script not needed for manual editing of file paths. However, it's important to highlight its specific purpose, which involves filtering non-essential trips from the activities file, followed by additional filtering based on transportation means and time to generate matrices. It's crucial to recognize that the definition of 'non-essential trips' may vary across studies. In this particular investigation, internal regional trips (within the same region) and trips outside the metropolis were excluded, as indicated in the following lines. It's worth noting that this filtering approach may not be suitable for other studies, and users are advised to replace it with a filter tailored to their specific needs.

```ruby
    das=das[das['prev_stop_zone'].isin([41,42,43])==False]
    das=das[das['stop_zone'].isin([41,42,43])==False]

    .
    .
    das_filter=das_filter[das_filter['prev_stop_zone_new']!=das_filter['stop_zone_new']]

```

Ultimately, executing SimMobility 40 times, followed by running Aimsun another 40 times, can be accomplished with the following command. It's important to note that this step comes after aligning the script responsible for matrix creation within the Aimsun model as `pre-run` script of the experiment.


```ruby
for i in {1..40}; do cd  &&  echo "iteration" $i  &&  cd "/home/yedidya/simmobility/dev/Basic" &&  Release/SimMobility_Medium data/simulation2017_new_lua.xml data/simrun_MidTerm2017_new_lua.xml &&  mkdir -p /home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/"$i"/Demand &&  mkdir -p /home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/"$i"/Supply &&  mkdir -p /home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/temp &&  cp /home/yedidya/simmobility/dev/Basic/activity_schedule /home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/"$i"/Demand/das_"$i" &&  python3 /home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/Scripts/simo_outputs.py $i;  python3 /home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/Scripts/simo_taz_change.py $i &&  cp /home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/model.ang /home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/"$i"/Supply/iteration_"$i".ang &&  cd &&  cd "/home/yedidya/Aimsun_Next_22" &&  ./aconsole -v --log --log_file "/home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/"$i"/Supply/log_iteraration_"$i"" --project "/home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/"$i"/Supply/iteration_"$i".ang" --command execute --target 18393713 ; done
```
## data base update

The final step of the loop involves retrieving the existing  cost table from the database, analyzing the outcomes of the road network simulation to determine updated times, and subsequently revising the  cost table accordingly. Finally, the updated timetable is uploaded back to the database in preparation for the next iteration. In the context of this study, the simulation was specifically conducted for morning hours, resulting in updates only to the AM (morning) cost table `demand.learned_amcosts` . To extend the time updates to simulations during other hours, the script [`aimso-outputs.py`](https://github.com/futuremobilitylabTAU/SimMobility_Aimsun/blob/main/Scripts/aimso-outputs.py#L16) needs to be appropriately expanded. 

We employ `PostgreSQL` version 4 for our database named `Tel Aviv 1`. Hence, we initiate the download of the table to the `temp` folder using the `SQL COPY` command.

```ruby
cd &&  sudo -i -u postgres psql tel_aviv_1 -c "COPY demand.learned_amcosts TO '/home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/temp/prev_learned_amcosts.csv' CSV HEADER ESCAPE '''';"
```
Following that, we transfer the table to the demand folder. This indirect download to the demand folder is employed to prevent potential file locking issues arising from access permissions on the computer

```ruby
cp /home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/temp/prev_learned_amcosts.csv /home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/"$i"/Demand/prev_learned_amcosts_"$i".csv
```
Next, we analyze the simulation results, compare them to the preceding iteration recently retrieved from the database, and construct a new table that must be uploaded back into the database. All of these processes are executed within the `aimso-outputs.py` script. 

```ruby
 python3 /home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/Scripts/aimso-outputs.py $i 
```
Every Aimsun run has the ability to generate a file saved with the `.sqlite` extension. For effective information analysis, it is essential to configure the model to produce this file. In the `scenario` settings, specific options must be selected to ensure that this file includes `vehicle trajectory`. The table utilized by this script is named `MEVEHTRAJECTORY`, constructed during the mesoscopic run to capture vehicle routes between each origin-destination pair. This approach facilitates a thorough analysis, enabling updates to the cost table. For further details, refer to [OutputDatabaseDefinition](https://docs.aimsun.com/next/22.0.1/UsersManual/OutputDatabaseDefinition.html) and [Global Trajectories](https://docs.aimsun.com/next/22.0.1/UsersManual/StatisticalSimulationResults.html#global-trajectories)

We need to establish file paths for the simulation tables and the key table linking centroids in the supply  demand simulator to  the demand simulator zones:

```ruby
key=r"/home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/Scripts/id.csv"

result_folder=r'/home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/%s'%i_prime
```

The code will establish a linear regression for travel times between each origin and destination in the current iteration compared to the previous one. Additionally, it will calculate the average travel time in two versions: one considering all regions with updated travel times, and the second considering all regions present in the model. These results will be saved in the supply folder

To upload the recently generated table, we duplicate the file into the temp folder.

```ruby
cp /home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/"$i"/Demand/am_from_sim_"$i".csv /home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/temp/learned_amcosts.csv
```

We remove the previous `demand.learned_amcosts` using the `SQL DELETE` command.

```ruby
  sudo -i -u postgres psql tel_aviv_1 -c " DELETE FROM demand.learned_amcosts" 
```
We upload the updated `demand.learned_amcosts` using the `SQL COPY` command

```ruby
sudo -i -u postgres psql tel_aviv_1 -c "COPY demand.learned_amcosts FROM '/home/yedidya/Dropbox/Operating_Autonomous_Vehicles_in_Israel/Rebalance/Full_Rebalance/temp/learned_amcosts.csv' DELIMITER ',' CSV HEADER ;"
```
The loop is now closed; you can execute the model and analyze the outcomes.



