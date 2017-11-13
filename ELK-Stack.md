This page is to document how our ELK stack is setup and how to send logs to it.

## Setup
We have chosen to use a Docker Image from a popular github page.
```https://github.com/deviantony/docker-elk```
ELK stack requires alot of memory to work correctly, 4gb ram and 2 cores. We have set it up on a digital ocean 4gb and 2 cores droplet.

To setup this stack from clean ubuntu 16.04.
- SSH into the machine
- Install Docker and Dockercompose, to easily install latest: ```wget -O - https://bit.ly/docker-install | bash```
- clone the repository: ```git clone https://github.com/deviantony/docker-elk.git```
- Change directory into the git repo and then run the following: ```docker-compose up -d```
- Now wait 2-3 minutes and acces kibana: ```http://<ip>:5601```

Ports and access:

- 5000: Logstash TCP input.
- 9200: Elasticsearch HTTP
- 9300: Elasticsearch TCP transport
- 5601: Kibana

### Sending Logs from Golang
To send logs to ELK stack, we need to make system logs. Golang have a library which we have used. 
- https://github.com/sirupsen/logrus
- https://github.com/bshuster-repo/logrus-logstash-hook

Setup of logrus with logstash hook in go:
```go
func SetupLogrus(){
	logger := logrus.New()
	conn, err := net.Dial("tcp", "<ip>:5000")
	if err != nil{
		log.Fatal(err)
	}
	hook := logrustash.New(conn, logrustash.DefaultFormatter(logrus.Fields{"type": "Go-Web-Api"}))
	if err!=nil{
		log.Fatal(err)
	}
	logger.Hooks.Add(hook)
	ctx := logger.WithFields(logrus.Fields{
		"method": "main",
	})
	ctx.Info("Logger Initialization Complete")
	logz = ctx
}
```
This function can be called in main method to initialize a logger. From this point on, we can either make more loggers, or use the existing one like this:
```go
logz.Info(r.Method+","+r.RequestURI+","+name+","+time.Since(start).String())
```
or 
```go
logz.Panicln(err.error())
```