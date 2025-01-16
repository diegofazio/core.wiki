:back: [[Home]]    

* **hb_eol() *➜* cEndOfLineMarker**    
returns the platform/OS specific `EOL` (end of line marker, char or pair of chars).

* **hb_ExecFromArray( `<cFuncName>|<sFuncSymbol>|<bCodeBlock> [, aParams]` ) *➜* xResult**             
returns the result produced by execution of the function specified by `cFuncName` or `sFuncSymbol` or the  `bCodeBlock` code-block. The parameter `aParams` is array with parameters that is passed to and used by the executed function or code-block and must be of correct type and number needed for proper functioning, otherwise RTE occurs.     
e.g. `? hb_execFromArray( "Left", {"Hello world", 5} )` *➜* Hello      
also `? hb_execFromArray( @Left(), {"Hello world", 5} )` *➜* Hello      
but:  `? hb_execFromArray( @Val(), {2} )` *➜* RTE (runtime error!)  // passed {2} is a wrong type for Val(), had to be {"2"}.   
:information_source: See a very interesting/useful post about this function [**here.**](https://groups.google.com/d/msg/harbour-users/0NoR4k_KeRk/atud058yrwsJ)

* **hb_ExecMsg(`<sFuncSym>, <object>, [<params,...>]`) *➜* xResult**        
Executes `<sFuncSym>` with `<object>` set as QSELF() value. 

* **hb_EndObject() *➜* oSelf**          
(TODO!)

:back: [[Home]]   