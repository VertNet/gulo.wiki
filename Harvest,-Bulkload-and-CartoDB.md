### Good to have installed/configured
* ec2 command line tools: download and install from `http://aws.amazon.com/developertools/351`
* `echo "export AWS_ACCESS_KEY=<vertnet key>" >> ~/.bashrc` - make sure to include the vertnet key
* `echo "export AWS_SECRET_KEY=<vertnet secret key>" >> ~/.bashrc` - make sure to include the secret key

### Launching EC2 instance with VertNet AMI
Assuming you've go the ec2 tools installed, you can launch the harvest/bulkload instance in one go:

`ec2-run-instances ami-8b84f5e2 -n 1 -k vertnet --instance-type m3.xlarge -O $AWS_ACCESS_KEY -W $AWS_SECRET_KEY`

Here's that translated into words:  
  
`ec2-run-instances` - command line tool for launching an instance  
`ami-8b84f5e2` - the harvest/bulkload AMI, all configured and ready to go  
`-n 1` - number of instances  
`-k vertnet` - keypair name - corresponds to the file `vertnet.pem` that you'll need later to log in  
`--instance-type m3.xlarge` - instance type chosen for optimized bulkloading  
`-O $AWS_ACCESS_KEY` - Vernet access key  
`-W $AWS_SECRET_KEY` - Vertnet secret key  

You can also launch it from the EC2 admin console. For any options not specified here, just use the defaults.

### Rebuilding the VertNet AMI

If you want to rebuild the VertNet AMI from scratch, launch a generic Ubuntu 12.0.4 machine:

`ec2-run-instances ami-d0f89fb9 -n 1 -k vertnet --instance-type m3.xlarge -O $AWS_ACCESS_KEY -W $AWS_SECRET_KEY`

The only difference is the AMI id. Once it's running, use the [ec2-bootstrap](https://github.com/VertNet/gulo/blob/develop/dev/bootstrap.sh) script to configure the machine, including installing Java and a few handy utility programs, cloning project files, etc. You must be present for the end of the script so that you can supply the required AWS and CartoDB credentials.

### Harvesting
Once you have your instance running and configured, you need to launch a REPL and kick off harvesting.

**Before you start the harvest, make sure that the folder at `s3n://vnproject/data/staging` exists and is empty. The fastest way to delete anything left in that folder is from the AWS admin console's S3 tab.**

Also, double-check that `/mnt/beast` is owned by `ubuntu`: `sudo chown ubuntu /mnt/beast`

Then open a screen and launch your REPL:
```shell
screen -m
lein repl
```

From the REPL, get `use` the harvest namespace and run `harvest-all`:
```clojure
(use 'gulo.harvest)
(in-ns 'gulo.harvest)

(harvest-all "/mnt/beast" "vnproject" "data/staging")
;; "/mnt/beast" is the local output location
;; "vnproject" is the S3 bucket to move data to
;; "data/staging" is the place you'll be storing the output data
```

For a small number of resources, this will take a few minutes. If you're harvesting everything, just let it run in its screen until it finishes.

### Bulkloading
The easiest thing is just to follow the instructions in [`bulkload.sh`](https://github.com/VertNet/webapp/blob/develop/tools/search/bulkload.sh) in the [`webapp`](https://github.com/VertNet/webapp) project.

### CartoDB 4-table schema

The final element needed for the VertNet Portal is a set of tables in CartoDB. These are produced using the [Teratorn](https://github.com/MapofLife/teratorn) project's [Shred defmain](https://github.com/MapofLife/teratorn/blob/feature/shred-main/src/clj/teratorn/vertnet.clj#L180-L195).

#### Launching cluster
The easiest way to get this running is to use Elastic Mapreduce. First set up a `credentials.json` in a directory of your choosing. I use the `gulo` project directory. From that directory, run this command to launch a cluster with one `4x.xlarge` slave node:

```bash
elastic-mapreduce --create --alive --name dev --availability-zone us-east-1d --ami-version 2.0.5 \
--instance-group master --instance-type m2.4xlarge --instance-count 1 --bid-price 0.75 \
--instance-group core --instance-type m2.4xlarge --instance-count 1 --bid-price 0.75 \
--bootstrap-action s3://elasticmapreduce/bootstrap-actions/configurations/latest/memory-intensive \
--bootstrap-action s3://elasticmapreduce/bootstrap-actions/add-swap \
--args 2048 --bootstrap-action s3://elasticmapreduce/bootstrap-actions/configure-hadoop \
--args "-s,mapred.tasktracker.map.tasks.maximum=30,-s,mapred.tasktracker.reduce.tasks.maximum=24" \
--bootstrap-action s3://vnproject/bootstrap-actions/gulo/bootstrap.sh
```

#### Configuring cluster
The [EMR bootstrap script](https://github.com/VertNet/gulo/blob/develop/dev/bootstrap.sh) creates a few handy shortcuts for handling `lein`, dependencies, etc.

```bash
# Install lein
li

# Clone Gulo
gulo

# Clone Teratorn
teratorn
```

`Gulo` is a dependency, and the easiest way to get it installed is to clone the project and install it on the cluster. You could get it from Clojars, but the project changes pretty quickly and the Clojars version doesn't /get updated very frequently.

```bash
# Install Gulo
cd ~/
cd gulo
```

Now you need to set up credentials for CartoDB and AWS. Run this [bash script](https://gist.github.com/robinkraft/5666682) and have your CartoDB/AWS credentials handy. It adds credentials files to the Gulo project, and configures `s3cmd`.

Ok, so now you can install Gulo:

```bash
cd gulo
lein install
cd ~/
```

That's it for config!

#### Running teratorn

`hadoop jar target/teratorn-0.1.0-SNAPSHOT-standalone.jar teratorn.vertnet.Shred "s3n://vnproject/data/staging/*"`

Boom! Shouldn't take more than 20 minutes for 178k records.

#### Uploading to CartoDB

So now we've got a bunch of textline part files sitting in /tmp

```bash
mkdir /mnt/beast
hadoop fs -copyToLocal /tmp/ /mnt/beast/

# add headers to output csv files
echo "tax_uuid     scientificname     kingdom     phylum     classs     order     family     genus" > /mnt/beast/tax.csv
echo "loc_uuid     lat     lon" > /mnt/beast/loc.csv
echo "taxloc_uuid     tax_uuid     loc_uuid" > /mnt/beast/taxloc.csv

# for the occurrence table, make sure you've got the latest version of the occurrence fields
wget https://raw.github.com/VertNet/webapp/develop/tools/search/header.tsv

# pre-pend uuids
echo "taxloc_uuid	tax_uuid	loc_uuid	occ_uuid" > /mnt/beast/occ.csv

# finalize occ table header
cat header.tsv >> /mnt/beast/occ.csv

# add output data to csv files
table="tax"; cat /mnt/beast/tmp/$table/part-* >> /mnt/beast/$table.csv
table="loc"; cat /tmp/$table/part-* >> /mnt/beast/$table.csv
table="tax-loc"; cat /tmp/$table/part-* >> /mnt/beast/$table.csv
table="occ"; cat /tmp/$table/part-* >> /mnt/beast/$table.csv

# zip things up
cd /mnt/beast
mkdir tables
table="tax"; zip tables/$table.zip $table.csv
table="loc"; zip tables/$table.zip $table.csv
table="tax-loc"; zip tables/$table.zip $table.csv
table="occ"; zip tables/$table.zip $table.csv

# put everything on S3
s3cmd -P put /mnt/beast/tables/*.zip s3://vnproject/tables/
```

S3cmd will print out all the public URLs of the different zip files. Use those to import the files into CartoDB at the CartoDB dashboard. This will change once we start using the JDBC tap, but for now it works fine.