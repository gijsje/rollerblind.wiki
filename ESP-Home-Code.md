> esphome:
>   name: rolgordijn_huiskamer_links
>   platform: ESP8266
>   board: nodemcuv2

> wifi:
>   ssid: "Huize-E"
>   password: "0651816219"

> # Enable logging
> logger:

> # Enable Home Assistant API
> api:
>   password: "Yamaha22!"
>   services:  
>     - service: control_stepper
>       variables:
>         target: int
>       then:
>         - stepper.set_target:
>             id: huiskamer_links
>             target: !lambda 'return target;'  

> ota:
>   password: "Yamaha22!"

> web_server:
>   port: 80  

> stepper:
>   - platform: a4988
>     id: huiskamer_links
>     step_pin: D0
>     dir_pin: D1
>     max_speed: 1000 steps/s

>     # Optional:
>     sleep_pin: D2
> #    acceleration: 300 steps/s^2
> #    deceleration: 300 steps/s^2
>     acceleration: inf
>     deceleration: inf    

> sensor:
>   - platform: template
>     name: "Positie Rolgordijn Links"
>     lambda: |-

>         return id(huiskamer_links).current_position;

>     update_interval: 5s
>     
> cover:
>   - platform: template
>     name: "Huiskamer Rolgordijn Links"
>     id: rolgordijn

>     open_action:
>       - stepper.set_target:
>           id: huiskamer_links
>           target: 0 
>     close_action:
>       - stepper.set_target:
>           id: huiskamer_links
>           target: 21000

>     stop_action:
>       - stepper.set_target:
>           id: huiskamer_links
>           target: !lambda return id(huiskamer_links).current_position;      
>     optimistic: true   