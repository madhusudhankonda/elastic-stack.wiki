## Installing Logstash

Download and install Logstash from here: [Logstash Download](https://www.elastic.co/downloads/logstash) 

Once the installation is complete, it's time to test it out.

## Testing it out
Logstash can be started with command line arguments, as shown below:
``` <INSTALL_DIR>/logstash-7.12.0/bin/logstash -e "input { stdin { } } output { stdout {} }"```
The -e flag indicates the output will be sent to console. The required configuration is provided using inputs and outputs in the double quotes you see above here.

You should see a message "Pipeline Started" followed by another message "Pipelines running" written to the console, something like the following:
```
[2021-04-07T17:00:07,077][INFO ][logstash.javapipeline    ][main] Pipeline started {"pipeline.id"=>"main"}
The stdin plugin is now waiting for input:
[2021-04-07T17:00:07,126][INFO ][logstash.agent           ] Pipelines running {:count=>1, :running_pipelines=>[:main], :non_running_pipelines=>[]}
```
Beautiful, now that we have the basic Logstash up and running, roll up your sleeves for some fun!

## Setup
For our training to work, let's set up a simple structure so it would be easy to work through the samples. 

There's a config directory under the Logstash installation - let's use this directory for our pipeline configurations. Usually, I'd keep the pipelines away from the binary, but it'll do for the training session.

I tend to use Visual Studio for Code, but any text editor will do, too.

First, create a sample empty file `firststeps.conf` in the config directory. We update this conf file during our hands-on sessions by copying and pasting the configurations available in the repository's [code/logstash/conf](https://github.com/madhusudhankonda/elastic-stack/tree/main/logstash/conf) directory.

## First step
Now that we have our general setup done, let's kick off with a simple pipeline.
Copy the following pipeline to `fiststeps.conf`:
```
input{
    stdin{
    }
}

output {
    stdout{
    }
}
```
Once save, execute the following command:
```
<LOGSTASH_INSTALL_DIR>/logstash-7.12.0/bin/logstash -f firststeps.conf
```
This will kickstart the Logstash with a single pipeline. The pipeline consists of a single std-in input and std-out output. 

Once the Logstash startups, write something to the console (the stdin plugin expects us to write in the console/terminal). You should see the output printed out once we finish writing, as demonstrated here:
```
Hello, World
{
      "@version" => "1",
       "message" => "Hello, World",
    "@timestamp" => 2021-04-07T16:23:03.200Z,
          "host" => "Mac-mini.local"
}
```
I've entered the "Hello, World" and you can see the output from Logstash printed out as JSON format to the screen.

# Inputs

Logstash provides dozens of input plugins such as file, HTTP, JDBC, JMS, Kafka, RabbitMQ, AWS S3, Salesforce and many others. Let's start working through few inputs in the next few sections.

## Generator Input Plugin

The Generator plugin is the simplest of all, producing events randomly.

Copy the following code snippet into out `firststeps.conf`:
```
input {
    generator {
        message=>"Hello, World.."
        count => 20
    }
}
output {
 stdout {
     codec => rubydebug
 }
}
```
We are pumping in 20 "Hello World" messages to the output. 

Execute the following command (I won't be writing this command any more - so keep a note of it - we use it often in this course, so simply I'll say run the logstash going forward)

```
<LOGSTASH_INSTALL_DIR>/logstash-7.12.0/bin/logstash -f firststeps.conf
```
This will printout out out Hello World message with a few additional fields:

```
{
          "host" => "Mac-mini.local",
      "sequence" => 1,
      "@version" => "1",
       "message" => "Hello, World..",
    "@timestamp" => 2021-04-07T16:28:45.597Z
}
{
          "host" => "Mac-mini.local",
      "sequence" => 0,
      "@version" => "1",
       "message" => "Hello, World..",
    "@timestamp" => 2021-04-07T16:28:45.596Z
}
```

We can another extra fields too, for example, add the following add_field field with the name-value object, as shown below:
```
generator {
  message=>"Hello, World.."
  count => 2
  add_field => {
    "greeting" => "Goodbye, Cruel World"
  }
}
```
