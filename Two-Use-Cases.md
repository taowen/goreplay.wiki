goreplay can be improved to make test even easier

# Unit Test

Use `goreplay` to capture both input and output (3rd party dependencies) of one service. capture using raw_socket without interrupting the production server.

Then replay the captured traffic offline. for output traffic

* mocked by matching request/response from captured traffic
* mocked manually

Replay will need to be done using proxy, as we need to control the output traffic. iptables -j DNAT should solve the problem

Compared to write test in java and using JMock (or similar pattern), this way we can

* mock external service using one framework, no matter is java or python, everything can be mocked in the same way
* test data is imported from production environment
* even mocking database is possible

# System Test

The goal is to replay request to a system (with many micro services in it), and make it work. First, we will capture the request/response from entry point

![](images/1.png)

