## AVAYA Logs
This example recipe will (attempt) conversion of Avaya logs back into SIP HEP types, shipped to a HEP Capture Server, for use cases where encrypted communication is unavailable off-the-wire.

##### Status
* Alpha Stage: testing required

#### Dependencies
paStash needs the optional ```filter_app_avaya``` and ```moment``` modules installed in order to use this recipe.
```
# cd paStash/
# npm install
# npm install moment
```

## Recipe
```
input {
  file {
    path => "/var/log/your_avaya_log.log"
    #    start_index => 0
  }
}

filter {
  appavaya {}
}

output {
  if [rcinfo] {
        hep {
          host => '127.0.0.1'
          port => 9063
          hep_id => 2222
          hep_type => 1
        }
  }
}
```