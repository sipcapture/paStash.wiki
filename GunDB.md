# GunDB

Gun filter example for read/writing of variables for inline, distributed pairing.

#### Example: Janus Gateway
```
input {
 http {
    host => 127.0.0.1
    port => 8080
 }
}

filter{
 if [type] == 2 {
  gun_write{
    write => true
    field => session_id
    source => event.opaque_id
  }
 }
 if [type] == 32 {
  gun_read{
     target_field => janus
     field => session_id
     source => event.opaque_id
   }
 }
}

output {
 elasticsearch{
   host => 127.0.0.1
   port => 9200
   bulk_limit => 1000
   bulk_timeout => 100
   index_prefix => janus
   data_type => event
   basic_auth_user => janus
   basic_auth_password => parmijanus
 }
}
```