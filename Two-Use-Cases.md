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

If we replay this request in the production, it will create unwanted side effect, such as a user see duplicated orders. We will replace the user id from the request, if the business model has more than one party, such as driver or passenger, we replace all of them to test user. then replay

![](images/2.png)

The replay will work, only if the test user is able to make those requests. So we need to copy the original user data to our test user. This can be done

* mock all the system providing the user data
* actually make a copy of user data

Then we need to divert the traffic to the module under test

![](images/3.png)

There are two key technology to make this traffic divertion 

* mark trace_id in the whole request chain. 
* router node to redirect traffic based upon the trace_id

inspired by dapper from google

After all 3 things have been done, we can replay a request to a module under test, within the context of big system of services. The enabling technology would be 

* system wide database mock, the request will reference test user, we need to make the test user just like the normal user. Otherwise, we need to make a actual copy of user to make a test user
* traffic coloring: mark trace_id. This can be done using thread local or goroutine local 
* traffic divertion: router node (such as nginx)
