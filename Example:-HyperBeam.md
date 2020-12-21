<img src="https://hypercore-protocol.org/images/hypercore-protocol.png" width=200>

### Decentralized paStash with HyperBeam
[Hyperbeam](https://github.com/mafintosh/hyperbeam) is a 1-1 end-to-end encrypted internet pipe powered by [Hyperswarm](https://github.com/hyperswarm/hyperswarm) and Noise.

In this decentralized tracing example, we'll use **Hyperbeam** for two **paStash** instances to discover each other using the HyperSwarm DHT to securely connect and exchange data via our peer-to-peer encrypted bidirectional pipe.

_Bonus: The secure pipe can handle anything paStash can handle!_  :lock:

#### :wrench: Install
Install pastash and the required plugin on two separate systems:
```
npm install -g @pastash/pastash @pastash/input_hyperbeam @pastash/output_hyperbeam
```
#### :round_pushpin: Example
Create a recipe on the sender and receiver, sharing the same hyper key.

##### :loudspeaker: Sender
```
input {
  stdin {}
}

output {
  hyperbeam {
    path => supersecretkeyword
  }
}
```
```
pastash --config_file=/tmp/sender.conf
```

##### :radio: Receiver
```
input {
  hyperbeam {
    path => supersecretkeyword
  }
}

output {
  stdout {}
}
```
```
pastash --config_file=/tmp/receiver.conf
```
##### :bell: Try it! 
Type something in the sender console and you should see corresponding events on the receiver. Et Voila'!

Next: use it to create a decentralized, p2p log and event distribution with a simple key exchange 🚀 


--------------