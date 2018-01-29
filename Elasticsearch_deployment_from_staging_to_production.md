### Elasticsearch servers
* Staging server (stretch.crbs.ucsd.edu)
* Production server (cil-es.crbs.ucsd.edu or flex.crbs.ucsd.edu)

### Migration from the staging to production
1. Create a snapshot for all indexes on the staging server (stretch.crbs.ucsd.edu)
```
curl -XPUT http://stretch.crbs.ucsd.edu:9200/_snapshot/cil_backup-10-27-2017/snapshot_4?wait_for_completion=true

```
##### View all snapshots
```
http://stretch.crbs.ucsd.edu:9200/_snapshot/cil_backup-10-27-2017/_all
```

2. Create the same repository in production (cil-es.crbs.ucsd.edu or flex.crbs.ucsd.edu)
```
curl -XPUT http://cil-es.crbs.ucsd.edu:9200/_snapshot/cil_backup-10-27-2017 -d '
{
   "type": "fs",
   "settings": {
       "compress" : true,
       "location": "/var/elasticsearch_backup/cil_backup-10-27-2017"
   }
}'
```
3. Create a tar file for the repo, cil_backup-10-27-2017 on staging (stretch)
```
cd /var/elasticsearch_backup
tar -cvf cil_backup-10-27-2017.tar cil_backup-10-27-2017
```

4. Drop the tar file, cil_backup-10-27-2017.tar to the production (cil-es)
```
mkdir /var/elasticsearch_backup/stretch_backup
cd /var/elasticsearch_backup/stretch_backup
tar xvf cil_backup-10-27-2017.tar
mv /var/elasticsearch_backup/stretch_backup/cil_backup-10-27-2017/* /var/elasticsearch_backup/cil_backup-10-27-2017
```
5. close all indexes
```
curl -XPOST http://cil-es.crbs.ucsd.edu:9200/category/_close
curl -XPOST http://cil-es.crbs.ucsd.edu:9200/ccdbv8/_close
curl -XPOST http://cil-es.crbs.ucsd.edu:9200/ontology_expansion/_close
curl -XPOST http://cil-es.crbs.ucsd.edu:9200/ontology/_close
curl -XPOST http://cil-es.crbs.ucsd.edu:9200/ontology2/_close
```

6. Restore the snapshot
```
curl -XPOST http://cil-es.crbs.ucsd.edu:9200/_snapshot/cil_backup-10-27-2017/snapshot_7/_restore?wait_for_completion=true

```

7. Open all indexes
```
curl -XPOST http://cil-es.crbs.ucsd.edu:9200/category/_open
curl -XPOST http://cil-es.crbs.ucsd.edu:9200/ccdbv8/_open
curl -XPOST http://cil-es.crbs.ucsd.edu:9200/ontology_expansion/_open
curl -XPOST http://cil-es.crbs.ucsd.edu:9200/ontology/_open
curl -XPOST http://cil-es.crbs.ucsd.edu:9200/ontology2/_open
```

8. Basic verification

http://cil-es.crbs.ucsd.edu:9200/ccdbv8/data/CCDB_48720

http://cil-es.crbs.ucsd.edu:9200/ccdbv8/data/CIL_2