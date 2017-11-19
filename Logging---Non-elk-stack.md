This page will explain how we setup logging oldschool style.

You can log by writing to a flatfile with ioutils in golang, and filestreamwriter in C#. But there is other ways to log instead of letting the code do it.

For every container that is running a interactive process: like a go api, or C# program or anything that spits of something on stdout. We can catch like this for a single container:
```
docker run -dit danielhauge/goinserter:latest >> thelogs.log
```
This will forward the containers stdout to thelogs.log. So in essense everything that the process inside the container is running and spitting out on that stdout will also get out of the container like this..

For docker services in a docker swarm it's a little bit different. There's something allready catching logs. By default there's no logging driver, but there is a few different logging drivers available. We have chosen to use json-file as a logging driver. This will generate a json file in the host machine for storing of logs. But we can easily change the logging-driver to logstash or anything else. Logging drivers can be found [here](https://docs.docker.com/engine/admin/logging/overview/#supported-logging-drivers)
```
root@HQ:/var/lib/docker/containers/a5b75a3d207d8403152f799843ac4782d90ee92584eef4e3d25d94490a8d297d# cat a5b75a3d207d8403152f799843ac4782d90ee92584eef4e3d25d94490a8d297d-json.log
```
Will give output:
```
{"log":"2017/11/19 16:32:17 Initializing Database Connection.\n","stream":"stderr","time":"2017-11-19T16:32:17.469830091Z"}
{"log":"2017/11/19 16:32:25 Initializing RabbitMQ Server Connections and Channels.\n","stream":"stderr","time":"2017-11-19T16:32:25.11925155Z"}
{"log":"2017/11/19 16:34:12 Received a message: {\"username\": \"markandey\", \"pwd_hash\": \"0LDObFtplY\", \"post_type\": \"story\", \"post_title\": \"Purple Gene Feed Reader\", \                                                                                           "post_text\": \"Its a FullScreen Feed Reader with high stress on readability , with offline reading capability. All actions are associated with keyboard shortcuts, instantly share                                                                                            items on Facebook and twitter. geeky configuration. Uses Local-storage, no login required.\", \"post_parent\": -1, \"post_url\": \"https://chrome.google.com/webstore/detail/lgjieka                                                                                           mbmjckfnbedchbjiamngedppn\", \"hanesst_id\": 2212412}\n","stream":"stderr","time":"2017-11-19T16:34:12.377282477Z"}
...
...
...
```