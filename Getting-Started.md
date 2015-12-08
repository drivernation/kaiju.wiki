_Getting Started_ will guide you through the process of creating a simple Kaiju project: Hello World.
Along the way, we’ll explain the various underlying libraries and their roles, important concepts in Kaiju, and suggest some organizational techniques to help you as your project grows.

Overview
---
Kaiju is a framework that aims to provide everything that a production-ready web application needs in one place. By extracting all of this boiler plate into a reusable library, developers can focus on the business logic of their web applications right from the beginning. The standard Go libraries already provide a plethora of useful, well-documented packages for things like serving HTTP(S) requests, marshalling and unmarshalling JSON content, reading and writing files, etc..., though there is still a lot of room for improvement. This is where Kaiju comes in.

Gorilla Mux
---
Gorilla Mux is a library for multiplexing HTTP requests, so that you can dynamically route requests to the appropriate handlers at runtime. Out of the box, Gorrilla Mux provides support for various matchers (including variables, and regex), sub routing, and much more. Currently, Kaiju only supports the basic muxing features provided by Gorrilla Mux, but over time, more and more functionality will be tied in from here. For more information on Gorilla Mux, take a look at their [website](http://www.gorillatoolkit.org/pkg/mux).

Seelog
---
Seelog is a library for robust logging. Out of the box, it provides functionality like flexible dispatching, filtering, and formatting log messages. Kaiju has full support for Seelog's feature set. Simply construct a seelog.LoggingInterface instance however you see fit, then tell Kaiju to use it. Simple as that!

Go-Yaml
---
The Go standard library has very nice packages for working with JSON data, but for things like configuration, JSON is sort of cumbersome. Because of this, Kaiju supports configuration files written in YAML. YAML is almost just as simplistic as JSON, but much more readable. Unfortunately, the Go standard libraries don't support YAML. Luckily, there exists a wonderful community developed library for this called go-yaml. It's interface is identical to the standard JSON package, with only a couple small differences in its workings. For more information on this package, please take a look at their [Github page](https://github.com/go-yaml/yaml).

But wait! There's More!
---
In addition to Gorrilla Mux, Seelog, and Go-Yaml, Kaiju also has its own convenience packages for making Go web app development easier. One of such packages is the _service_ package. This package provides convenience around managing long running processes via go routines. There are a few implementations out of the box, such as scheduled services for periodically performing a task, and idle service, for wrapping existing non-kaiju services, but the interface is flexible enough that you can develop any kind of service you want and plug it in.

Installation
---
Just like any other Go package, before you can use it, you need to install it. The easiest way to do this is with the ```go get``` command. To download and install Kaiju using this approach, simply type:
```bash
go get github.com/drivernation/kaiju
```
Et voila! You can now use Kaiju and all of its packages in your own project.

Creating a Configuration Struct
---
Each Kaiju app requires an instance of the kaiju.Config struct. Since your own app probably needs some configuration of its own, the suggested way of doing this is by embedding a kaiju.Config inside of your own config struct. For example, you might define a config that looks like this:
```go
type Config struct {
    kaiju.Config    `yaml:",inline"`
    Saying string  `yaml:"saying" json:"saying"`
}
```
With this, when you use the yaml package provided by Kaiju to unmarshall a yaml file, it will try to pull in three top-level fields: kaiju.Config looks for the fields ```bindHost``` and ```bindPort``` (for the host and port to bind the HTTP(S) server to), and then the app config additionally looks for the ```saying``` field which we will use as our Hello World response. Given this struct, an appropriate yaml config file might look like this:
```yaml
bindHost: localhost
port: 8080
saying: Hello World!
```
Not that the embedded kaiju.Config is given the tag ```yaml:",inline"```. This is due to a nuance with the go-yaml package and one of the few things that difer from Go's json pacakge. If we remove that tag, the above yaml config would not work. Without the tag, we would need to provide a yaml config that looks like this:
```yaml
config:
  bindHost: localhost
  port: 8080
saying: Hello World!
```
In my opinion, this isn't desirable, so I like to provide the _inline_ tag to bypass this. I realize, however, that this is entirely subjective, and some people may like that separation. If you are one of these people, you may also consider changing the name of the config field to something more appropriate. For example, instead of ```yaml:",inline"``` if you instead gave the tag ```yaml:"kaiju"```, then your yaml config could look like this:
```yaml
kaiju:
  bindHost: localhost
  bindPort: 8080
saying: Hello World!
```
This way, it's a little more obvious what the embedded config represents.

Creating a Model
---
Before we can get into the nuts-and-bolts of our Hello World application, we need to stop and think about our API. Luckily, our application needs to conform to an industry standard, RFC 1149, which specifies the following JSON representation of a Hello World saying:
```json
{
  "id": 1,
  "content": "Hello World!"
}
```
The ```id``` field is a unique identifier for the saying, and ```content``` is the textual representation of the saying. (Thankfully, this is a fairly straight-forward industry standard.)

To model this representation, we’ll create a representation struct:
```go
type Saying struct {
    Id int
    Content string
}
```
Now that we have our model, let's take a look at creating an HTTP handler.

Creating an HTTP Handler
---
As mentioned before, Kaiju uses Gorrilla Mux for multiplexing requests. The authors of the library were nice enough to adhere to the http.Handler interface from the http package of the Go standard library. Because of this, we can create our handler in one of two ways:
1. Using a handler function -- A handler function is any function with the signature ```func(http.ResponseWriter, *http.Request)```. Here is a simple Hello World handler function:
```go
var saying string // Probably pulled from config.
var counter int
func(w http.ResponseWriter, req *http.Request) {
    saying := Saying{
        Id: counter,
        Content: saying,
    }
    b, _ := json.Marshal(&saying)
    counter++
    w.Write(b)
}
```
This is the simplest way of creating a handler, but as you can see, it's pretty limited. Any time a handler needs state, you should probably look into using the second approach.
2. Using an http.Handler implementation -- A little more verbose than a handler function, but it's much more flexible. Here is the same handler implemented using the http.Handler interface:
```go
type HelloHandler stuct {
    Saying string
    counter int
}

func (h *HelloHandler) ServeHTTP(w http.ResponseWriter, req *http.Request) {
    saying := Saying{
        Id: h.counter,
        Content: h.saying,
    }
    b, _ := json.Marshal(&saying)
    h.counter++
    w.Write(b)
}
```
With this approach, the handler can be given state (in this case the ```saying``` and ```counter``` fields). A majority of handlers will be implemented this way.

Registering a Handler
---
Now that we have created our model and a handler, we need to register our handler with Kaiju. Doing this is strait forward enough:
```go
func main() {
    // More stuff above...

    // These variables would be initialized from config.
    var saying string
    handler := Hellohandler{Saying: saying}
    kaiju.Handle("/hello", &handler, "GET")
    
    // More stuff below...
}
```
Calling ```kaiju.Handle(string, http.handler, string) will register a handler (second arg) at the given path (first arg) and associate it with the provided request verb(s) (last one or more args). In this case, we are registering our HelloHandler with the path "/hello" and only want to make it accessible if the request method is a GET.

If we wanted to instead register a handler **function**, we would use the kaiju.HandleFunc(string, func(http.ResponseWriter, *http.Request), string) function.

The Hello World Application
---
Now that we have each of the small pieces, it's time to put them all together in our application.

_main.go_
```go
import (
    "os"
    "flag"
    "github.com/cihub/seelog"
    "github.com/drivernation/kaiju"
)

const LogginConfig = `
<seelog>
    <outputs formatid="main">
        <console/>
    </outputs>
    <formats>
        <format id="main" format="%Date %Time [%Level]: %Msg%n"/>
    </formats>
</seelog>
`
var logger seelog.LoggerInterface
var configFile string
func init() {
    flag.StringVar(&configFile, "config", "", "The configuration file to use.")
    var err error
    logger, err = seelog.LoggerFromConfigAsString(LoggingConfig)
    if err != nil {
        panic(err)
    }

    kaiju.UseLogger(logger)
}

func main() {
    flag.Parse()
    if configFile == "" {
        logger.Error("No configuration file provided.")
        // Unfortunately, deferred functions are not executed when os.Exit(int) is called. T_T
        logger.Close()
        os.Exit(1)
    }

    var err error
    // LoadConfig(string) is assumed to be defined elsewhere.
    config, err := LoadConfig(configFile)
    if err != nil {
        logger.Errorf("Failed to load configuration: %s", err)
        logger.Close()
        os.Exit(2)
    }
    helloHandler := HelloHandler{Saying: config.Saying}
    kaiju.Handle("/hello", &helloHandler, "GET")
    defer logger.Close()
    if err = kaiju.Start(config.Config); err != nil {
        panic(logger.Error(err))
    }
}
```

The entire source code of the HelloWorld example application can be found [here](https://github.com/drivernation/kaiju-example).