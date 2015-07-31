# Reminder on Channels

## SubscribableChannel
> If there is a message in this channel, it will be send to all subscribers

Implementation          | Description
----------------------- | -------------
DirectChannel           | PublishSubscribeChannel with only one subscriber
ExecutorChannel         | DirectChannel which delegates to an instance of TaskExecutor to perform the dispatch
PublishSubscribeChannel | All the subscribers will receive the message


## PollableChannel
> receiver channel

Implementation    | Description
----------------- | -------------
QueueChannel      | Messages are consumes by consumer (FIFO strategy)
PriorityChannel   | Messages are consumes by consumer (header priority strategy)
RendezvousChannel | SynchronousQueue, a zero-capacity implementation of BlockingQueue (nobody moves until someone has consume my message ... motherfucker !)

# Splitter and Aggregator
One is the exact oppisite from the other