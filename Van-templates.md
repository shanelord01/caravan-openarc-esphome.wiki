A template sets the names, icons, hidden options, the lights that dim, the tank order and **All Lights** for one brand or model of caravan, so owners of that van don't start from scratch. It only changes how things look on the page. The unit still finds the switches and tanks itself.

## Choosing a template

Open Settings, **Switches and template**. The template part is at the top of the page.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/shanelord01/caravan-openarc-esphome/images/switches-top.png" width="300" alt="The van template at the top of the Switches page"></p>

- **In use:** the template your van has now. When it has been updated, **Use the newer version** appears.
- **Matches your van:** templates whose outputs are all in your van. Most owners only need this.
- **See all templates:** opens every brand with a search box. Tap a brand to see its templates. Templates shared by owners are marked **Shared by an owner**.
- **Template files,** at the bottom of the page: **Save as a file** writes your setup as a template, and **Load from a file** applies one someone sent you.

Choosing a template replaces the names and icons in the switch list below it. A template without dimming or a tank order keeps yours. If it changes which lights dim, the page says so first, and the unit restarts to apply it. If you have changed switches without saving, the page warns first, and **Save as a file** asks you to save your changes before it makes the file.

The list comes from the project on GitHub, so new templates appear within minutes of being added, without updating the unit. With no internet, the page shows the templates that came with your version.

During [[Setup]], the page shows the templates that match your van, with **See all templates** for the rest.

## Working as intended?

Before applying, the page lists what **All Lights** will switch, by the names in RedVision, and warns if any of them don't look like lights. After applying, it asks:

<p align="center"><img src="https://raw.githubusercontent.com/wiki/shanelord01/caravan-openarc-esphome/images/template-check.png" width="320" alt="Working as intended? Yes, keep it or Put it back"></p>

Check the names and icons, and try All Lights. **Yes, keep it** keeps the template. **Put it back** restores the names, icons, hidden switches, dimming, tank order and All Lights from before. If saving fails partway, the page puts everything back by itself.

The question shows on the phone or computer that applied the template, until you answer it, or until something else changes the switches.

## Sharing yours

Set up your switches the way you want them, including All Lights, dimming, tank order and Option, and tap **Save**. Then use **Save as a file** and post it in [Discussions, Templates](https://github.com/shanelord01/caravan-openarc-esphome/discussions/categories/templates). The [step-by-step guide](https://github.com/shanelord01/caravan-openarc-esphome/discussions/2) uses the Zone RV template as the example. The file format is in [templates/README.md](https://github.com/shanelord01/caravan-openarc-esphome/blob/caravan/templates/README.md).
