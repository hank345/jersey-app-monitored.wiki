# Wiki

Stage monitor used for monitoring this app:
https://github.com/stagemonitor/stagemonitor

Stagemonitor use Elasticsearch to store stats, and Kibana for drawing dashboards.

Details about installation:
https://github.com/stagemonitor/stagemonitor/wiki/Step-2%3A-Request-Analysis-Dashboard

## Quick start
1. Download and unzip latest Elasticsearch from here (this is were stats are stored):
https://www.elastic.co/downloads/elasticsearch

2. Start Elasticsearch by going into bin folder and run the executable:
./elasticsearch

3. Download and unzip latest Kibana release:
https://www.elastic.co/downloads/kibana

4. Start Kibana by going into bin folder and run the executable:
./kibana

5. Run this app from your IDE! (Main.java)

6. Go to http://localhost:8080 (this app). Should get a response code 200.

7. Go to Kibana dashboard: 
http://localhost:5601/app/kibana#/dashboard/Request-Analysis