# Defining seperate send and reveive topics
Topics can be differentiated by using the "recv" and "send" parameters instead of "topic".

For example this:
```
"MQTTtopics": [
  {
    "topic": "home/category1/light/state"
  }
]
```

becomes this:
```
"MQTTtopics": [
  {
    "recv": "home/category1/light/statereceive",
    "send": "home/category1/light/statesend"
  }
]
```

# Template Types
Android supports these Templates:
|   Name   |                    Description                   | Supported |
|----------|--------------------------------------------------|-----------|
|  Toggle  | A simple button, just toggles current state            | yes |
|   Range  | Creates a slider                                       | yes |
| ToggleRange | A Slider, which also turns off when tapped on       | yes |
|  Stateless  | A button, which sends the same message on every tap | yes |
| TemperatureControl |  | no |