
# How to use

![Menu](https://github.com/5axes/ProfilePlus/blob/main/wiki/menu.png)

First of all you must activate the profile you want to edit.

Then use the function **Material Settings** to analyse the parameters of your profile then delete every parameters set in your current profile which are also present in the active Material settings. This Function gives to the possibility to test the settings parameters you have to remove in your profile to keep back the mechanism inherited from the material definition.

The list of the  parameters  present in the profile and in your Material Settings will be displayed in this windows :

![Analyse result](https://github.com/5axes/ProfilePlus/blob/main/wiki/message_test_settings.png)

Then use the button **Link Parameters** : To link the settings present in the Material definition with your current settings by using the **extruderValueFromContainer** instruction.

In this case the parameters are defined with the method **extruderValueFromContainer** in the profile definition (*.cfg files in the quality_changes folder).

	material_print_temperature = =extruderValueFromContainer(extruder_nr,"material_print_temperature",4)   

**4** is in this case the material_container_index.

![extruderValueFromContainer Level 4](https://github.com/5axes/ProfilePlus/blob/main/wiki/extruderValueFromContainer_4.png)

After this modification the modified parameter should appear as defined with the code **extruderValueFromContainer**.

**Note :** With this modification the linked parameter should be immediatly linked with the material values.

![linked parameter](https://github.com/5axes/ProfilePlus/blob/main/wiki/linked_parameter.png)

The list of the linked parameters will be displayed in a Cura message :

![Message](https://github.com/5axes/ProfilePlus/blob/main/wiki/message_link.png)


After the modifications, the parameters are still visible in the list but should be listed as **Parameters with linked Definition**.

![List of linked parameters](https://github.com/5axes/ProfilePlus/blob/main/wiki/test_settings_link.png)


If the plugin has found no match between the parameters defined in the Material profile and your custom settings, a message will inform you that no match was found.

![Message Error ](https://github.com/5axes/ProfilePlus/blob/main/wiki/message_error_link.png)

In this case refer to the [Analysis](Analysis-functions#view-custom-parameters) section of the plugin to display the current settings of your profile. Or  use the function [Analysis Active material](Analyse-functions#view-active-material) to analyse the settings defined in the material profile. 

**Please note!** It is possible that in Cura settings associated with a Material Profile appear, such as the default printing temperature. But these settings are not necessarily defined in the Material section of the software and can be inherited from the basic definition of the printer. In these conditions the plugin will not be able to remove the necessary settings in your ***Custom settings***. For more information see the [Profiles-&-Settings](Profiles-&-Settings#material) page .

# Note 

**! Be careful, the change is immediate without the possibility to cancel the action !** So it is highly recommended before to make any modification, to duplicate your current Profile before to modify it with this plugin.

![Duplicate](https://github.com/5axes/ProfilePlus/blob/main/wiki/duplicate.png)



