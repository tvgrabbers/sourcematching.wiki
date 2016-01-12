#A description and syntax for the sourcematching.json file
##Tables only used on configure
###Name: source_channels  
 Since: 2.2.6  
 Syntax: A dict of all the source numbers each containing a dict of all the chanids containing the id for that source. All values should be strings  
 Description: This table creates the linking between the channels supplied on the various sources

###Name: 
 Syntax:
 Since: 2.2.6  
 Description: 

###Name: 
 Syntax:
 Since: 2.2.6  
 Description: 

###Name: 
 Syntax:
 Since: 2.2.6  
 Description: 

###Name: 
 Syntax:
 Since: 2.2.6  
 Description: 

###Name: 
 Syntax:
 Since: 2.2.6  
 Description: 

###Name: 
 Syntax:
 Since: 2.2.6  
 Description: 

###Name: 
 Syntax:
 Since: 2.2.6  
 Description: 

##Tables used on both configure and regular runs
###Name: data_version
 Syntax: A string containing the current data version  
 Since: 2.2.6  
 Description: This is compared to the value in the users configuration. If it is higher, the warning messages for the higher numbers will be placed in the log file

###Name: warning_message_2
 Syntax: A dict of version numbers each containing a list of strings/lines to be placed in the log for that version. Each line should be closed with a newline ('\n')  
 Since: 2.2.6  
 Description: 

###Name: 
 Syntax: 
 Since: 2.2.6  
 Description: 

###Name: 
 Syntax: 
 Since: 2.2.6  
 Description: 

##Tables only used on regular rubs
###Name: 
 Syntax: 
 Since: 2.2.6  
 Description: 

