
SimMobility preday is an open-source, multi-scale simulator designed for the creation and evaluation of mobility portfolios through demand generation. It encompasses a multitude of sub-models to interactively simulate behaviors within an urban system, ultimately generating Daily Activity Schedules for each individual in the population. A meso simulation of the road network is conducted using Aimsun Next, a dynamic traffic simulator.

The integration of the two simulators is crucial to achieving equilibrium between supply and demand. Therefore, a demand and supply rebalancing process was implemented. Network performance, represented by travel times from the supply simulator (Aimsun Next), is fed back to the demand simulator (SimMobility preday) to update agents' knowledge, facilitating a day-to-day learning process. This iterative cycle persisted until the travel times between successive iterations became negligible.


*more information about SimMobility on simmobility repository :*
*https://github.com/smart-fm/simmobility-prod*

*more information about Aimsun Next on Aimsun website:*
*https://www.aimsun.com/*

To accomplish this, we have developed essential system components that, once individually prepared, can be seamlessly executed together in a loop within the Ubuntu terminal. 

<a href="https://ibb.co/3YhD8kf"><img src="https://i.ibb.co/mFzLYSv/Screenshot-2023-11-15-155924.png" alt="Screenshot-2023-11-15-155924" border="0"></a>

(commends order on ubuntu terminal loop)


*  [Initiating the configuration process](Initiating-the-configuration-process)

*  [Environmental model](Initiating-the-configuration-process)


*  [AV controller inputs and outputs](Initiating-the-configuration-process)



## Data sets

As part of the research conducted at the Laboratory for Future Transportation, we have developed several databases that we are delighted to share with the research community. For more details, [Data set](Data-set)





