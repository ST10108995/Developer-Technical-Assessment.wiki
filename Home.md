# Welcome to the Developer-Technical-Assessment wiki!

## Instructions
1. First, enter .venv\Scripts\activate into the terminal to activate the virtual environment.
2. Then run the hotspots.py file in order to generate a database. This file should only be run once, as running it multiple times will create more entries in the database.
3. Lastly, run the plotting.py file to generate a new iteration of the hotspots. This file will create a new iteration every time it is run.

## Hotspots.py
### Introduction
I realised that the best way for the hotspots to be represented was as a series of x and y coordinates. Each unit represents a meter, meaning that the coordinates would range from 1 to 5000. I decided to store said coordinates in an SQLite file, which I viewed using DB Browser. My machine is not very powerful, and thus I had trouble constantly rendering and executing the program. I had to use an import called KDTree to optimise how the hotspot coordinates were generated.
### Function 1: create_table
The create_table function establishes a table named hotspots with columns for an auto-incrementing ID, x and y coordinates, and a channel identifier. Auto-incrementing the hotspot ID meant that I could save some time by offloading the task to the database query.
### Function 2: too_close
The query_ball_point method of KDTree is used to find all points within a specified radius from a given point. KDTree stands for k-dimensional tree. It’s a data structure that organises points in a k-dimensional space. It allows for efficient range searches and nearest neighbour searches, making it ideal for spatial queries. This function simply checks if two hotspots are within 50 units/meters of each other and is called in the generate_hotspots function.
### Function 3: channelgen
The channelgen function generates a random channel identifier by converting a random integer between 65 and 69 to its corresponding character (A to E).
### Function 4: rng
The rng, or random number generator function, generates a random integer between 1 and 5000, which will be used for the hotspots' x and y coordinates.
### Function 5: generate_hotspots
The generate_hotspots function creates a list of hotspots. It tries to make it so that each new hotspot is at least 50 units/meters away from existing hotspots by utilising a KDTree for efficient spatial queries. The reason being that as the number of hotspots increases the number of checks that the function needs to make increases exponentially. I tried to add a counter to limit the number of attempts the function could make, but this meant that there was no telling how many hotspots would be within 50 units/meters of each other when the data was stored.
### Function 6: write_hotspots_to_db
The write_hotspots_to_db function first calls create_table to ensure the table exists, then inserts the generated hotspots into the database.
### Function 7: plothotaspots
The plothotspots function retrieves the hotspots from the database and visualises them in a scatter plot, with colours corresponding to their channel identifiers.
### Main Function
The main execution block generates 1000 hotspots, writes them to the database, and then visualises them by saving and displaying a scatter graph using Matplotlib. It also includes error handling for potential runtime or value errors.
## Plotting.py
### Introduction
As I neared the end of this assignment, the difficulty came down to how I was going to optimise the channels of the hotspots. The email mentioned that it would most likely be an iterative process. I realised that my machine did not have the computing power to optimise 1000 hotspots in a single execution, as it was barely able to place them, so instead, the process would have to be done one iteration at a time.
The KDTree import was used in the hotspots.py file however, the task was to switch channels, not move the hotspots further away. As such, the plotting.py file takes much longer to execute than the hotspots.py file. Each time it iterates, however, it stores the new channels of the hotspots in a new column in the database and saves the plot in a new picture.
### Function 1: calculate_distance
This function calculates the Euclidean distance between two points. I thought I would call this function more than once but as I began to code, I realised it could easily be integrated as part of the is_interfering function.
### Function 2: is_interfering
This function determines whether two hotspots are interfering with one another. If they are within 275 units/meters of each other and they are one the same channel, then they are interfering.
### Function 3: get_latest_column
This function makes use of the re or Regular Expression import. Regular Expression is used to check if a string contains a specified search pattern. In this case, it checks for the number of the iteration in the column heading of the database and returns the highest value it can find. It also came in handy when I was naming the plots.
### Function 4: load_hotspots
The purpose of this function is to ensure that the latest iteration is always the one being used.
### Function 5: count_interfering_hotspots
All this function does is count the number of interfering hotspots with each iteration. I made this function and called it in the main function so that I could see if the number of interfering hotspots became continually less with each iteration.
### Function 6: optimise_channels
The function starts by creating an empty dictionary updatedch to store the new channel assignments and a copy of the original hotspots list. It calculates the initial interference level using the count_interference_for function. The outer loop iterates through each hotspot (h1), while the inner loop compares it with every other hotspot (h2). If they interfere with each other, the code proceeds to find a better channel for h2. For each available channel, the code temporarily assigns it to h2 and checks the new interference level. If this new level is lower than
the previous one, it updates the best channel. If a better channel is found, it updates the channel for h2 in the updated_hotspots list and records this change in the updatedch dictionary. Finally, the function returns the dictionary of updated channels and the list of hotspots with their new assignments.
This function accounts for the vast majority of computing power used by the execution of this file.
### Function 7: iterate_channels
The code begins by fetching table information. The line cursor.execute("PRAGMA table_info(hotspots)") retrieves metadata about the hotspots table, including its columns. Then the list comprehension [col[1] for col in columns if re.match(r'iteration_\d+', col[1])] filters the columns to find those that match the pattern iteration_ followed by a number. The max function is then used to find the highest existing iteration number, and next_number is calculated to create a new column name. The line cursor.execute(f"ALTER TABLE hotspots ADD COLUMN {new_column_name} TEXT") then adds the new column to the hotspots table.
After that, a loop iterates through all hotspots, updating the new column with the corresponding channel for each hotspot based on its ID.
### Function 8: plothotspots
The point of this function is to plot the scatter graph showing all the hotspots. As per the instructions, all hotspots that are not interfering with one another have a black border while all the hotspots that are do have a red border. I tried to make the hotspots as visually compelling as possible to avoid confusion. All the interfering hotspots are linked with a red line. The function also saves each iteration as an image.
### Main Function
The main function first retrieves the current hotspots from the database using the load_hotspots function and prints the number of interfering channels. Then it optimises the hotspots using the optimise_channels function. If the channels were updated, this function processes the new hotspots to ensure they are correctly configured. Finally, this function visualizes the hotspots, providing a graphical representation of the network's state.
## Conclusion
I want to be honest and say that I did not expect this assignment to be as difficult as it was. This was my first time using tools like KDTree and Matplotlib. I understand that my final code will fall short in many areas, such as the fact that I did not insert any fail safes for if the hotspots.py file is run more than once. The execution time was another big issue as before the code had been optimised to use k-dimensional spatial search, the execution time was upwards of thirty minutes. Despite that, this assignment has furthered my growth as a Python developer.