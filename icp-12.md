## BDP - ICP - 12

## This ICP is about implementing spark Graph Frames and GraphX.

### (1) Imported all the libraries and created a Spark Context and imported the dataset given as a csv file and created a data frame and then created a graph out of the data frame.

station_dataf= sqlcontext.read.format("csv").option("header", "true").csv('201508_station_data.csv')
trips_dataf= sqlcontext.read.format("csv").option("header", "true").csv('201508_trip_data.csv')
station_dataf.show()

![](https://github.com/sowmyareddy14/BDP-ICP-12/blob/master/Documentation/i12-1.PNG)

### (2) Concatenate chunks into lists and convert to data frame

Concatenated the lat and long colums using lit function.

concat = station_dataf.select(concat("lat", lit(","),"long")).alias("location")

![](https://github.com/sowmyareddy14/BDP-ICP-12/blob/master/Documentation/i12-2.PNG)

### (3) Remove Duplicates 

Using Drop Duplicates method dropped duplicates.

station_dataf_dropduplicates =  station_dataf.dropDuplicates()

![](https://github.com/sowmyareddy14/BDP-ICP-12/blob/master/Documentation/i12-3.PNG)

### (4) Naming the colums and (5) Output the DataFrame

Renamed the station_id column to id and created a data frame and used distinct to remove duplicates.

station_data_df_renamecolumns=station_data_df.withColumnRenamed("station_id","id").select("id").distinct()

![](https://github.com/sowmyareddy14/BDP-ICP-12/blob/master/Documentation/i12-4.PNG)


### (6) Created Vertices from data frame 

station_vertices = station_data_df.withColumnRenamed("name","id").select("id").distinct() station_vertices.show()

![](https://github.com/sowmyareddy14/BDP-ICP-12/blob/master/Documentation/i12-5.PNG)

### (7) Show Vertices

First created a graph and then showed the vertices

g=GraphFrame(station_vertices,trip_edges)

g.vertices.show(20)

![](https://github.com/sowmyareddy14/BDP-ICP-12/blob/master/Documentation/i12-6.PNG)


### (8) Show Edges

g.edges.show(20)

![](https://github.com/sowmyareddy14/BDP-ICP-12/blob/master/Documentation/i12-7.PNG)

### (9) Vertex in degree

![](https://github.com/sowmyareddy14/BDP-ICP-12/blob/master/Documentation/i12-8.PNG)

### (10) Vertex out degree

![](https://github.com/sowmyareddy14/BDP-ICP-12/blob/master/Documentation/i12-9.PNG)

### (11) Motif Findings

![](https://github.com/sowmyareddy14/BDP-ICP-12/blob/master/Documentation/i12-10.PNG)

## Bonus 

### (1) Vertex degree

![](https://github.com/sowmyareddy14/BDP-ICP-12/blob/master/Documentation/i12-11.PNG)

### (2) Most Common destinations

![](https://github.com/sowmyareddy14/BDP-ICP-12/blob/master/Documentation/i12-12.PNG)

### (3) Degree Ratio

![](https://github.com/sowmyareddy14/BDP-ICP-12/blob/master/Documentation/i12-13.PNG)




