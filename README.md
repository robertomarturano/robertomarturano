<p>
<picture>
  <source media="(max-width: 600px)" srcset="assets/hero-mobile.svg">
  <img src="assets/hero.svg" width="100%" alt="Roberto Marturano, Home Assistant expert. Custom integrations, automations and dashboards.">
</picture>
</p>

# Home Assistant integrations by Roberto Marturano

Some devices only work inside their manufacturer's app. I write the integrations that bring them into [Home Assistant](https://www.home-assistant.io/), so they work with the rest of your home. So far: Levoit air purifiers, BTicino, Legrand and Netatmo video intercoms, Elica range hoods and Setecna heating systems.

## New: Levoit Eleva X

<p>
<a href="https://github.com/robertomarturano/ha-levoit-eleva-x"><picture><source media="(max-width: 600px)" srcset="assets/levoit-mobile.svg" /><img src="assets/levoit.svg" width="100%" alt="New: Levoit Eleva X, a Home Assistant integration for Levoit air purifiers. Air quality, modes, timer, light ring, filter life, auto profile, vent angle and firmware, in seven languages." /></picture></a>
</p>

Your Levoit purifier joins the rest of your home. With a few automations it speeds up when the air gets worse, slows down at bedtime and tells you before a filter runs out.

- **Air quality:** PM1, PM2.5 and PM10, as numbers and as simple levels from Excellent to Very poor
- **Speeds and modes:** Automatic, Sleep and Turbo, plus Pet, odor shield and ECO on the models that have them
- **Timer inside the purifier:** it has its own countdown window and keeps running even if Home Assistant is off
- **Eleva extras:** light ring, mute, auto profile, adaptive start, dynamic modes and quiet period
- **EverestAir extras:** vent angle and ECO
- **Display and light:** screen, button lock, light detection and an ambient light sensor
- **Maintenance:** filter life, and a notice when VeSync has newer firmware
- **Alexa:** say "set the purifier to 2" and you get speed 2, not 2%
- **No guessing:** if VeSync never confirms a command, Home Assistant tells you
- **Function mapping:** a [guided way](https://robertomarturano.github.io/ha-levoit-eleva-x/discovery-mapping.html?lang=en) to add a function of the app that isn't there yet

What you get depends on your model.

I tested it on my own Eleva 300X and EverestAir, both European models. It also accepts 60 more model codes that are waiting for a first report: Eleva 500X, Vital, Core, Sprout and others.

**[Install it](https://github.com/robertomarturano/ha-levoit-eleva-x#installing-and-updating)** or **[check your model](https://github.com/robertomarturano/ha-levoit-eleva-x/blob/HEAD/docs/guides/compatibility.md)**. If you own one I haven't tried, [tell me how it goes](https://github.com/robertomarturano/ha-levoit-eleva-x/issues/new/choose).

## Need something built for your home?

I take on custom projects, from one stubborn device to a whole house:

- **Custom integrations** for devices Home Assistant doesn't support yet, or only partly supports
- **Automations** for lights, heating, security and energy use
- **Dashboards** for your phone, tablet or wall panel, with Alexa voice control if you want it
- **The foundations:** MQTT, Zigbee, IP cameras and the network they run on

<p>
<a href="mailto:info@robertomarturano.it"><img src="assets/start-project.svg" width="330" alt="Start a custom project"></a>
</p>

Write to [info@robertomarturano.it](mailto:info@robertomarturano.it) in English or Italian, or visit [robertomarturano.it](https://www.robertomarturano.it/#en). Three things help me answer:

1. The brand and model of the device
2. The app you use to control it today
3. What you'd like it to do in Home Assistant

Please leave out passwords and access codes.

## More integrations I've built

<p>
<a href="https://github.com/robertomarturano/ha-elica-connect-plus"><picture><source media="(max-width: 600px)" srcset="assets/elica-mobile.svg" /><img src="assets/elica.svg" width="100%" alt="Elica Connect Plus, stable. Elica Connect range hoods: fan, lights, filter and timer, in real time." /></picture></a>
</p>

**[Elica Connect Plus](https://github.com/robertomarturano/ha-elica-connect-plus)** controls Elica Connect range hoods: fan presets, light brightness and tone, filter and auto-off timer. Changes made on the hood show up in real time. Tested on an Elica Illusion.

<p>
<a href="https://github.com/robertomarturano/ha-btdoor-security-plus"><picture><source media="(max-width: 600px)" srcset="assets/btdoor-mobile.svg" /><img src="assets/btdoor.svg" width="100%" alt="BTDoor Security+, release candidate. BTicino, Legrand and Netatmo video intercoms: calls, gate, missed calls and Alexa." /></picture></a>
</p>

**[BTDoor Security+](https://github.com/robertomarturano/ha-btdoor-security-plus)** brings BTicino, Legrand and Netatmo video intercoms into Home Assistant: it tells you when someone rings, counts the calls you missed and opens the gate, by voice too if you turn that on.

<p>
<a href="https://github.com/robertomarturano/setecna-reg-plus"><picture><source media="(max-width: 600px)" srcset="assets/setecna-mobile.svg" /><img src="assets/setecna.svg" width="100%" alt="Setecna REG Plus, stable. Setecna REG heating and cooling: zones, humidity, hot water and energy meters." /></picture></a>
</p>

**[Setecna REG Plus](https://github.com/robertomarturano/setecna-reg-plus)** is an app for Setecna REG heating and cooling: a thermostat for each zone, humidity and dew point, hot water, calendars and energy meters.

<p>
<a href="mailto:info@robertomarturano.it"><picture><source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/yours-mobile-dark.svg" /><source media="(max-width: 600px)" srcset="assets/yours-mobile-light.svg" /><source media="(prefers-color-scheme: dark)" srcset="assets/yours-dark.svg" /><img src="assets/yours-light.svg" width="100%" alt="Your device next? Tell me what you own and what you want it to do in Home Assistant." /></picture></a>
</p>

Levoit Eleva X uses the [pyvesync](https://github.com/webdjoe/pyvesync) library. Elica Connect Plus 1.0.0 builds on [elica-connect-ha](https://github.com/benedettosiddi/elica-connect-ha) by benedettosiddi. Setecna REG Plus is a fork of [homeassistant-addon-setecna](https://github.com/Ingordigia/homeassistant-addon-setecna) by ingordigia. All projects are independent and not affiliated with the manufacturers.

## Under the hood

I take an integration all the way, from working out how a device communicates to a release you can install.

- **Connected to the real device:** I work with manufacturer cloud APIs, MQTT and SIP, with live updates wherever the device allows them.
- **At home in Home Assistant:** you set everything up from the interface and get entities ready for automations, dashboards and Alexa.
- **Made to keep running:** connections recover on their own, and diagnostics hide your personal data before you share them.

<p>
<a href="https://buymeacoffee.com/marturano"><picture><source media="(max-width: 600px)" srcset="assets/coffee-mobile.svg" /><img src="assets/coffee.svg" width="100%" alt="Did my work help you? Buy me a coffee and help me keep these integrations going." /></picture></a>
</p>
