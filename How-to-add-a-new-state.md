Following steps to add new state, then add more codes and make it better:

1. add brief name the state (for example ST) to the 1st line of 

    ../state.txt

2. run program to generate basic codes

    python covid.py

3. change the configuration file of the state with inputting map image of the state, website link of COVID-19 by state officer and full name of the state in
 
    ./st/state_config.csv

4. define the type_download in above file, and then add this unique number for downloading data in 

    covid.py

    You can copy and modify the template paragraph of codes with comments "# This is a template entry into one state, to COPY and MODIFY, do NOT REMOVE or CHANGE"

5. Edit the special python file, which is generated automatically to grab data, and then finish parsing updating date and cases data in

    ./st/dataGrab(state name).py

6. run program to test all functions, and press shortcuts keys like F5, F3 or F7 etc.

    python covid.py


