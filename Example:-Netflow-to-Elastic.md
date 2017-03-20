
```
input {
  netflowv9 {
    port => 1234
  }
}

filter {
    json_fields {}
}

output {
  elasticsearch {
    host => 127.0.0.1
    port => 9200
    bulk_limit => 1000
    bulk_timeout => 100
    index_prefix => netflow
    data_type => netflow
  }
}
r
```


### ES Mapping
```
{
  "template" : "netflow*",
  "settings" : {
    "index.refresh_interval" : "15s",
    "number_of_shards" : 1,
    "number_of_replicas" : 0
  },
  "mappings" : {
    "_default_" : {
       "_all" : {"enabled" : true, "omit_norms" : true},
       "dynamic_templates" : [ 
       {
          "geo_fields" : {
            "mapping": {
              "type": "geo_point"
            },
            "match" : "*_lonlat"
          }
       }, {
          "ip_fields" : {
            "mapping" : {
              "type" : "ip"
            },
            "match" : "ipv4_*"
          }
       }, {
          "date_fields" : {
            "mapping" : {
              "type" : "date"
            },
            "match" : "*_switched"
          }
        }, {
          "string_fields" : {
               "match" : "*",
               "match_mapping_type" : "string",
               "mapping" : {
                 "type" : "string", "index" : "analyzed", "omit_norms" : true,
                   "fields" : {
                     "raw" : {"type": "string", "index" : "not_analyzed", "ignore_above" : 256}
                   }
               }
             }
       } ],       
	 "properties" : {
		 "@version": { "type": "string", "index": "not_analyzed" }
       }
    }
  }
}
```