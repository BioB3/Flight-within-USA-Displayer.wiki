## Class Diagram
![UML class diagram](https://github.com/BioB3/Flight-within-USA-Displayer/blob/main/UML%20diagrams/class_diagram.png)
## Sequence Diagrams
### Press buttons in search tabs
![Button pressed sequence diagram](https://github.com/BioB3/Flight-within-USA-Displayer/blob/main/UML%20diagrams/average_delay_button_pressed.png)
for other buttons, only some commands' name are changed
|Button|Controller command|FlightDataModel command|SearchTabGraphFrameCommand|
|-|-|-|-|
|**% On-time Flight**|percent_on_time|get_on_time_data|plot_on_time_graph|
|**% Departure Time Block**|percent_time_blk|get_time_blk_data|plot_dep_time_graph|
### Switch tab
![Tab switched sequence diagram](https://github.com/BioB3/Flight-within-USA-Displayer/blob/main/UML%20diagrams/tab_switched.png)