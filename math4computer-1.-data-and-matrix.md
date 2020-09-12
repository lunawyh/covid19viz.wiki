1. Data types

    [Python data types](https://www.w3schools.com/python/python_datatypes.asp)

2. List

    [List operation](https://www.w3schools.com/python/python_lists.asp)

3. 2D matrix with numpy

    [Python matrix and operations](https://www.programiz.com/python-programming/matrix)

3.1 from list to array (codes for CA)
        
        arr_data_all = numpy.array(lst_data)
        # get kinds of date
        l_dates = sorted( list(set(arr_data_all[1:].T[1])) )

3.2 array operations (codes for IL)

        total_cases = (sum(map(int, l_cases2[1])))
        total_death = (sum(map(int, l_cases2[2])))

3.3 array appending and sharping (codes for FL)

        l_cases2 = np.reshape(nam_num_case, (len(nam_num_case)/5, 5)).T
        l_data = np.vstack((l_cases2[0], l_cases2[3], l_cases2[4])).T 

