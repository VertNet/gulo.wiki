dev:webapp tuco$ git checkout feature/index
dev:webapp tuco$ git pull
dev:webapp tuco$ vi appengine_config.py
  changeL40 to set index namespace (index-2014-02-05a)
dev:webapp tuco$ cd tools
dev:tools tuco$ node r.js -o build.js

Optimizing (standard.keepLines) CSS file: /Users/tuco/Projects/VertNet/webapp/www-built/css/bootstrap-glyphicons.css
Optimizing (standard.keepLines) CSS file: /Users/tuco/Projects/VertNet/webapp/www-built/css/docs.css
Optimizing (standard.keepLines) CSS file: /Users/tuco/Projects/VertNet/webapp/www-built/css/vertnet.css

Tracing dependencies for: main
Uglifying file: /Users/tuco/Projects/VertNet/webapp/www-built/js/app/app.js
...
js/app/router.js
js/app/app.js
js/main.js

dev:tools tuco$ cd ..
dev:webapp tuco$ appcfg.py update -V tuco .
11:44 AM Application: vertnet-portal; version: tuco (was: dev)
11:44 AM Host: appengine.google.com
****************************************************************
There is a new release of the SDK available.
-----------
Latest SDK:
api_versions: ['1']
release: 1.8.9
supported_api_versions:
  go:
    api_versions: [go1]
  python:
    api_versions: ['1']
  python27:
    api_versions: ['1']
timestamp: 1386206330

-----------
Your SDK:
api_versions: ['1']
release: 1.8.8
supported_api_versions:
  go:
    api_versions: [go1]
  python:
    api_versions: ['1']
  python27:
    api_versions: ['1']
timestamp: 1383722570

-----------
Please visit https://developers.google.com/appengine/downloads
for the latest SDK
****************************************************************
11:44 AM 
Starting update of app: vertnet-portal, version: tuco
11:44 AM Getting current resource limits.
Email: gtuco.btuco
Password for gtuco.btuco: 
11:46 AM Scanning files on local disk.
Could not guess mimetype for www/img/Classes.url.  Using application/octet-stream.
Could not guess mimetype for www/img/Collections.url.  Using application/octet-stream.
Could not guess mimetype for www/img/Institutions.url.  Using application/octet-stream.
Could not guess mimetype for www/img/Species.url.  Using application/octet-stream.
Could not guess mimetype for www/img/WorldCountries.url.  Using application/octet-stream.
Could not guess mimetype for www/fonts/glyphiconshalflings-regular.ttf.  Using application/octet-stream.
Could not guess mimetype for www/fonts/glyphiconshalflings-regular.woff.  Using application/octet-stream.
Could not guess mimetype for www/fonts/glyphiconshalflings-regular.woff.  Using application/octet-stream.
Could not guess mimetype for www/img/WorldCountries.url.  Using application/octet-stream.
Could not guess mimetype for www/fonts/glyphiconshalflings-regular.ttf.  Using application/octet-stream.
Could not guess mimetype for www/img/Collections.url.  Using application/octet-stream.
Could not guess mimetype for www/img/Institutions.url.  Using application/octet-stream.
Could not guess mimetype for www/img/Species.url.  Using application/octet-stream.
Could not guess mimetype for www/img/Classes.url.  Using application/octet-stream.
11:46 AM Cloning 94 static files.
11:46 AM Cloning 371 application files.
11:46 AM Uploading 1 files and blobs.
11:46 AM Uploaded 1 files and blobs
11:46 AM Compilation starting.
11:47 AM Compilation completed.
11:47 AM Starting deployment.
11:47 AM Checking if deployment succeeded.
11:47 AM Deployment successful.
11:47 AM Checking if updated app version is serving.
11:47 AM Completed update of app: vertnet-portal, version: tuco
11:47 AM Uploading index definitions.
11:48 AM Uploading task queue entries.

Then, in a browser:
http://tuco.vertnet-portal.appspot.com/mr/indexall?path=vertnet-harvesting/data/2014-01-19/ccber_mammals-3aff741f-67a1-48af-933f-fbc53492dcf7*

Note index on ccber did not work because CCBER was not in the CartoDB resource table. So, tried WNMU

http://tuco.vertnet-portal.appspot.com/mr/indexall?path=vertnet-harvesting/data/2014-01-19/wnmu_mamm-1bdebb69-9f92-4058-8dba-2088ee345001*

And index appears: 
http://goo.gl/Mz0ukm

Added another from resource table:
http://tuco.vertnet-portal.appspot.com/mr/indexall?path=vertnet-harvesting/data/2014-01-19/isu_mammals-419cccd5-7a06-405b-95d9-f8c47bcf0f30*

And resource appears:
http://goo.gl/HQJJoh


===========
Syncing resource_staging to resource
Start up ec2 instance, because gulo has exceptions locally.
dev:webapp tuco$ ec2-run-instances ami-5cebac35 -n 1 -k vn2013-12-17 --instance-type m3.xlarge -O $AWS_ACCESS_KEY -W $AWS_SECRET_KEY
RESERVATION	r-6c11ac42	853533315769	default
INSTANCE	i-e56808cb	ami-5cebac35			pending	vn2013-12-17	0		m3.xlarge	2014-02-05T16:18:14+0000	us-east-1c	aki-88aa75e1			monitoring-disabled					ebs		paravirtual	xen		sg-a68c7dcd	default	false	

Log in to ec2 instance:
dev:webapp tuco$ ssh -i ~/.ssh/vn2013-12-17.pem ubuntu@ec2-54-242-191-119.compute-1.amazonaws.com

Bootstrap ec2 instance to ready the environment:
ubuntu@ip-10-149-5-97:~$ curl -O https://raw.github.com/VertNet/gulo/develop/dev/bootstrap.sh
ubuntu@ip-10-149-5-97:~$ chmod a+x bootstrap.sh
ubuntu@ip-10-149-5-97:~$ ./bootstrap.sh

Get:1 http://us-east-1.ec2.archive.ubuntu.com precise Release.gpg [198 B]
Get:2 http://us-east-1.ec2.archive.ubuntu.com precise-updates Release.gpg [198 B]      
Hit http://us-east-1.ec2.archive.ubuntu.com precise Release                 
Get:3 http://security.ubuntu.com precise-security Release.gpg [198 B]
...
Processing triggers for python-support ...
Generating public/private rsa key pair.
open /home/hadoop/.ssh/id_rsa failed: No such file or directory.
Saving the key failed: /home/hadoop/.ssh/id_rsa.
chmod: cannot access `/home/hadoop/.ssh/id_rsa': No such file or directory
./bootstrap.sh: line 17: /home/hadoop/.ssh/known_hosts: No such file or directory
./bootstrap.sh: line 21: /home/hadoop/.bashrc: No such file or directory
./bootstrap.sh: line 24: /home/hadoop/.bashrc: No such file or directory
./bootstrap.sh: line 27: /home/hadoop/.bashrc: No such file or directory
./bootstrap.sh: line 28: /home/hadoop/.bashrc: No such file or directory
./bootstrap.sh: line 30: /home/hadoop/.bashrc: No such file or directory

ubuntu@ip-10-149-5-97:~$ cd gulo
ubuntu@ip-10-149-5-97:~/gulo$ git checkout develop
Already on 'develop'
Your branch is ahead of 'origin/develop' by 21 commits.
ubuntu@ip-10-149-5-97:~/gulo$ git pull origin
remote: Counting objects: 131, done.
remote: Compressing objects: 100% (64/64), done.
remote: Total 131 (delta 49), reused 122 (delta 45)
Receiving objects: 100% (131/131), 27.94 KiB, done.
Resolving deltas: 100% (49/49), done.
From git://github.com/VertNet/gulo
   c7b3a3e..7c93cf9  develop    -> origin/develop
 * [new branch]      feature/harvest-update -> origin/feature/harvest-update
Updating 74a3e93..7c93cf9
Fast-forward
 .gitignore                        |    2 +
 project.clj                       |    4 +-
 {dev => resources}/send_to_gcs.py |    9 ++-
 src/clj/gulo/fields.clj           |    2 +-
 src/clj/gulo/harvest.clj          |  143 +++++++++++++++++++------------------
 src/clj/gulo/util.clj             |   54 +-------------
 test/gulo/harvest_test.clj        |   37 +++++++---
 test/gulo/util_test.clj           |   34 +--------
 8 files changed, 116 insertions(+), 169 deletions(-)
 rename {dev => resources}/send_to_gcs.py (97%)

ubuntu@ip-10-149-5-97:~/gulo$ lein repl
SLF4J: Failed to load class "org.slf4j.impl.StaticLoggerBinder".
SLF4J: Defaulting to no-operation (NOP) logger implementation
SLF4J: See http://www.slf4j.org/codes.html#StaticLoggerBinder for further details.
nil

user=> (in-ns 'gulo.harvest)
#<Namespace gulo.harvest>

gulo.harvest=> (sync-resource-table)
java.io.IOException: Server returned HTTP response code: 400 for URL: https://vertnet.cartodb.com/api/v1/sql/
	at sun.net.www.protocol.http.HttpURLConnection.getInputStream(HttpURLConnection.java:1625)
	at sun.net.www.protocol.https.HttpsURLConnectionImpl.getInputStream(HttpsURLConnectionImpl.java:254)
	at com.cartodb.impl.ApiKeyCartoDBClient.executeQuery(ApiKeyCartoDBClient.java:106)
	at cartodb.core$apikey_execute.doInvoke(core.clj:25)
	at clojure.lang.RestFn.invoke(RestFn.java:445)
	at cartodb.core$query.doInvoke(core.clj:47)
	at clojure.lang.RestFn.invoke(RestFn.java:464)
	at gulo.harvest$sync_resource_table.invoke(harvest.clj:204)
	at gulo.harvest$eval1543.invoke(NO_SOURCE_FILE:1)
	at clojure.lang.Compiler.eval(Compiler.java:6511)
	at clojure.lang.Compiler.eval(Compiler.java:6477)
	at clojure.core$eval.invoke(core.clj:2797)
	at clojure.main$repl$read_eval_print__6405.invoke(main.clj:245)
	at clojure.main$repl$fn__6410.invoke(main.clj:266)
	at clojure.main$repl.doInvoke(main.clj:266)
	at clojure.lang.RestFn.invoke(RestFn.java:1096)
	at clojure.tools.nrepl.middleware.interruptible_eval$evaluate$fn__821.invoke(interruptible_eval.clj:56)
	at clojure.lang.AFn.applyToHelper(AFn.java:159)
	at clojure.lang.AFn.applyTo(AFn.java:151)
	at clojure.core$apply.invoke(core.clj:601)
	at clojure.core$with_bindings_STAR_.doInvoke(core.clj:1771)
	at clojure.lang.RestFn.invoke(RestFn.java:425)
	at clojure.tools.nrepl.middleware.interruptible_eval$evaluate.invoke(interruptible_eval.clj:41)
	at clojure.tools.nrepl.middleware.interruptible_eval$interruptible_eval$fn__862$fn__864.invoke(interruptible_eval.clj:171)
	at clojure.core$comp$fn__4034.invoke(core.clj:2278)
	at clojure.tools.nrepl.middleware.interruptible_eval$run_next$fn__855.invoke(interruptible_eval.clj:138)
	at clojure.lang.AFn.run(AFn.java:24)
	at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1145)
	at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:615)
	at java.lang.Thread.run(Thread.java:722)

CartoDBException Could not execute DELETE+FROM+resource on CartoDB :   com.cartodb.impl.ApiKeyCartoDBClient.executeQuery (ApiKeyCartoDBClient.java:118)

CartoDB was to blame. That was rectified.

Stopped all of that. Mounted a 120GB volume.
Set ipt to false for all ROM and DanBIF aves_tanza in resource_staging. ROM IPT not responding.

ubuntu@ip-10-149-5-97:~/gulo$ sudo mkfs -t ext3 /dev/xvdf
ubuntu@ip-10-149-5-97:~/gulo$ sudo mount /dev/xvdf /mnt/beast
ubuntu@ip-10-149-5-97:~/gulo$ sudo chown ubuntu:ubuntu /mnt/beast

ubuntu@ip-10-149-5-97:~/gulo$ lein repl
user=> (use 'gulo.harvest)
user=> (in-ns 'gulo.harvest)
gulo.harvest=> (sync-resource-table)
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=mvz_egg"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=uam_fish"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=dmns_bird"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=uta_herps"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=sbmnh_verts"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=ttrs_birds"
"Syncing: http://ipt.calacademy.org:8080/ipt/resource.do?r=herp"
"Syncing: http://specify.thomasmore.edu:8080/ipt/resource.do?r=cmc_ornithology_grc"
"Syncing: http://ipt.flmnh.ufl.edu:8080/ipt/resource.do?r=mammals"
"Syncing: http://ipt.flmnh.ufl.edu:8080/ipt/resource.do?r=herpetology"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=ummz_birds"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=kstc_schmidt_birds"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=mvz_bird"
"Syncing: http://ipt.nhm.ku.edu/ipt/resource.do?r=kubi_herps"
"Syncing: http://ipt.nhm.ku.edu/ipt/resource.do?r=kubi_mammals"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=hsu_wildlife_birds"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=hsu_wildlife_eggs_nests"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=isu_birds"
"Syncing: http://ipt.nhm.ku.edu/ipt/resource.do?r=kubi_ornithology"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=wfvz_birds"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=hsu_wildlife_mammals"
"Syncing: http://ipt.nhm.ku.edu/ipt/resource.do?r=kubi_ornithology_tissue"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=tcwc_verts"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=isu_mammals"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=utep_verts"
"Syncing: http://ipt.flmnh.ufl.edu:8080/ipt/resource.do?r=ichthyology"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=dmnh_birds"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=mpm_herps"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=nmmnh_mammals"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=nysm_mammals"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=uafmc_fish"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=unr_herps"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=ttrs_mammals"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=umzc_vertebrates"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=smns_herps"
"Syncing: http://fmipt.fieldmuseum.org:8080/ipt/resource.do?r=fm_birds"
"Syncing: http://fmipt.fieldmuseum.org:8080/ipt/resource.do?r=fmnh_fishes"
"Syncing: http://fmipt.fieldmuseum.org:8080/ipt/resource.do?r=fmnh_herps"
"Syncing: http://fmipt.fieldmuseum.org:8080/ipt/resource.do?r=fmnh_mammals"
"Syncing: http://ipt.calacademy.org:8080/ipt/resource.do?r=ich"
"Syncing: http://ipt.calacademy.org:8080/ipt/resource.do?r=mam"
"Syncing: http://ipt.calacademy.org:8080/ipt/resource.do?r=orn"
"Syncing: http://ipt.nhm.ku.edu/ipt/resource.do?r=kubi_ichthyology"
"Syncing: http://ipt.nhm.ku.edu/ipt/resource.do?r=kubi_ichthyology_tissue"
"Syncing: http://specify.thomasmore.edu:8080/ipt/resource.do?r=cmc_herpetology_vouchers"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=mvz_mammal"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=ubc_bbm_ctc_birds"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=crcm_verts"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=lacm_verts"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=uafmc_mammals"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=mvz_hild"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=mvz_herp"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=mvzobs_mammal"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=mvzobs_herp"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=mvzobs_bird"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=uam_herp"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=uamobs_mamm"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=mlz_bird"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=mlz_mamm"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=uwbm_herp"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=ummz_mammals"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=uwymv_herp"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=uwymv_mamm"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=uwymv_bird"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=uam_mamm"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=uam_bird"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=wnmu_fish"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=wnmu_mamm"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=wnmu_bird"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=dmns_mamm"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=msb_mamm"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=gsu_herps"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=perot_verts"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=uam_es"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=msbobs_mamm"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=cumv_amph"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=cumv_bird"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=cumv_fish"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=cumv_mamm"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=cumv_rept"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=msb_bird"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=kstc_schmidt_mammals"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=cm_birds"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=cm_herps"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=ubc_bbm_ctc_herps"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=ubc_bbm_ctc_mammals"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=ucmp_vertpaleo"
"Syncing: http://digir.mcz.harvard.edu/ipt/resource.do?r=mcz_subset_for_vertnet"
"Syncing: http://pontos.fwl.oregonstate.edu:8080/ipt/resource.do?r=oregonstate_fish"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=psm_verts"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=cuml_sound_film"
"Syncing: http://danbif.au.dk/ipt/resource.do?r=ds21"
"Syncing: http://danbif.au.dk/ipt/resource.do?r=ds28"
"Syncing: http://danbif.au.dk/ipt/resource.do?r=ds10"
"Syncing: http://danbif.au.dk/ipt/resource.do?r=ds30"
"Syncing: http://danbif.au.dk/ipt/resource.do?r=ds12"
"Syncing: http://danbif.au.dk/ipt/resource.do?r=amphibians"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=usac_mammals"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=lsumz_mammals"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=amnh_birds"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=amnh_mammals"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=ccber_mammals"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=ccber_birds"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=ccber_herps"
"Syncing: http://snomnhipt.cloudapp.net:8080/ipt/resource.do?r=tissue"
"Syncing: http://snomnhipt.cloudapp.net:8080/ipt/resource.do?r=herps"
"Syncing: http://snomnhipt.cloudapp.net:8080/ipt/resource.do?r=mammals"
"Syncing: http://snomnhipt.cloudapp.net:8080/ipt/resource.do?r=birds"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=ummz_herps"
"Syncing: http://snomnhipt.cloudapp.net:8080/ipt/resource.do?r=fish"
"Syncing: http://hymfiles.biosci.ohio-state.edu:8080/ipt/resource.do?r=osum-fish"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=tnhc_herps"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=tnhc_fish"
"Syncing: http://hymfiles.biosci.ohio-state.edu:8080/ipt/resource.do?r=osum-mammals"
"Syncing: http://hymfiles.biosci.ohio-state.edu:8080/ipt/resource.do?r=osum-reptiles"
"Syncing: http://hymfiles.biosci.ohio-state.edu:8080/ipt/resource.do?r=osum-amphibians"
"Syncing: http://ipt.vertnet.org:8080/iptstrays/resource.do?r=tubri_fish"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=ucm_mammals"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=ucm_fish"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=ucm_birds"
"Syncing: http://ipt.vertnet.org:8080/ipt/resource.do?r=ucm_herps"

gulo.harvest=> (harvest-all "/mnt/beast")
"Harvesting 120 resources"
"Downloading records from http://ipt.vertnet.org:8080/ipt/resource.do?r=mvz_egg"
"14521 records found"
"Writing to /mnt/beast/2014-02-06/mvz_egg-b3b4cc61-e521-4409-8452-20814452f65a/mvz_egg-b3b4cc61-e521-4409-8452-20814452f65a.csv"
"Done harvesting mvz_egg"
"Copying /mnt/beast/2014-02-06/mvz_egg-b3b4cc61-e521-4409-8452-20814452f65a to gs://vertnet-harvesting/data/2014-02-06/"
"Downloading records from http://ipt.vertnet.org:8080/ipt/resource.do?r=uam_fish"
"5681 records found"
"Writing to /mnt/beast/2014-02-06/uam_fish-94014953-bdc5-4ef5-9211-9c1d3c50402d/uam_fish-94014953-bdc5-4ef5-9211-9c1d3c50402d.csv"
"Done harvesting uam_fish"
"Copying /mnt/beast/2014-02-06/uam_fish-94014953-bdc5-4ef5-9211-9c1d3c50402d to gs://vertnet-harvesting/data/2014-02-06/"
"Downloading records from http://ipt.vertnet.org:8080/ipt/resource.do?r=dmns_bird"
"42658 records found"
"Writing to /mnt/beast/2014-02-06/dmns_bird-cabf9423-9925-4f61-9de5-4fed8acfb6c8/dmns_bird-cabf9423-9925-4f61-9de5-4fed8acfb6c8.csv"
...
