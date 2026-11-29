[![marketplace_badge](https://img.shields.io/badge/Marketplace-Default-orange.svg?style=for-the-badge&logo=homeassistant&cacheSeconds=3600)](https://www.home-assistant.io/integrations/marketplace/) [![size_badge](https://img.shields.io/github/repo-size/gjohansson-ST/attribute_as_sensor?style=for-the-badge&cacheSeconds=3600)](https://github.com/gjohansson-ST/attribute_as_sensor) [![version_badge](https://img.shields.io/github/v/release/gjohansson-ST/attribute_as_sensor?label=Latest%20release&style=for-the-badge&cacheSeconds=3600)](https://github.com/gjohansson-ST/attribute_as_sensor/releases/latest) [![download_badge](https://img.shields.io/github/downloads/gjohansson-ST/attribute_as_sensor/total?style=for-the-badge&cacheSeconds=3600)](https://github.com/gjohansson-ST/attribute_as_sensor/releases/latest) ![GitHub Repo stars](https://img.shields.io/github/stars/gjohansson-ST/attribute_as_sensor?style=for-the-badge&cacheSeconds=3600) ![GitHub Issues or Pull Requests](https://img.shields.io/github/issues/gjohansson-ST/attribute_as_sensor?style=for-the-badge&cacheSeconds=3600) ![GitHub License](https://img.shields.io/github/license/gjohansson-ST/attribute_as_sensor?style=for-the-badge&cacheSeconds=3600) [![Made for Home Assistant](https://img.shields.io/badge/Made_for-Home%20Assistant-blue?style=for-the-badge&logo=homeassistant)](https://github.com/home-assistant) [![Discord](https://img.shields.io/discord/872446427664625664?style=for-the-badge&label=Discord&cacheSeconds=3600)](https://discord.gg/EG7cWFQMGW)

[![GitHub Sponsors](https://img.shields.io/badge/GitHub_Sponsors-Sponsor_me-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/gjohansson-ST) [![Ko-fi](https://img.shields.io/badge/Ko--fi-Support_me-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white)](https://ko-fi.com/gjohansson) [![Buy Me a Coffee](https://img.shields.io/badge/Buy_Me_a_Coffee-Support_me-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/gjohansson)

# Home Assistant create an entities attribute as it's own sensor

---

**Title:** "Attribute as Sensor"

**Description:** "Create an entity from another entities attribute."

**Version:** 2.2.1

**Date created:** 2023-11-19

**Last update:** 2026-10-29

---

## Configuration Options

### Set once

- Name: Name of the new entity
- Entity: From which entity you want to get the attribute

### Options that you can change at any time

- Attribute: Which attribute you want as it's own sensor
- Value template: Use a template to manipulate the retrieved attribute from the source entity
- Icon: Icon to use in frontend
- Device class: Device class (select from list)
- State class: State class (select from list)
- Unit of measurement: UoM to use in frontend (select from list limited by the chosen device class and state class, or write your own when neither is set)
- Entity category: Set to diagnostic to show the sensor under "Diagnostic" on the device page instead of "Sensors"

#### Templating

The result of the choosen attribute is available with the variable `value`.

As example, to divide the attribute value with 100 you can enter your value template as: `{{ ( value | int ) / 100 }}` (convert the value to an integer and then divide it by 100).

<!-- ha-marketplace:exclude-start -->

## Installation

### Option 1 (preferred)

Install from the [Marketplace](https://www.home-assistant.io/integrations/marketplace/) in Home Assistant:

[![Open your Home Assistant instance and open a repository inside the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=gjohansson-ST&repository=attribute_as_sensor&category=integration)

Or add it from **Settings** > **Marketplace** > **Add from link** with `gjohansson-ST/attribute_as_sensor`.

### Option 2

1. Below config-folder create a new folder called`custom_components` if not already exist.
2. Below new `custom_components` folder create a new folder called `attribute_as_sensor`
3. Upload the files/folders in `custom_components/attribute_as_sensor` directory to the newly created folder.
4. Restart before proceeding

<!-- ha-marketplace:exclude-end -->

## Activate integration in HA

[![Add integrations](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start?domain=attribute_as_sensor)

After installation go to "Devices & services" and then "helper" page in HA, press "+ Create helper" and find "Attribute as Sensor"
Follow onscreen information for the required information
No restart needed

## Contributions are more than welcome

If not for code, maybe add a language file for your language.
Use `string.json` provided by the integration as a template for adding another language.
