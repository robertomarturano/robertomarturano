<p>
<picture>
  <source media="(max-width: 600px)" srcset="assets/hero-mobile.svg">
  <img src="assets/hero.svg" width="100%" alt="Roberto Marturano, Home Assistant expert. Custom integrations, automations and dashboards.">
</picture>
</p>

# Home Assistant integrations by Roberto Marturano

Some devices only work inside their manufacturer's app. I write the integrations that bring them into [Home Assistant](https://www.home-assistant.io/), so they work with the rest of your home. So far: BTicino, Legrand and Netatmo video intercoms, Elica range hoods and Setecna heating systems.

## Need something built for your home?

I take on custom projects, from one stubborn device to a whole house:

- **Custom integrations** for devices Home Assistant doesn't support yet, or only partly supports
- **Automations** for lights, heating, security and energy use
- **Dashboards** for your phone, tablet or wall panel, with Alexa voice control if you want it
- **The foundations:** MQTT, Zigbee, IP cameras and the network they run on

<p>
<a href="https://www.robertomarturano.it/#en"><img src="assets/start-project.svg" width="330" alt="Start a custom project"></a>
</p>

Write to [info@robertomarturano.it](mailto:info@robertomarturano.it) in English or Italian, or visit [robertomarturano.it](https://www.robertomarturano.it/#en). Three things help me answer:

1. The brand and model of the device
2. The app you use to control it today
3. What you'd like it to do in Home Assistant

Please leave out passwords and access codes.

## Integrations I've built

<p>
<a href="https://github.com/robertomarturano/ha-btdoor-security-plus"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/btdoor-dark.svg" /><img src="assets/btdoor-light.svg" width="400" alt="BTDoor Security+, release candidate. BTicino, Legrand and Netatmo video intercoms: calls, gate, diagnostics." /></picture></a>
<a href="https://github.com/robertomarturano/ha-elica-connect-plus"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/elica-dark.svg" /><img src="assets/elica-light.svg" width="400" alt="Elica Connect Plus, stable. Elica Connect range hoods: fan speed, lights and filter, in real time." /></picture></a>
<a href="https://github.com/robertomarturano/setecna-reg-plus"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/setecna-dark.svg" /><img src="assets/setecna-light.svg" width="400" alt="Setecna REG Plus, stable. Setecna REG heating and cooling: zones, hot water, energy meters." /></picture></a>
<a href="https://www.robertomarturano.it/#en"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/yours-dark.svg" /><img src="assets/yours-light.svg" width="400" alt="Your device next? Tell me what you own and what you want it to do in Home Assistant." /></picture></a>
</p>

Elica Connect Plus 1.0.0 builds on [elica-connect-ha](https://github.com/benedettosiddi/elica-connect-ha) by benedettosiddi. Setecna REG Plus is a fork of [homeassistant-addon-setecna](https://github.com/Ingordigia/homeassistant-addon-setecna) by ingordigia. All projects are independent and not affiliated with the manufacturers.

## Under the hood

I take an integration all the way, from working out how a device communicates to a release you can install.

- **Connected to the real device:** I work with manufacturer cloud APIs, MQTT and SIP, with live updates wherever the device allows them.
- **At home in Home Assistant:** you set everything up from the interface and get entities ready for automations, dashboards and Alexa.
- **Made to keep running:** connections recover on their own, and diagnostics hide your personal data before you share them.

<p>
<a href="https://buymeacoffee.com/marturano"><picture><source media="(max-width: 600px)" srcset="assets/coffee-mobile.svg" /><img src="assets/coffee.svg" width="100%" alt="Did my work help you? Buy me a coffee and help me keep these integrations going." /></picture></a>
</p>
