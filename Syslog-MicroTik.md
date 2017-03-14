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