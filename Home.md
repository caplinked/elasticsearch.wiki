Welcome to the elasticsearch wiki!

# Useful Commands

create a backup- this uses the aws-cloud plugin i've had trouble with.  not entirely recommended:

`
curl -XPUT 'http://localhost:9200/_snapshot/backup1' -d '{`
    `"type": "s3",`
    `"settings": {`
        `"bucket": "caplinked-elasticsearch-backups",`
        `"region": "us-west"`
    `}`
`}'
`

#Manually rerouting unassigned shards in case of 'red' cluster state

first find list of unassigned shards by looking at cluster state and searching for 'UNASSIGNED'

`curl -XGET http://localhost:9200/_cluster/state?pretty=true `

then you manually have to assign each unassigned shard.

`
curl XPOST -s 'http://localhost:9200/_cluster/reroute?pretty=true' -d '{ "commands" : [ { "allocate" : {`
              `"index" : "INDEX OF SHARD THAT NEEDS TO BE ASSIGNED",`
              `"shard" : SHARD_NUMBER_INTEGER_VALUE , "node" :`
              `"NODE_NAME_TO_ASSIGN_SHARD_TO", "allow_primary" : 1 } `
        `}`
    `]`

`}'
`

#Cluster Health

`curl -XGET http://localhost:9200/_cluster/health`

#Look at data numbers on indexes

`curl localhost:9200/_cat/indices`

`curl localhost:9200/_cat/health`

# Create backups

first create the repository, the user's access key must be provided in the stack json. look at the elasticserach aws-cloud plugin for examples, or the smithers environment's stack settings.


`
curl -XPUT 'http://localhost:9200/_snapshot/cl-es-backups' -d '{
    "type": "s3",
    "settings": {
        "bucket": "caplinked-elasticsearch-backups",
        "region": "us-west-2"
    }
}'
`

then create the actual snapshot, snapshot name must be unique

`
 curl -XPUT 'http://localhost:9200/_snapshot/cl-es-backups/snapshot_2?wait_for_completion=true'
`