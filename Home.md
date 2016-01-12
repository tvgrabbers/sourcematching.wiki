#A description and syntax for the sourcematching.json file
##Tables only used on configure
###Name: source_channels  
 Since: 2.2.6  
 Syntax: A dict of all the source numbers each containing a dict of all the chanids containing the id for that source. All values should be strings  
 Description: This table creates the linking between the channels supplied on the various sources

###Name: channel_rename  
 Syntax:
 Since: 2.2.6  
 Description: 

###Name: channel_groups  
 Syntax:
 Since: 2.2.6  
 Description: 

###Name: group_order  
 Syntax:
 Since: 2.2.8  
 Description: 

###Name: channel_grouping  
 Syntax:
 Since: 2.2.6  
 Description: 

###Name: rtl_channellist  
 Syntax:
 Since: 2.2.6  
 Description: 

###Name: virtual_channellist  
 Syntax:
 Since: 2.2.9  
 Description: 

###Name: logo_source_preference  
 Syntax:
 Since: 2.2.8  
 Description: 

###Name: logo_names  
 Syntax:
 Since: 2.2.6  
 Description: 

##Tables used on both configure and regular runs
###Name: data_version
 Syntax: A string containing the current data version  
 Since: 2.2.6  
 Description: This is compared to the value in the users configuration. If it is higher, the warning messages for the higher numbers will be placed in the log file

###Name: warning_message_2/warning_message
 Syntax: A dict of version numbers each containing a list of strings/lines to be placed in the log for that version. Each line should be closed with a newline ('\n')  
 Since: 2.2.7/2.2.6  
 Description: 

###Name: program_version  
 Syntax: 
 Since: 2.2.6  
 Description: 

###Name: version_message  
 Syntax: 
 Since: 2.2.6  
 Description: 

###Name: user_agents  
 Syntax:
 Since: 2.2.6  
 Description: 

###Name: active_sources  
 Syntax:
 Since: 2.2.6  
 Description: 

###Name: prime_source_order  
 Syntax:
 Since: 2.2.6  
 Description: 

###Name: prime_source  
 Syntax:
 Since: 2.2.6  
 Description: 

###Name: prime_source_groups  
 Syntax:
 Since: 2.2.6  
 Description: 

###Name: empty_channels
 Syntax:
 Since: 2.2.6  
 Description: 

###Name: merge_into
 Syntax:
 Since: 2.2.8  
 Description: 

##Tables only used on regular runs
###Name: combined_channels_2/combined_channels  
 Syntax: 
 Since: 2.2.8/2.2.6  
 Description: 

###Name: groupslot_names
 Syntax:
 Since: 2.2.6  
 Description: 

###Name: no_genric_matching
 Syntax:
 Since: 2.2.8  
 Description: 

###Name: coutrytrans
 Syntax:
 Since: 2.2.6  
 Description: 

###Name: notitlesplit
 Syntax:
 Since: 2.2.6  
 Description: 

###Name: ttvdb_aliasses
 Syntax:
 Since: 2.2.6  
 Description: 

###Name: logo_provider
 Syntax:
 Since: 2.2.6  
 Description: 

