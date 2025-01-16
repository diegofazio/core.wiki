Back to [[Home]]    
* **W2Bin( `<nNumber>` ) *➜* cBuffer**      
returns two bytes character string that contain `16-bit` encoded unsigned short integer (least significant byte first).

* **WaitPeriod( `[<nDelay>]` ) *➜* lNotElapsed**         
returns .T. , if the time span specified by `<nDelay>` has not elapsed. `<nDelay>` is the waiting period given in `1/100` of seconds. Values can range from 1 to 8.640.000 (one day).

* **__Wait( xPrompt ) *➜* cKeyPressed**        
undocumented function similar to WAIT command.

* **WClose() *➜* nNextWindowID**       

* **Week(`[<dDate>]`) -*➜* nWeekOfYear**           
returns a sequential week number that designates in which week of the year `<dDate>` lies.

* **WOpen( `<nTop>, <nLeft>, <nBottom>, <nRight>, [<lClear>]` ) *➜* nWindowID**     

* **Word( `<nDouble>` ) *➜* nInteger**         
returns integer in the range `-32767..32767`

* **WoY( `<dDate>, <lIso>` ) *➜* nWeek**     
returns the week number of the year for a given date. It returns ISO-based week number, i.e. in range `0..52`, by default (or passing TRUE as second parameter),  or in range `1..52` if `lIso` is FALSE.

* **WSelect( `[<nWindowID>]` ) *➜* nCurrentWindow**         

* **WSetShadow( `[<xNewColor>]` ) *➜* nOldColor**    





Back to [[Home]]    