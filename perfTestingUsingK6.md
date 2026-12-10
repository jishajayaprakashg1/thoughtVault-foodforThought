### Performance testing with K6 (By Grafana)

## Latency and Throughput
- Latency : Client - Server:  time taken to send a request, process and give back the response.
  Latency must be minimum.
- Throughput : the number of requests that are processed by a server in a given time.
  Throughput must be high.

## Types of Perf testing
- Load : test the system over average daily load
- Spike : test the system over a sudden spike  : increase the no. of users in 2 seconds, hold and drop it suddenly
- Stress : test to find the peak load a system can handle by gradually increasing the load. For example: Start with 100 users,
  then increase to 200 users and so on, find when the system crashes, this is to determine the breaking point.

