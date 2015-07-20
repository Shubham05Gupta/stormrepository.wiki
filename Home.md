# APACHE STORM

Apache Storm is a free and open source distributed realtime computation system. Storm makes it easy to reliably process unbounded streams of data, doing for realtime processing what Hadoop did for batch processing. 

**Storm Components -:**

Nimbus -: Nimbus is responsible for distributing code around the cluster, assigning tasks to machines, and monitoring for failures.

Supervisor-: The supervisor listens for work assigned to its machine and starts and stops worker processes as necessary based on what Nimbus has assigned to it.

Zookeeper-: All coordination between Nimbus and the Supervisors is done through a Zookeeper cluster.

Topology-: A network of spouts and bolts.

Spout -:  A spout is a source of streams that generates input tuples to a topology.

Bolt -: A bolt consumes tuple input streams, performs business logic, and potentially can emit new streams.

### Running Apache Storm on Windows.

Following steps need to be followed :-

**Install Java -:**
Download and install a JDK (Storm works with both Oracle and OpenJDK 6/7). For this setup I have used JDK 7 from Oracle.
I installed Java in : 
C:\Java\jdk1.7.0_04\

**Install Python -:**
To test the installation, we’ll be deploying the “word count” sample from the storm-starter project which uses a multi-lang bolt written in python. I used python 3.4.3 which can be downloaded here.
I installed python in:
C:\Python34

**Install and Run Zookeeper -:**
Download Apache Zookeeper 3.3.6 and extract it. Configure and run Zookeeper with the following commands:
> cd zookeeper-3.3.6
>copy conf\zoo_sample.cfg conf\zoo.cfg
>.\bin\zkServer.cmd

**Install Storm -:**
 The changes that allow Storm to run seamlessly on Windows have not been officially released yet, but you can download a build with those changes incorporated here.
Extract that file to the location of your choice. I choose C:\

### Configure Environment Variables -:
On Windows Storm requires the STORM_HOME and JAVA_HOME environment variables to be set, as well as some additions to the PATH variable:

JAVA_HOME
C:\Java\jdk1.7.0_04
STORM_HOME
C:\storm-0.9.1-incubating-SNAPSHOT-12182013
In  PATH  Add
%STORM_HOME%\bin;%JAVA_HOME%\bin;C:\Python34;C:\Python34\Lib\site-packages\;C:\Python\scripts\;


**For Example-:**
Deploy the “Word Count” Topology  -:
Either build the storm-starter project from source, or download a pre-built jar.
I have downloaded a pre-built jar and placed it in c:\

Deploy the Word Count topology to your local cluster with the storm jar command:

**C:\>storm jar storm-starter-0.0.1-SNAPSHOT-jar-with-dependencies.jar storm.start**
**er.WordCountTopology WordCount -c nimbus.host=localhost**


And at last if you reload the Storm UI page, you should now see the “WordCount” topology listed and can click on the link to verify that the topology is processing data.

