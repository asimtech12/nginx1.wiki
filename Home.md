Welcome to the nginx1 wiki!
Starting up ELK stack
******************************************************************
sudo systemctl start kibana
sudo systemctl start elasticsearch
sudo /usr/share/kibana/bin/kibana -c /etc/kibana/kibana.yml

******************************************************************
default credentials
elastic/changeme
elasticsearch : http://192.168.33.11:9200/
kibana : http://192.168.33.11:5601/
log stash: 

******************************************************************
reading material
http://www.bogotobogo.com/Hadoop/ELK/ELK_Elastic_Search_Tutorial.php

