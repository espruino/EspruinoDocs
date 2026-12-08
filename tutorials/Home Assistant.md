<!--- Copyright (c) 2026 Gordon Williams, Pur3 Ltd. See the file LICENSE for copying permission. -->
Home Assistant
===============

<span style="color:red">:warning: **Please view the correctly rendered version of this page at https://www.espruino.com/Home+Assistant. Links, lists, videos, search, and other features will not work correctly when viewed on GitHub** :warning:</span>

* KEYWORDS: Tutorials,HomeAssistant,Home Assistant,BTHome,ESPHome
* USES: HomeAssistant

[Home Assistant](https://www.home-assistant.io/) is a free, open-source smart home platform focused on local control, privacy, and connecting devices from different brands under one roof.

There are a few ways you can control your Espruino Devices from Home Assistant:

## Bluetooth

### BTHome

This is the easiest if you want a battery-powered Espruino device to push data to Home Assistant.
It's built into Home Assistant already and even works with [ESPHome Bluetooth -> WiFi](http://esphome.io) bridges.

With [BTHome][../modules/BTHome.md], a Bluetooth device advertises data in a specific format, which is
then picked up by Home Assistant automatically.

We've [added a BTHome module][../modules/BTHome.md] which makes this super easy:

```JS
NRF.setAdvertising(require("BTHome").getAdvertisement([
  {
    type : "battery",
    v : E.getBattery()
  }
]);
```

Here are some examples:

* APPEND_USES: BTHome

### BTHome-writable

[BTHome][../modules/BTHome.md] only supports sending data *from* a Bluetooth device *to* Home Assistant, not the other way around.

However there's a module and integration called [BTHome Writable][../modules/BTHomeWritable.md] which extends [BTHome][../modules/BTHome.md],
allowing your low power Bluetooth device to be writable from Home Assistant:

```JS
require("BTHomeWritable").setup({
  advertise : [
    { type:"battery", get:()=>E.getBattery(), interval:300000 },  // read it every 5 min
    { type:"light",   set:v=>{ digitalWrite(LED1, v); } }
  ],
  interval : 1000,
  onError : e => print("rejected:", e.code, e.message)
});
```

### LED BLE

If you just want to control lights, there is also the [LED BLE Library](../modules/ble_led.md)
which makes your Espruino Bluetooth device appear as a Bluetooth LED light bulb that is
already supported by Home Assistant:

```JS
require("ble_led").setup(function(state) {
  if (state.on) {
    // state.r/g/b arr in the range 0..255
    LED1.pwm(state.r/256);
    LED2.pwm(state.g/256);
    LED3.pwm(state.b/256);
  } else {
    digitalWrite([LED1,LED2,LED3],0);
  }
});
```

This isn't as flexible and as of writing Home Assistant's LED library tries to stay
connected to the LED lightbulb which may affect your device's battery life. If you're
serious about controlling Bluetooth devices we'd recommend [BTHome Writable][../modules/BTHomeWritable.md]

## WiFi

### HTTP

Home Assistant provides an easy to use [HTTP REST API](https://contributors.home-assistant.io/core/internals/rest-api/)
served at `/api/` at the usual Home Assistant URL. If you have WiFi access this is pretty easy to use.

* First, you must [get a Long Lived Access Token](https://contributors.home-assistant.io/core/internals/auth-api/#long-lived-access-tokens)
which you can do by going to your Profile in Home Assistant, then `Security`, then `Long-lived access tokens`. Copy your token and paste
it in the example below under `REQUEST_OPTIONS.headers`
* Update `REQUEST_OPTIONS.host` with your Home Assistant host. You can also use `https` if your Home Assistant supports it,
which we'd recommend if you're not on a LAN.

#### Common Code

```JS
const REQUEST_OPTIONS = {
  host: 'homeassistant.local', port: 8123, protocol: 'http:',   // optional protocol - https: or http:
  headers: {
    'Authorization': "Bearer abcd..ACCESS..TOKEN..vwxyz",
    'Content-Type': 'application/json'
  },
};
var wifi = require("Wifi");
```

#### HTTP POST (send data to Home Assistant)

In your Home Assistant `configuration.yaml`, you need to define your sensor type:

```YAML
template:
  - sensor:
      - name: "Espruino Voltage"
        unique_id: espruino_voltage
        device_class: voltage
        unit_of_measurement: "v"
        state: "{{ state_attr('sensor.espruino', 'voltage') }}"
```

Then, you can do an [HTTP](../info/Internet.md) POST to send the data:

```JS
function postStatus() {
  var payload = JSON.stringify({
    state: "OK", // General state container status
    attributes: {
      voltage: 1234 // set your voltage here
    }
  });

  var options = Object.assign({
    path: `/api/states/sensor.espruino`,
    method: 'POST',
  }, REQUEST_OPTIONS);
  options.headers["Content-Length"] = payload.length;
   console.log("POST start");
  var req = require("http").request(options, function(res) {
    var data = "";
    res.on('data', d => data+=d);
    res.on('close', function() {
      console.log("POST complete", data);
    });
  });
  req.end(payload);
}
```

#### HTTP GET (get state from Home Assistant)

Here, we'll add a switch in Home Assistant, which Espruino can then
poll to get the state of. In your Home Assistant `configuration.yaml`, you need to define your output type:

```YAML
  - switch:
      - name: "Espruino Switch"
        unique_id: espruino_switch
        optimistic: true # assume success
        icon: mdi:fridge
        turn_on: []   # Does nothing when turned on
        turn_off: []  # Does nothing when turned off
```

Then, you can do an [HTTP](../info/Internet.md) GET to request the current state:


```JS
function getStatus() {
  var options = Object.assign({
    path: `/api/states/switch.espruino_switch`,
    method: 'GET'
  }, REQUEST_OPTIONS);
  var req = require("http").request(options, function(res) {
    var data = "";
    res.on('data', d => data+=d);
    res.on('close', function() {
      console.log("GET complete", data);
      var j = JSON.parse(data)
      var isOn = j.state=="on";
      console.log("Switch state is ", isOn);
    });
  });
  req.end();
}
```

### MQTT

Home Assistant does provide an optional [MQTT Integration](https://www.home-assistant.io/integrations/mqtt/)
which you can install [and use with Espruino's MQTT client](../modules/MQTT.md). However configuration can be a little
tricky especially if you're running Home Assistant in a Docker container.

Once set up, you can connect and listen for MQTT packets as follows.