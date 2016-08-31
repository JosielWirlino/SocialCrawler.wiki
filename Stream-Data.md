The difference between stored data and stream data is that stream data you will get tweets almost real-time. 

So you will start a thread ( we advised you create a async thread ) that **will be notified when a tweet about your query be posted ** than you will receive a json data containing all data from that specific tweet.

You don't have a direct link with Twitter Server, actually your application send a message to server saying your **ip, query that you are looking for** than when server get some like your query he will send a json to your ip, so if you are off you will lost the json data ( but probably you can get back if use **getStoredData** )

To use how to use the streamData see test_historicalcollector.py has a commented line in the end file.