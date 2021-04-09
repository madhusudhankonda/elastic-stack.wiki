# Metricbeats 
Metricbeats ship system metrics to destinations like Elasticsearch for monitoring, visualization and analysis.

## Installing and configuring Metricbeat

- [Download and Install Metribeat](https://www.elastic.co/downloads/beats/metricbeat) from this location, choosing the appropriate installation for your operating system.
- Configure by editing metricbeat.yml - add the required output section to talk to Logstash/Elasticsearch

## Metrics and Metricsets

## Configure Modules
Metricbeat binary comes with few modules - modules are software packages connecting to the source system to fetch the data. For example, if you wish to fetch the metrics data from MySQL server, you need to enable `mysql` module. Enabling of a module is simple:

Change directory to `<metricbeat_home>/bin` and execute the following command to enable mysql module:

`metricbeat modules enable mysql`

This will enable MySQL module - head over to `modules.d` folder and find that mysql.yml file is available for modification.

To list the modules, simply issue:
`./metricbeat modules list`

## Run the Metricbeat
Now that metricbeat configuration and respective modules were enabled, execute the metricbeat:
`./metricbeat -e`
