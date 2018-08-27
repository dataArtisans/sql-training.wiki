# Setup the Training Environment

The Apache Flink SQL Training is based on the Flink's SQL CLI client, an interactive client to submit SQL queries to Flink and visualize the results. The training assumes basic knowledge of SQL. You will not need to write Java or Scala code or use an IDE. 

The training environment is set up using Docker Compose.

Hence, you need to have Docker installed on your machine. 

## The Docker Compose Setup

The Docker Compose setup which consists of multiple Docker containers that run different services: 

* a Flink SQL client container to submit queries and visualize their results,
* a Flink master and a Flink worker container to execute queries,
* an Apache Kafka node to produce input streams and consume result streams,
* an Apache Zookeeper node ,which is required by Kafka, and
* an ElasticSearch node to maintain an external materialized table.

Except for the Flink SQL client container, all containers are started from images that are publicly available on Docker Hub. 

The Flink SQL client image needs to be manually built.

### Building the Flink SQL CLI client Docker image

**TODO**

## Starting the Training Environment

Start the training environment.

```bash
docker-compose up -d
```

This command brings up all containers of the Docker Compose configuration in detached mode.

When running the command for the first time, it might take a couple of minutes to download all required Docker images. Once the images are downloaded, the environment starts in a few seconds.

## Entering the SQL CLI client

Enter the SQL CLI client:

```bash
docker-compose exec sql-client ./sql-client.sh
```

The command starts the SQL CLI client in the container.
You should see the welcome screen of the CLI client.

```

                                   ▒▓██▓██▒
                               ▓████▒▒█▓▒▓███▓▒
                            ▓███▓░░        ▒▒▒▓██▒  ▒
                          ░██▒   ▒▒▓▓█▓▓▒░      ▒████
                          ██▒         ░▒▓███▒    ▒█▒█▒
                            ░▓█            ███   ▓░▒██
                              ▓█       ▒▒▒▒▒▓██▓░▒░▓▓█
                            █░ █   ▒▒░       ███▓▓█ ▒█▒▒▒
                            ████░   ▒▓█▓      ██▒▒▒ ▓███▒
                         ░▒█▓▓██       ▓█▒    ▓█▒▓██▓ ░█░
                   ▓░▒▓████▒ ██         ▒█    █▓░▒█▒░▒█▒
                  ███▓░██▓  ▓█           █   █▓ ▒▓█▓▓█▒
                ░██▓  ░█░            █  █▒ ▒█████▓▒ ██▓░▒
               ███░ ░ █░          ▓ ░█ █████▒░░    ░█░▓  ▓░
              ██▓█ ▒▒▓▒          ▓███████▓░       ▒█▒ ▒▓ ▓██▓
           ▒██▓ ▓█ █▓█       ░▒█████▓▓▒░         ██▒▒  █ ▒  ▓█▒
           ▓█▓  ▓█ ██▓ ░▓▓▓▓▓▓▓▒              ▒██▓           ░█▒
           ▓█    █ ▓███▓▒░              ░▓▓▓███▓          ░▒░ ▓█
           ██▓    ██▒    ░▒▓▓███▓▓▓▓▓██████▓▒            ▓███  █
          ▓███▒ ███   ░▓▓▒░░   ░▓████▓░                  ░▒▓▒  █▓
          █▓▒▒▓▓██  ░▒▒░░░▒▒▒▒▓██▓░                            █▓
          ██ ▓░▒█   ▓▓▓▓▒░░  ▒█▓       ▒▓▓██▓    ▓▒          ▒▒▓
          ▓█▓ ▓▒█  █▓░  ░▒▓▓██▒            ░▓█▒   ▒▒▒░▒▒▓█████▒
           ██░ ▓█▒█▒  ▒▓▓▒  ▓█                █░      ░░░░   ░█▒
           ▓█   ▒█▓   ░     █░                ▒█              █▓
            █▓   ██         █░                 ▓▓        ▒█▓▓▓▒█░
             █▓ ░▓██░       ▓▒                  ▓█▓▒░░░▒▓█░    ▒█
              ██   ▓█▓░      ▒                    ░▒█▒██▒      ▓▓
               ▓█▒   ▒█▓▒░                         ▒▒ █▒█▓▒▒░░▒██
                ░██▒    ▒▓▓▒                     ▓██▓▒█▒ ░▓▓▓▓▒█▓
                  ░▓██▒                          ▓░  ▒█▓█  ░░▒▒▒
                      ▒▓▓▓▓▓▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒░░▓▓  ▓░▒█░
          
    ______ _ _       _       _____  ____  _         _____ _ _            _  BETA   
   |  ____| (_)     | |     / ____|/ __ \| |       / ____| (_)          | |  
   | |__  | |_ _ __ | | __ | (___ | |  | | |      | |    | |_  ___ _ __ | |_ 
   |  __| | | | '_ \| |/ /  \___ \| |  | | |      | |    | | |/ _ \ '_ \| __|
   | |    | | | | | |   <   ____) | |__| | |____  | |____| | |  __/ | | | |_ 
   |_|    |_|_|_| |_|_|\_\ |_____/ \___\_\______|  \_____|_|_|\___|_| |_|\__|
          
        Welcome! Enter HELP to list all available commands. QUIT to exit.
```

You can leave the client by pressing `CTRL-C` or typing `quit` or `exit`.

## Running a Simple Query

You can list the available tables of the CLI client by running

```bash
Flink SQL> SHOW TABLES;
TaxiRides
```

The training setup features a built-in streaming table `TaxiRides`. 

To inspect the schema of the table run

```bash
Flink SQL> DESCRIBE TaxiRides;
root
 |-- rideId: Long
 |-- taxiId: Long
 |-- driverId: Long
 |-- isStart: Boolean
 |-- lon: Float
 |-- lat: Float
 |-- rowTime: TimeIndicatorTypeInfo(rowtime)
 |-- psgCnt: Integer
`````

To execute a simple query run

```bash
SELECT * FROM TaxiRides;
```

The CLI client will enter the result visualization mode and display the results.

```bash
rideId                    taxiId                  driverId                   isStart                       lon                       lat                   rowTime                    psgCnt
  9002                2013005566                2013005563                      true                 -73.97846                 40.734467     2013-01-01 00:23:00.0                         5
  9003                2013003795                2013003792                      true                   -73.974                 40.791603     2013-01-01 00:23:00.0                         3
  9004                2013000895                2013000892                      true                 -73.95546                 40.779606     2013-01-01 00:23:00.0                         1
  9005                2013002232                2013002229                      true                 -73.93547                 40.815697     2013-01-01 00:23:00.0                         1
  9006                2013002618                2013002615                      true                       0.0                       0.0     2013-01-01 00:23:00.0                         1
  9007                2013006963                2013006959                      true                -73.973404                  40.76393     2013-01-01 00:23:00.0                         1
  9008                2013006964                2013006960                      true                -74.004845                 40.718998     2013-01-01 00:23:00.0                         1
```

You can leave the result visualization mode by pressing `q`. The mode provides more functionality as shows at the bottom.

## Shutting Down the Training Environment

The training environment is shut down by leaving the CLI client (type `quit` and hit `ENTER`) and executing

```bash
docker-compose down
```
