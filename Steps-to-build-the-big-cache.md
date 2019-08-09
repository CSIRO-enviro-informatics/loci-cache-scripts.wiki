# !!! Out of date
This page describes the process of building the cache. While it is a good guide of the steps involved in putting together the cache in a manual way, it is no longer THE way we do it. The process has been fully automated in docker, and can be found in `/docker/cache/` for this repo, and this should be now seen as THE method we use. 

We will not be synchronising the docker process and this documentation. 

# Reference: Steps to build the big cache:
Some variables used:
```
$EDITOR = Your favourite commandline text editor, vim, nano, micro, etc.
$INSTANCEDATA = Location where your harvested & compressed instance data will eventually be stored, eg: /mnt/data/instances
$GRAPHDBSOURCE = Location where all the source files are pulled from when building the graph.
``` 

## Run instance harvesters:

Prereqs:
- Lots of free hdd space, or attached volume
- Git
- Python3
- Python3-virtualenv

### ASGS

#### ASGS-2016
```
git clone https://github.com/CSIRO-enviro-informatics/asgs-dataset.git asgs-2016
cd asgs-2016
python3 -m virtualenv -p python3 ./venv
source ./venv/bin/activate
pip3 install -r ./requirements
mkdir -p ./asgs_dataset/_config
$EDITOR ./asgs_dataset/_config/__init__.py
```
Add suitable asgs-2016 config (see attached files)
```
mkdir -p ./instance
(venv) python3 new_graph_builder.py
```
wait for it to finish (all of asgs takes about 3-6 hours)
```
cd ./instance
cat *.nt | gzip -k --rsyncable > asgs_2016_instances.nt.gz
mv ./asgs_2016_instances.nt.gz $INSTANCEDATA/asgs_2016_instances.nt.gz
```

#### ASGS-2011
Same as ASGS-2016 but with a different config file
> Shane: Not sure this has actually been done before. The ASGS11 is in another branch, not mentioned below, and I am pretty sure that branch hasn't been merged for a while, so it probably doesn't even have the new_graph script in it. So while conceptually it is the same, it is out of date, so just watch out if you try it.

```
git clone https://github.com/CSIRO-enviro-informatics/asgs-dataset.git asgs-2011
> change branch to asgs2011
cd asgs-2011
python3 -m virtualenv -p python3 ./venv
source ./venv/bin/activate
pip3 install -r ./requirements
mkdir -p ./asgs_dataset/_config
$EDITOR ./asgs_dataset/_config/__init__.py
```
Add suitable asgs-2011 config (see attached files)
```
mkdir -p ./instance
(venv) python3 new_graph_builder.py
```
Wait for it to finish (all of asgs takes about 3-6 hours)
```
cd ./instance
cat *.nt | gzip -k --rsyncable > asgs_2011_instances.nt.gz
mv ./asgs_2011_instances.nt.gz $INSTANCEDATA/asgs_2011_instances.nt.gz
```

### Geofabric
```
git clone https://github.com/CSIRO-enviro-informatics/geofabric-dataset.git
cd geofabric-dataset
python3 -m virtualenv -p python3 ./venv
source ./venv/bin/activate
pip3 install -r ./requirements
mkdir -p ./geofabric/_config
$EDITOR ./geofabric/_config/__init__.py
```
Add suitable geofabric pyldapi config (see attached files)
```
mkdir -p ./instance
(venv) python3 new_graph_builder.py
```
Wait for it to finish (all of geofabric takes about 2 hours)
```
cd ./instance
cat *.nt | gzip -k --rsyncable > geofabric_instances.nt.gz
mv ./geofabric_instances.nt.gz $INSTANCEDATA/geofabric_instances.nt.gz
```

### GNAF
This harvester works best when its run on the same server that is serving the GNAF Postgres DB.

#### GNAF-current
```
git clone https://github.com/AGLDWG/gnaf-dataset.git gnaf-current
cd gnaf-current
python3 -m virtualenv -p python3 ./venv
source ./venv/bin/activate
pip3 install -r ./requirements
mkdir -p ./_config
$EDITOR ./_config/__init__.py
```
Add suitable GNAF-current pyldapi config (see attached files)
```
mkdir -p ./instance
(venv) python3 new_graph_builder.py
```
Wait for it to finish, this is a big one, it takes approx 48 hours.
It is possible to harvest just one class type at a time, to save resources, pass the register endpoint of the class type as argument to `new_graph_builder.py`.
```
cd ./instance
cat *.nt | gzip -k --rsyncable > gnaf_current_instances.nt.gz
mv ./gnaf_current_instances.nt.gz $INSTANCEDATA/gnaf_current_instances.nt.gz
```
#### GNAF-2016-05
The GNAF postgresDB needs to have the 2016-05 data in a different schema space. The config file for this harvest will need to reflect that.
```
** NOTE, this does not currently work. There are changes to the codebase required for GNAF-2016-05 which aren't pushed to their own branch **
git clone https://github.com/AGLDWG/gnaf-dataset.git --branch 2016-05 gnaf-2016-05
cd gnaf-current
python3 -m virtualenv -p python3 ./venv
source ./venv/bin/activate
pip3 install -r ./requirements
mkdir -p ./_config
$EDITOR ./_config/__init__.py
```
Add suitable GNAF-current pyldapi config (see attached files)
```
mkdir -p ./instance
(venv) python3 new_graph_builder.py
```
Wait for it to finish, this is a big one, it takes approx 48 hours.
It is possible to harvest just one class type at a time, to save resources, pass the register endpoint of the class type as argument to `new_graph_builder.py`.
```
cd ./instance
cat *.nt | gzip -k --rsyncable > gnaf_current_instances.nt.gz
mv ./gnaf_current_instances.nt.gz $INSTANCEDATA/gnaf_current_instances.nt.gz
```

## TODO: Finish instructions:

### Move instances:
`cp` or `ln -s` all of the instance .nt.gz files from `$INSTANCEDATA/` to `$GRAPHDBSOURCE/`

### Download linksets, 
eg:
```
wget https://loci-assets.s3-ap-southeast-2.amazonaws.com/linksets/ls_mb16cc.ttl
... and others
```
Move all linksets into `$GRAPHDBSOURCE/`

### Download ontologies,
eg:
```
wget http://www.linked.data.gov.au/def/loci/loci.ttl
wget https://raw.githubusercontent.com/CSIRO-enviro-informatics/geosparql-ext-ont/master/geox.ttl
wget http://linked.data.gov.au/def/asgs.ttl

... and others (void, prov, geosparql, geofabric, hyfeatures, gnaf)
```
Move all ontologies into `$GRAPHDBSOURCE/`

### Download reg views:
eg:
```
wget http://linked.data.gov.au/dataset/asgs2016/reg/?_view=reg&_format=text/turtle -O asgs2016.reg.ttl
wget http://linked.data.gov.au/dataset/geofabric/?_view=reg&_format=text/turtle -O geofabric.reg.ttl
... and others (asgs2011, gnaf-current, gnaf-2016-05)
```
Move all reg views into `$GRAPHDBSOURCE/`

## Set up graphdb:
Download the latest graphdb-standalone-bin zip, this actually requires entering email information, not sure if that can be automated.
> Shane: it is annoying you need an email, but after getting it once, we can just put it somewhere stable, say an s3 bucket, and wget it for our scripts from there.

```
unzip ./graphdb-free-8.10.1.zip
```
Create a graph definition file, save as `def.ttl`
```
#
# Configuration template for an GraphDB-Free repository
#
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#>.
@prefix rep: <http://www.openrdf.org/config/repository#>.
@prefix sr: <http://www.openrdf.org/config/repository/sail#>.
@prefix sail: <http://www.openrdf.org/config/sail#>.
@prefix owlim: <http://www.ontotext.com/trree/owlim#>.

[] a rep:Repository ;
    rep:repositoryID "repo-test-1" ;
    rdfs:label "Repo test 1" ;
    rep:repositoryImpl [
        rep:repositoryType "graphdb:FreeSailRepository" ;
        sr:sailImpl [
            sail:sailType "graphdb:FreeSail" ;

                        # ruleset to use
                        #owlim:ruleset "rdfsplus-optimized" ; #choose this for rdfs inferencing
                        owlim:ruleset "empty" ;
                        # disable context index(because my data do not uses contexts)
                        owlim:enable-context-index "false" ;

                        # indexes to speed up the read queries
                        owlim:enablePredicateList "true" ;
                        owlim:enable-literal-index "true" ;
                        owlim:in-memory-literal-properties "true" ;
        ]
    ] .
```
Save as def.ttl

Modify `./graphdb-free-8.10.1/conf/graphdb.properties`.

Put graphdb.home.data, graphdb.home.logs and graphdb.home.work in a suitable high speed high-availability persistent volume.

Leave other options like graphdb.home and graphdb.home.conf as default.

```
# GraphDB data directory. Defines the directory for repository data.
# This directory must be writable by the GraphDB process (or Tomcat/Jetty if running as a war file).
# The default is ${graphdb.home}/data.
#
graphdb.home.data = /mnt/graphdb/data
#
#
# GraphDB logs directory. Defines the directory for the log files.
# The default is ${graphdb.home}/logs if running in standalone mode,
# or a dedicated directory under Tomcat/Jetty's log directory.
# 
graphdb.home.logs = /mnt/graphdb/logs
#
#
# GraphDB work directory. Used for non-user-editable configuration.
# This directory must be writable by the GraphDB process (or Tomcat/Jetty if running as a war file).
# The default is ${graphdb.home}/work.
#
graphdb.home.work = /mnt/graphdb/work
```
create the work dir as configured above, and enter it:
```
mkdir -p /mnt/graphdb/work
cd /mnt/graphdb/work
```


## Run the graph build!
Ensure there is a Java Runtime environment installed on the machine. If you install the GraphDB Debian package, it puts its own Java Runtime in /opt/GraphDBFree/runtime. Ensure JAVA_HOME is set to whichever you want to use.
```
cd /mnt/graphdb/work
JAVA_HOME=/opt/GraphDBFree/runtime /home/ubuntu/graphdb-free-8.10.1/bin/loadrdf -f -m parallel -c /path/to/def.ttl ../asgs2016.tar.gz $GRAPHDBSOURCE
```

This will take 2-3 hours.

After its done, run it with:
```
cd /mnt/graphdb/work
JAVA_HOME=/opt/GraphDBFree/runtime /home/ubuntu/graphdb-free-8.10.1/bin/graphdb
```
Tune ram usage with java parameters:

Eg, on a VM with 16GB ram, tell Java to use 10GB for GraphDB:
```
/home/ubuntu/graphdb-free-8.10.1/bin/graphdb -Xms10g -Xmx10g
```

## Open the website:
Go to http://localhost:7200/

Check that number of triples, etc seems right.

## Do the manual inferencing:
(if owl-rl or rdfsplus inferencing was not turned on in the def file)

https://github.com/CSIRO-enviro-informatics/loci-cache-scripts/wiki/Manual-Inferencing
