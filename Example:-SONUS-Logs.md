## SONUS Logs
This example recipe will (attempt) conversion of Sonus SBC logs back into SIP HEP types, shipped to a HEP Capture Server, for use cases where encrypted communication is unavailable off-the-wire.

### Dependencies
paStash needs the following additional modules installed before execution:
```
# git clone https://github.com/sipcapture/paStash
# cd paStash/
# npm install
# npm install oniguruma
```

## Recipe
```
input {
  file {
    path => "/var/log/sonus/webui.log"
    #    start_index => 0
  }
}

filter {
  multiline {
    start_line_regex => /^\[\d{4}-\d{2}-\d{2}/
  }
  grok {
    match => '(?m)\[%{TIMESTAMP_ISO8601:timestamp}\] %{WORD:pid} %{WORD:seq} \n%{GREEDYDATA:payload}'
  }
  regex {
    regex => /From:.*\@(.*)\:(\d+)/
    fields => [srcIp,srcPort]
  }
  regex {
    regex => /To:.*\@(.*)\:(\d+)/
    fields => [dstIp,dstPort]
  }
  regex {
    regex => /Call-I.*: (.*)/
    fields => [correlation_id]
  }
}

output {
  if [tags] != "_grokparsefailure" {
        hep {
          host => '127.0.0.1'
          port => 9063
          hep_id => 2222
          hep_type => 1
        }
  }
}
```