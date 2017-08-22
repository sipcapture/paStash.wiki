## AVAYA Logs
This example recipe will (attempt) conversion of Avaya logs back into SIP HEP types, shipped to a HEP Capture Server, for use cases where encrypted communication is unavailable off-the-wire.

##### Status
* Alpha Stage: testing required

#### Dependencies
paStash needs the optional ```filter_app_avaya``` and ```moment``` modules installed in order to use this recipe.
```
# git clone https://github.com/sipcapture/paStash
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
  app_avaya {}
}

output {
  if [rcinfo] != 'undefined' {
        hep {
          host => '127.0.0.1'
          port => 9060
          hep_id => 2222
          hep_type => 1
        }
  }
}
```

## Usage
```
./bin/pastash --config_file=/path/to/pastash_avaya.conf
```