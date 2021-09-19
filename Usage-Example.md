# Usage Example

The following page describes a complete exmaple and will guide you through the application work flow.

## Build the application

Build the application using Golang. Use the proper GOOS and GOARCH parameters from https://golang.org/doc/install/source#environment:

```sh
env GOOS=[host_operating_system] GOARCH=[host_cpu] go build -o toggl-trello-kpi cmd/main.go
```

## Grafana Dashboard configuration

The first step requires you to configure the Grafana Dashboard. Read the [Grafana-Configuration](https://github.com/sitMCella/toggl-trello-kpi/wiki/Grafana-Configuration) page.

Run the application with the following command line parameter in order to create a Grafana Dashboard using the configuration specified in the file `configuration/settings.yml`.

```sh
./toggl-trello-kpi -choice=8
```

## Download the Trello cards information as CSV file

Run the following command to download the Trello cards information as a CSV file. The name of the CSV file is "trello_entries.csv":

```sh
./toggl-trello-kpi -choice=2
```

Move the CSV file in the directory "data":

```sh
mkdir data
mv trello_entries.csv data/
```

The following is an example of the file "trello_entries.csv":

```csv
Id,Name,Closed,Labels,Project,Customer,Team,Type
61474e97857267779c89fd4a,KPI-2 Implement the initial design of the application.,false,"Acme Inc,DevOps,Acme KPIs,Implementation",Acme KPIs,Acme Inc,DevOps,Implementation
6147505e1f9bd20d809547a8,KPI-3 Investigate the tools and frameworks.,false,"Acme Inc,DevOps,Acme KPIs,Study",Acme KPIs,Acme Inc,DevOps,Study
61474d4b26e8682cf6884bf4,KPI-1 Work on the initial design of the applicaiton.,false,"DevOps,Acme Inc,Design,Acme KPIs",Acme KPIs,Acme Inc,DevOps,Design
```

## Download the Toggl entries information as CSV file

Run the following command to download the Toggl entries information as a CSV file. The name of the CSV file is "toggl_time_entries.csv":

```sh
./toggl-trello-kpi -choice=1 2021 02
```

Nothe that the application command requires you to specify the year and the month (as number) as command line parameters.

Move the CSV file in the directory "data":

```sh
mv toggl_time_entries.csv data/toggl_time_entries_february.csv
```

The following is an example of the file "data/toggl_time_entries_february.csv":

```csv
Id,Description,Start,Stop,Duration,Billable,Workspace_id,Project_id,Tags,Trello_card_id
5476794780,Work on an initial design of the application.,2021-02-16T09:00:00Z,2021-02-16T12:00:00Z,10800,false,946245,945251863,DevOps engineer,
5321676357,Investigate the tools and framweork to use for the initial implementation.,2021-02-16T13:00:00Z,2021-02-16T17:00:00Z,14400,false,946245,945251863,DevOps engineer,
5942555324,Investigate the tools and framweork to use for the initial implementation.,2021-02-17T09:00:00Z,2021-02-17T12:00:00Z,10800,false,946245,945251863,DevOps engineer,
4524674311,Implement the application based on the initial design.,2021-02-17T13:00:00Z,2021-02-17T17:00:00Z,14400,false,946245,945251863,DevOps engineer,
```

## Assign the Trello Card IDs to the Toggl entries

Open the file "data/toggl_time_entries_february.csv" and manually add the value of the Trello Card ID from the file "data/trello_entries.csv" as the last parameter for each Toggl entry.

The file "data/toggl_time_entries_february.csv" should be updated as following, based on the current example:

```csv
Id,Description,Start,Stop,Duration,Billable,Workspace_id,Project_id,Tags,Trello_card_id
5476794780,Work on an initial design of the application.,2021-02-16T09:00:00Z,2021-02-16T12:00:00Z,10800,false,946245,945251863,DevOps engineer,61474d4b26e8682cf6884bf4
5321676357,Investigate the tools and framweork to use for the initial implementation.,2021-02-16T13:00:00Z,2021-02-16T17:00:00Z,14400,false,946245,945251863,DevOps engineer,6147505e1f9bd20d809547a8
5942555324,Investigate the tools and framweork to use for the initial implementation.,2021-02-17T09:00:00Z,2021-02-17T12:00:00Z,10800,false,946245,945251863,DevOps engineer,6147505e1f9bd20d809547a8
4524674311,Implement the application based on the initial design.,2021-02-17T13:00:00Z,2021-02-17T17:00:00Z,14400,false,946245,945251863,DevOps engineer,61474e97857267779c89fd4a
```

Currently the application does not offer any tools that might help on the assignment of the Trello Card ID for the Toggl entries.

## Create a Bash script for injecting the data in the database

Create a Bash script with file name "data/insert_data.sh" with the following content:

```sh
cd ..
./toggl-trello-kpi -choice=3 data/trello_entries.csv trello_card
./toggl-trello-kpi -choice=3 data/toggl_time_entries_february.csv toggl_time
```

This Bash script will be used for injecting the data in the database.

## Run the application

Execute the following command for running the database and the Grafana dashboard:

```sh
docker-compose -f docker-compose.yml up
```

Wait for the database and Grafana to be up and running.

## Inject the data in the database

Execute the following command:

```sh
cd data
./insert_data.sh
```

## Access Grafana

Open the following URL in the Browser:

```
http://localhost:3000
```

The Grafana login page should open. Use the following username and passowrd:

```
username: admin
password: admin
```

Open the Dashboard "Toggl and Trello" in Grafana.

The following is the Grafana dashboard:

![Grafana Dashboard](https://github.com/sitMCella/toggl-trello-kpi/wiki/images/Grafana_Dashboard_example.png)
