# MicroTik Syslog

Basic parser for MicroTik firewall logs using the integrated pattern:

```
input {
  udp {
    host => 0.0.0.0
    port => 1514
    type => "mikrotik"
  }
}

filter {

  if [type] == "mikrotik" {
    grok  {
	   match => "%{MIKROTIKFWALL}"
           add_tags	 => "microtik"
    	   add_field => { "parsed" => "true" }
    }
  }
}


output {
  if [parsed] == "true" { 
      elasticsearch {
            host => 127.0.0.1
            port => 9200
            bulk_limit => 1000
            bulk_timeout => 100
            index_prefix => microtik
            data_type => firewall
            basic_auth_user => admin
            basic_auth_password => password
      }

  } else {
     # Debug Unparsed
     stdout {}
  }

}
```



### ES Mapping
```
{
  "template" : "microtik*",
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
	    "match_pattern": "regex",
            "match" : "srcip|dstip"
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