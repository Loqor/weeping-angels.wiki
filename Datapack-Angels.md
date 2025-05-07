To make datapacks for your own custom angels, please follow this guide.

Firstly, create your texture. You can easily download the textures from this repository or decompile the .jar file and edit them if necessary.

Then, you will create a datapack, follow the Minecraft tutorial here: https://minecraft.wiki/w/Data_pack

After you've created your datapack, you will put your texture under:
`id/textures/entities/angels/variants`

And your .json file for the angel in:
`id/data/entities/angel/variants`

You will call the texture and the .json file the same name.

The structuring of the .json file should be as follows:
```
{
   "id": "<id>:<name_of_angel>",
   "texture": "path/to/texture.png",
   "dimension": "minecraft:overworld"
}
```

The `"dimension":` field is optional and will default to the Overworld if not used. It only works for Vanilla dimensions like `minecraft:the_end` and `minecraft:the_nether` for now.