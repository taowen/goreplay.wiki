# Motrix

A set of tools to dump and control the network traffic, for stabilizing and refactoring any unknown legacy system 

# Plan

motrix provide three kinds of methods to dump and control:
 
* dump: use tcpdump. focus on extracting exchanges from pcap file 
* syscall: in-process syscall observation/interception. can do whatever the proxy can do, plus the session context.
* proxy: man in middle, to control what is in and what is out.

There are three main usages, in order of implementation complexity (easy to hard)

* observability story
* traffic replay story
* test in production story

# Observability Story

Purpose: understand the service behavior and business transaction processing process without code modification

* TODO: use syscall or tcpdump to produce traces/metrics

# Traffic Replay Story

Purpose: make developer working on single component code/debug faster
 
* use tcpdump to generate cap file
* extract exchanges (request/response pairs) from cap, using the fact response come after request
* if protocol is complex enough (oneway/pipeline/multiplex), exchanges will be extracted using tshark with manually specified protocol
* replay the request offline by sending the request again via tcp (http/thrift) to a local running process/port (setting up the process/port is out of scope)
* 3rd calls intercepted by transparent proxy (iptables DNAT, so we do not need to change config file)
* request read by proxy will wait 100ms to make sure it is complete (so we do not need to decode the request)
* match the most similar request from extracted exchanges using some edit-distance metric
* if replay fails, there should be a easy way to tell what happened, including in-program stack info from debugger (given the debugger is already turned on)
* human should be able to manually specify and edit the response

# Test in Production Story
 
Purpose: to prove the modified component can be integrated into the whole system without problem
 
* TODO: use syscall to control traffic path, use proxy to mock the storage (redis/mysql)
 
# Experiment

* experiment syscall approach. correlate rpc calls to one session without code modification