# HEPIC HSP CDR
The [HEPIC](http://hepic.tel) platform can export its metrics and CDRs using the HSP protocol.
The ```hsp``` paStash module implements support for decoding its bencode-style format and fields.

## Recipe
```
input {
  udp {
    host => 127.0.0.1
    port => 88909
  }
}

filter {
  app_hsp {
    default_cc => '31'
    sqlite_db => '/usr/local/hspserver/etc/prefix_data.sqlite'
  }
}

output {
  elasticsearch {
    index_prefix => 'cdr_#{gid}'
    data_type => 'cdr'
    host => localhost
    port => 9200
    bulk_limit => 200
    bulk_timeout => 100
  }
}
```
