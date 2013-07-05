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