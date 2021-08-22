# Clickhouse Logs

The following recipe will parse the default `clickhouse-server.log` multi-line format and output `loki` formatted logs

### Setup
Install paStash and any required plugin:
```
# npm install -g @pastash/pastash @pastash/output_loki
```

### Recipe
Deploy your recipe and start parsing logs:
```
input {
  file {
    path => "/var/log/clickhouse-server/clickhouse-server.log"
  }
}

filter {
  multiline {
    start_line_regex => /^\d{4}.\d{2}.\d{2}/
  }
  regex {
    regex => /(\d{4}[.]\d{2}[.]\d{2}[ ]\d{2}[:]\d{2}[:]\d{2}\.\d{1,6}) \[ (\d.*) \] \{(.*)\} \<(.*)\>/
    fields => ['@timestamp',pid,uuid,level]
    regex_flags => m
  }
}

output {
  loki {
    basic_auth_password => "some_very_secure_password_hash_here"
    basic_auth_user => "1234"
    host => "logs-us-west1.grafana.net"
    port => 80
    path => "/api/prom/push"
  }
}

```