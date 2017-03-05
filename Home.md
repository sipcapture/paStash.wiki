paStash
====

<img src="http://i.imgur.com/wYjsCqz.png"/>

What is it ?
---

It's a [NodeJS](http://nodejs.org) fork of [node-logstash](https://raw.github.com/bpaquet/node-logstash) with extensions specialized for the HEPIC stack.


What to do with paStash ?
---

paStash is a tool to manage spaghetti I/O with input, processors and output modules for all seasons and protocols.

* lower memory footprint
* lower cpu footprint
* faster startup delay

Moreover it's written in NodeJS, which is a perfect language for programs with many IO.

paStash and node-logstash are compatible with logstash. You can replace a node-logstash node by a paStash one. The data are formatted in the same way to be compatible with logstash UIs.
