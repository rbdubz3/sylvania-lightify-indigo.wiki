### Sylvania Required Setup

In order to use the Indigo plugin, you must first setup the Sylvania Lightify system according to the manufacturer specs.
One caveat and I'll apologize up front. Lightify doesn't entirely seem to have their act together - I think the products
originated from a subsidiary and when you communicate with their tech support you get bounced around alot. Also their docs
are hit and miss. I found the following PDF - https://cache-m2.smarthome.com/manuals/46355-FAQ.pdf . Setup is pretty
easy with the mobile app, and there is alot of youtube videos.

So far the plugin is ONLY setup to work with a Lightify Group. You can create a group with a single light bulb as well.

### Plugin Config

![Configure Plugin](wiki_images/plugin-config.png "Configure Plugin")


* IP address - REQUIRED - this is the IP address as configured in the hub
* Enable Debugging - set to 'ON' to get debug output.

### Device Config

The plugin has ONLY been setup to work with Lightify Groups. Groups are setup via the Lightify mobile app. Prior to setting
up your Indigo device, please be sure to go thru the Lightify mobile app setup for a group.

Support for a single bulb Device Type is TBD. You can still use the plugin with a single bulb however, you just need to
setup a Lightify Group comprised of the single bulb.

![Lightify Group Device Config](wiki_images/group-device-config.png "Lightify Group Device Config")

* Choose Lightify Group - select from the list of groups configured on the Lightify Hub. Be sure to setup the groups using
the Lightify mobile app prior to this step.
* Supports RGB - select if the devices in the group support RGB. This will also show the RGB color pickers
* Supports White Temp - select if the devices in the group support tunable white temperature.
