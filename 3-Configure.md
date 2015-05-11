### Config file
There are two main config files:
* Global settings are defined in `data/global.yaml` 
* Custom settings are defined in a separate config-file. 
 
By default, the custom config-file is defined as `data/default.yaml`. You can define your own custom config-file `data/custom_config.yaml` and run it: `python runner.py custom_config.yaml`. Note that settings defined in the custom config-file will overide the settings in the global config-file.