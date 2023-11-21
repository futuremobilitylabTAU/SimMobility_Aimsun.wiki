Aimsun Ride is a platform that integrates state-of-the-art researcher-driven design, incorporating and enhancing these innovations within the Aimsun Next road simulation. This allows transportation researchers to analyze the impact of Mobility on Demand services on various factors, including energy consumption and supply-demand balance. The key operator within the customizable edit set is DRT-Taxi, which employs a simple proximity-based vehicle assignment strategy. This involves selecting the closest vehicle in terms of travel time to efficiently fulfill a DRT request's pick-up location. Explore further at [Aimsun Ride Research Program](https://www.aimsun.com/aimsun-ride-research-program/)

The DRT TAXI operator relies on two central inputs: the vehicle fleet and the demand for service trips. In the course of our laboratory research, we devised three primary scripts: one that translates the demand from Simobility into a `JSON` file suitable for integration into the simulator, another script that determines random locations on the network for a given number of fleet vehicles in each region, and a third script that analyzes the resulting data.

## request generation

[‏‏`requst_gen.py`](https://github.com/futuremobilitylabTAU/SimMobility_Aimsun/blob/main/DRT-Taxi%20inputs%20and%20outputs/%E2%80%8F%E2%80%8Frequst_gen.py) processes the Simmobility activities file along with a map correlating a list of coordinates from all roads in the model to traffic areas in the demand simulator. The script generates a `JSON` file, serving as the output for `AIMSUN RIDE`.

To begin, it necessitates the file paths for both the activities file and the [‏‏`ket_cord_filterd_sample.csv‏‏`](https://github.com/futuremobilitylabTAU/SimMobility_Aimsun/blob/main/DRT-Taxi%20inputs%20and%20outputs/ket_cord_filterd_sample.csv) coordinates map. Additionally, specify the destination where you wish to store the results.

‏‏`ket_cord_filterd_sample.csv‏‏` comprises a list of coordinates on road sections, providing details about the road itself, the preceding and succeeding roads in the direction of flow, the city, and, crucially, the supernumber of the area in the demand simulator.

```ruby
path_das=r'C:\Users\ASUS\Desktop\Thesis_AMOD\assets\cluster_and_anlysis\activity_schedule\Das'
path_centroid_circle=r'C:\Users\ASUS\Desktop\Thesis_AMOD\assets\cluster_and_anlysis\section_coordination_by_taz\ket_cord_filterd.csv'

## Save the result
outputs_folder=r'C:\Users\ASUS\Desktop\Thesis_AMOD\assets\cluster_and_anlysis\amod_schedule\requst.json'
```
It is crucial to accurately define the experiment's time parameters, including the date and time, within the `AIMUN NEXT` script. The `AIMSUN RIDE` processes all requests based on their assigned travel times in the simulation. Any error in configuring the time may result in a simulation that fails to interpret requests accurately.

The time interval from 6:00 to 6:30 is denoted as "6.25" in the activity file, while the subsequent interval from 6:30 to 7:00 is represented as "6.75," and so forth.


```ruby
simulation_year=2022
simulation_mounth=5
simulation_day=18

start_time=6.25 
end_time=10.75
```
We also need to specify the mode of mobility-on-demand service represented in the activity file, such as taxi or AMoD.

```ruby
das = das[das['stop_mode']=='Taxi']
```
Additional filters can be incorporated based on research requirements; in our case, we filtered trips that either originate or terminate outside the simulation area.

```ruby
das = das[das['stop_zone'].isin([41,42,43])==False]
das = das[das['prev_stop_zone'].isin([41,42,43])==False]
```

The outcome is a ['requst_not_interial_section_cord_sample.json'](https://github.com/futuremobilitylabTAU/SimMobility_Aimsun/blob/main/DRT-Taxi%20inputs%20and%20outputs/requst_not_interial_section_cord_sample.json) JSON file ready to be utilized as input for AIMSUN RIDE.

## fleet generation

The second [`veh_fleet.py`](https://github.com/futuremobilitylabTAU/SimMobility_Aimsun/blob/main/DRT-Taxi%20inputs%20and%20outputs/veh_fleet.py) script is tasked with generating a JSON file that captures the fleet's spatial distribution across the road network. For this assignment, the metropolis is segmented into neighborhoods, each with a predetermined number of fleet vehicles. In the context of the State of Israel, these neighborhoods correspond to local authorities in the Tel Aviv metropolitan area, including Petah Tikva, Ramat Gan, and, of course, Tel Aviv itself.

The script assigns each vehicle to a specific neighborhoods within a designated demand area and further refines its placement to a specific road segment within that area. The [`taxi_statictic.csv`](https://github.com/futuremobilitylabTAU/SimMobility_Aimsun/blob/main/DRT-Taxi%20inputs%20and%20outputs/taxi_statictic.csv) contains the count of vehicles in each neighborhood, and [`City_Key.csv`](https://github.com/futuremobilitylabTAU/SimMobility_Aimsun/blob/main/DRT-Taxi%20inputs%20and%20outputs/City_Key.csv) serves as the key linking demand simulator area IDs to the respective neighborhoods. The `ket_cord_filterd_sample.csv` file is described as mentioned earlier. At the beginning of the file, it's crucial to define the routes for these tables and specify the file in which we intend to save the results.

```ruby
### Key from Trafic Zones to City 
path_city_key=r'C:\Users\ASUS\Dropbox\Operating_Autonomous_Vehicles_in_Israel\SimulationforElectricEnergy\AMOD_from_taxi_simulation\DataBase Inputs\City_Key.csv'

### Israel Transportation Ministry Data
taxi=r'C:\Users\ASUS\Dropbox\Operating_Autonomous_Vehicles_in_Israel\SimulationforElectricEnergy\AMOD_from_taxi_simulation\DataBase Inputs\taxi_statictic.csv'

### Cordinant List on Road Section on the Supply Model by Trafic Zone
path_centroid_circle=r'C:\Users\ASUS\Dropbox\Operating_Autonomous_Vehicles_in_Israel\SimulationforElectricEnergy\AMOD_from_taxi_simulation\DataBase Inputs\ket_cord_filterd.csv'

## Save the result Location
outputs_folder=r'C:\Users\ASUS\Dropbox\Operating_Autonomous_Vehicles_in_Israel\SimulationforElectricEnergy\AMOD_from_taxi_simulation\veh_section_cord_2023.json'

```

In a designated list, it is essential to specify the neighborhoods for which we intend to assemble the fleet based on the statistics provided in the table

```ruby
## Tel Aviv Mero -Area Towns
list_of_cities=["OR YEHUDA","AZOR","ELISHAMA","BE'ER YA'AQOV","BET DAGAN","BENE BERAQ","BENE ATAROT","BAT YAM","GIV'AT SHEMU'EL","GIV'ATAYIM",'GANNE TIQWA',"HOD HASHARON","HERZLIYYA","HOLON","YAGEL","YEHUD","KEFAR SAVA","LOD","MAGSHIMIM","MISHMAR HASHIV'A","NES ZIYYONA","PETAH TIQWA","QIRYAT ONO","QIRYAT EQRON","RISHON LEZIYYON","REHOVOT","RAMLA","RAMAT GAN","RAMAT HASHARON","RA'ANNANA","TEL AVIV - YAFO"]
```
Each operator in the simulation is assigned a unique identifier, a numerical code, and an operator name, all of which need to be defined.
```ruby
### JSON  Data for Aimsun Ride simulator
operator_id="c6b8efd5-0c03-438c-9a54-a81096a6bf97"
operator_name="DRT-Taxi operator"
```

Vehicle types are specified in the road network file, and a distinct vehicle type must be defined for the autonomous vehicle (AV) service within that file. Furthermore, the corresponding Vehicle Type ID must be incorporated into the script.

```ruby
aimsun_veh_number=18373060
```

The outcome is a ['veh.json'](https://github.com/futuremobilitylabTAU/SimMobility_Aimsun/blob/main/DRT-Taxi%20inputs%20and%20outputs/veh.json) JSON file ready to be utilized as input for `AIMSUN RIDE`.

## Output

The simulation outcomes are stored in a `JSON` file, documenting every service trip and interactions with the operator's service. The script is designed to analyze results, convert them into `CSV` format, generate a comprehensive statistics table, and create a `GEOJSON` map layer compatible with GIS software like `QGIS`. In this file, it is essential to specify the file paths for the simulation's data file and designate the locations where the results will be saved.

```ruby
#%% Tables Making from-Json

outputs=r'C:\Users\ASUS\Desktop\out.json'

###save location
geojson_req=r'C:\Users\ASUS\Desktop\gabi_to_req_full.json'
geojson_dest=r'C:\Users\ASUS\Desktop\gabi_to_dest_full.json'
req=r'C:\Users\ASUS\Desktop\req_full.csv'
trips_to_dest=r'C:\Users\ASUS\Desktop\trips_to_dest_full.csv'
trips_to_req=r'C:\Users\ASUS\Desktop\trips_to_req_full.csv'
stat1=r'C:\Users\ASUS\Desktop\stat_full.csv'
all_veh_events=r'C:\Users\ASUS\Desktop\veh_event.csv'
```



