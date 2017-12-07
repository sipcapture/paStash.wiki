## CDR Correlation

In this example, we'll correlate CSV CDRs to SIP Sessions in HOMER using:

* File Input
* CSV Filter
* Mustache Filter
* HEP Output

By default, only newlines will be processed. For additional options, consults the documentation.


### Recipe
```
input {
  file {
    path => '/path/to/Master.csv'
  }
}

filter {
  csv {
    headers => ['ID', 'caller_id_name', 'caller_id_number', 'destination_number', 'context', 'start_stamp', 'answer_stamp', 'end_stamp', 'durration', 'billsec', 'hangup_cause', 'uuid', 'bleg_uuid', 'accountcode', 'read_codec', 'write_codec', 'sip_call_id', 'lcr_carrier', 'lcr_rate', 'hangup_cause_q850', 'proto_specific_hangup_cause', 'userfield', 'st_src_ip', 'network_address', 'progressusec', 'progress_mediausec', 'channel_name', 'cust_field1', 'cust_field2', 'cust_field3', 'cust_field4', 'cust_field5', 'st_mg_name', 'direction', 'provider_code', 'sip_Privacy', 'originating_leg_uuid', 'sip_hangup_disposition', 'recording_name', 'last_bridge_proto_specific_hangup_cause', 'call_uuid', 'sip_h_X_StUUID', 'dialed_number', 'privacy_hide_number', 'privacy_hide_name', 'lcr_key', 'call_type', 'cdr_version_flag', 'inb_leg_client_code', 'out_leg_client_code', 'bill_call_type', 'client_dialed_number', 'system_dialed_number']
  }
  compute_field {
    field => correlation_id
    value => "#{SessionID}"
  }
  mustache {
    template => 'CDR: {{direction}} {{caller_id_number}} -> {{destination_number}}: {{lcr_carrier}} {{lcr_rate}}'
    target_field => 'payload'
  }
}

output {
  hep {
    host => 127.0.0.1
    port => 9060
    hep_id => 2022
    hep_type => 100
  }
}

```


