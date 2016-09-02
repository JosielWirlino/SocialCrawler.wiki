The **SocialCrawler** is a python package that can get data from Twitter and it's based in [Tweepy](http://tweepy.readthedocs.io/)

- **HistoricalCollector.py**:
    -  ***Collector Class*** :
        First version of Collector.
        - ***getStoredData*** :  This way use tweepy cursor to get data. As said before, this way get tweets with a specific query. 
            In the test_file.py in example folder we are looking for tweets with check-ins, but you can change to your business.

            Explaining:
            Twitter save all tweets that is posted, so he allow us get the last one week data about a specific query, but we will not get all data stored, just 1% of them.

            See: example/test_historicalcollector.py to see how you set yours credentials and use this package.
        
        - ***getStreamData*** : This way help you getting data almost in real-time.

            The difference between stored data and stream data is that stream data you will get tweets almost real-time. 

            So you will start a thread ( we advised you create a async thread ) that **will be notified when a tweet about your query be posted ** than you will receive a json data containing all data from that specific tweet.

            You don't have a direct link with Twitter Server, actually your application send a message to server saying your **ip, query that you are looking for** than when server get some like your query he will send a json to your ip, so if you are off you will lost the json data ( but probably you can get back if use **getStoredData** )

            To use how to use the streamData see test_historicalcollector.py has a commented line in the end file.

    - ***StreamListenerHandler*** Class:
        It is a listener to receive Foursquare data, it is usead in **getStreamData** .

        - **on_data** : receive data when Twitter's server send
        - **on_error**: function that show error message when happen sothing wrong.


- **ExtractorData.py**:
    
       - ***Extractor Class***:
        It is responsible to get data from Foursquare
        - **_init__** : set credentials
           - **settings** : set input file, output file, output_file_path
        - **consultFoursquare** : get data from Foursquare iff \__init__ and settings were setted correctly.
