# Profile Plus

The plugin allows to delete parameters defined in a profile. 

**!Be careful, the change is immediate without the possibility to cancel the action !**

![Caution](https://github.com/5axes/ProfilePlus/blob/main/images/caution.png)

# Purpose of the plugin

There are often requests for the possibility of defining, for example, a ***Default printing temperature*** in the material definition and to avoid that the profile parameters overwrite this value. The problem is that the custom profile settings overwrite this data. The only solution I know is to edit the profile manualy via a text editor and delete the unnecessary parameter.

To avoid this issue, I've designed this Plugin to allows you to delete automaticaly in the active profile the parameters already defined in the material section of Cura. 

It also  allows you to delete in the active profile some parameters already defined. 

# How to use

![Menu](https://github.com/5axes/ProfilePlus/blob/main/wiki/menu.png)

First of all you must activate the profile you want to edit.

## Material Settings
Then use the function **Material Settings** to analyse the parameters of your profile then delete every parameters set in your current profile which are also present in the active Material settings. This Function gives to the possibility to test the settings parameters you have to remove in your profile to keep back the mechanism inherited from the material definition.

The list of the  parameters  present in the profile and in your Material Settings will be displayed in this windows :

![Analyse result](https://github.com/5axes/ProfilePlus/blob/main/wiki/message_test_settings.png)

Then you can use the button :

- **Remove Parameters** : Delete every parameters set in your current profile which are also present in the **active** Material settings.
- **Remove Materials Parameters** : Delete every parameters set in your current profile which are also present in the generic Machine Materials Profiles associated with the current machine.
- **Link Parameters** : Link the settings present in the Material definition with your current settings by using the **extruderValueFromContainer** instruction.

The list of the suppressed parameters will be displayed in a Cura message :

![Message](https://github.com/5axes/ProfilePlus/blob/main/wiki/message_material.png)


**! Be careful, the deletion is direct without the possibility to cancel the action !** So it is highly recommende to duplicate your current Profile before to modify it with this plugin.

![Duplicate](https://github.com/5axes/ProfilePlus/blob/main/wiki/duplicate.png)


Description of the available functions :
 
### Remove Parameters

**Remove Settings present in the material profile** to delete every parameters set in your current profile which are also present in the active Material settings.

The list of the suppressed parameters will be displayed in a Cura message :

![Message](https://github.com/5axes/ProfilePlus/blob/main/wiki/message_material.png)


### Remove Materials Parameters

Remove Settings present in the every material profiles to delete every parameters set in your current profile which are also present in the material definition associated with this machine.

### Link Parameters

Link the settings present in the Material definition with your current settings.

In this case the parameters are defined with the method **extruderValueFromContainer** in the profile definition (*.cfg files in the quality_changes folder).

	material_print_temperature = =extruderValueFromContainer(extruder_nr,"material_print_temperature",4)   

4 is in this case the material_container_index.

After this modification the modified parameter should appear as defined with the code **extruderValueFromContainer**.

![linked parameter](https://github.com/5axes/ProfilePlus/blob/main/wiki/linked_parameter.png)

After the modifications, the parameters are still visible in the list but should be listed as **Parameters with linked Definition**.

![List of linked parameters](https://github.com/5axes/ProfilePlus/blob/main/wiki/test_settings_link.png)


## Remove Settings

If you are an expert, you can also use the function **Remove Settings** to activate the windows where you will have every parameters set in your current profile.

![Reset](https://github.com/5axes/ProfilePlus/blob/main/wiki/reset.png)

Just uncheck the parameters you want to delete from the Profile and press the Button **Update current Profile parameters**

The list of the suppressed parameters will be displayed in a Cura message :

![Message](https://github.com/5axes/ProfilePlus/blob/main/wiki/message.png)

### Update from master profile template

Update the settings of your profile according to the parameters set in a Master Profile.  This Master Profile is defined in the parameter **Master Profile Template** in the **Experimental** section. of Cura.

![Master profile template](https://github.com/5axes/ProfilePlus/blob/main/wiki/master_profile_template.png)

### Discard or Keep Change

Call the Cura native **Discard or Keep Change** Function

![Discard or Keep Change](https://github.com/5axes/ProfilePlus/blob/main/wiki/discard_keep_change.png)


## [Analyse functions](https://github.com/5axes/ProfilePlus/wiki/Analyse-functions)

- View Custom Parameters : View the parameters defined by the user.
- View Active Material : View the parameters defined in the material definition
- View Machine Materials : View the parameters defined in the default machine materials
- View Active Profile : View the parameters defined in the active profile

