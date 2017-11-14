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
logz.Panicln(err.Error())
```

### Sending logs from C#
We use a online library for system logging on our C# component, the system in question is syslognet from https://github.com/emertechie/SyslogNet   
it has the potential of UDP or even encrypted TCP, but we mostly use it just for local logging and then send a log to our remote logging service with the following code
```
        public void LogIt()
        {
            var _syslogSender = new SyslogTcpSender("localhost", 514);
            _syslogSender.Send(
                new SyslogMessage(
                    DateTime.Now,
                    Facility.SecurityOrAuthorizationMessages1,
                    Severity.Informational,
                    Environment.MachineName,
                    "Application Name",
                    "Message Content"),
                new SyslogRfc3164MessageSerializer());
            _syslogSender = new SyslogTcpSender("ec2-18-216-94-144.us-east-2.compute.amazonaws.com", 5000);
            _syslogSender.Send(
                new SyslogMessage(
                    DateTime.Now,
                    Facility.SecurityOrAuthorizationMessages1,
                    Severity.Informational,
                    Environment.MachineName,
                    "Application Name",
                    "Message Content"),
                new SyslogRfc3164MessageSerializer());
        }
```

## USE FILEBEAT TO SHIP SERVER LOGS:


### INSTALLING FILEBEAT ON UBUNTU:

#### DOWNLOAD:

```curl -L -O https://artifacts.elastic.co/downloads/beats/filebeat/filebeat-5.6.4-amd64.deb
sudo dpkg -i filebeat-5.6.4-amd64.deb
```

#### CONFIGUE 

```nano etc/filebeat/filebeat.yml
```

```
###################### Filebeat Configuration Example #########################

# This file is an example configuration file highlighting only the most common
# options. The filebeat.full.yml file from the same directory contains all the
# supported options with more comments. You can use it as a reference.
#
# You can find the full configuration reference here:
# https://www.elastic.co/guide/en/beats/filebeat/index.html

#================================ Outputs =====================================

# Configure what outputs to use when sending the data collected by the beat.
# Multiple outputs may be used.

#-------------------------- Elasticsearch output ------------------------------
output.elasticsearch:
  # Array of hosts to connect to.
  #hosts: ["localhost:9200"]

  # Optional protocol and basic auth credentials.
  #protocol: "https"
  #username: "elastic"
  #password: "changeme"

#----------------------------- Logstash output --------------------------------
#output.logstash:
  # The Logstash hosts
  hosts: ["139.59.157.29:5000"]

  # Optional SSL. By default is off.
  # List of root certificates for HTTPS server verifications
  #ssl.certificate_authorities: ["/etc/pki/root/ca.pem"]

  # Certificate for SSL client authentication
  #ssl.certificate: "/etc/pki/client/cert.pem"

  # Client Certificate Key
  #ssl.key: "/etc/pki/client/cert.key"
```





#### START UP FILEBEAT:

```sudo /etc/init.d/filebeat start```