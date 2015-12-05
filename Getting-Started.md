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
bindPort: 8080
saying: Hello World!
```
Not that the embedded kaiju.Config is given the tag ```yaml:",inline"```. This is due to a nuance with the go-yaml package and one of the few things that difer from Go's json pacakge. If we remove that tag, the above yaml config would not work. Without the tag, we would need to provide a yaml config that looks like this:
```yaml
config:
  bindHost: localhost
  bindPort: 8080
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
