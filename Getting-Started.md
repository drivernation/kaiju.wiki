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
