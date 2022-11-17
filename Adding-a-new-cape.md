# How to add a new cape
Cloaked allows other mod-makers, datapack makers, server owners and modpack makers to add their own capes!
All you need is a datapack and a resource pack!

## Datapack
Your datapack will look like this:

> [Datapack name]
> > data
> > > [Cape pack ID]
> > > > cape_data
> > > > > your_cape.json

inside the `cape_data` folder, you can place as many capes as you want. The cape's json file follows the following format:

`
{
    "translationName": "[the translation key of your cape]",
    "treasure": true/false
}
`
**translationName** accepts a string, that represents the translation key of the cape's variant name, that will be used in the lang files.
**treasure** accepts a boolean (either true or false), that represents if the cape can be found in chests, or not.

