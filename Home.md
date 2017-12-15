# ADAMpro documentation

ADAMpro is the persistent polystore (based on Apache Spark) for all data required for retrieval. 

## Quick start – Getting started

In the following, we present how to easily setup and run ADAMpro. For this, we make use of the Docker image released on [Docker Hub](https://hub.docker.com/r/vitrivr/adampro/).

Pull the image using
```
docker pull vitrivr/adampro:latest
```

or run directly using (with the recommended ports being opened):
```
docker run --name adampro -p 4040:4040 -p 5890:5890 -p 9099:9099 -d vitrivr/adampro:latest
```
where port 5890 denotes the port to connect with an application to ADAMpro, port 9099 serves the ADAMpro web UI and port 4040 is for the Spark web UI.

After the creation of the container, you can navigate to

```
http://localhost:9099
```
to open the ADAMpro UI (and ``http://localhost:4040`` for the Spark UI). Furthermore, you can connect on port 5890 to make use of the database.

Using the aforementioned options for creating the Docker container, will create a container which stores the data in Apache Parquet files. Other Docker tags are available for containers which e.g., come with PostgreSQL and solr installed, or which use HDFS.