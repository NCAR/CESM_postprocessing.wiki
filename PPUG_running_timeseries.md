The **timeseries** wrapper script reads calls the timeseries_generate script in parallel which reads the env_timeseries.xml file, defines the necessary input specifier class option to the pyReshaper tool, and calls the reshaper to convert CESM history time slice output data into single variable time series files for specified components and history output streams.

The timeseries generation relies on the adherence to the `CESM Model File Naming Conventions <http://www.cesm.ucar.edu/models/cesm2.0/filename_conventions_cesm.html>`_.
 
Users may customize the behavior of the pyReshaper by modifying the XML input values in the env_timeseries.xml file. 