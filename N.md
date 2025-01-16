Back to [[Home]]    
* **NetErr(`<lNewError>`) *➜* lError**       
Checks if a database command (like: `USE` , `APPEND` et.c.) has failed in a network operation. Optionally, sets error status to `<lNewError>`.\
NetErr() returns `.T.` when files cannot be opened due to shared access violation. It happens when a process opens a file in shared mode and then an attempt is made to open this same file in exclusive mode,
or when a file already opened in exclusive mode is attempted to be opened  in any other mode.

* **NetName() *➜* cWorkstationName**        

* **NextKey( `[<nInputMask>]` ) *➜* nInkeyCode**          
returns the value of the next key in the buffer without extracting it.

* **NoSnow(<lToggle>) *➜* NIL**        
('CGA', anyone?)

* **NToCDoW( `<nDayOfWeek>` ) *➜* cDay**         
returns the day name of `<nDayOfWeek>`. returns empty string on empty/invalid (not in range 1-7) `<nDayOfWeek>`.

* **NToCMonth( `<nMonth>` ) *➜* cMonth**       
the month name of `<nMonth>`. returns empty string on empty/invalid `<nMonth>` (e.g. not in range 1-12)

* **NumButtons() *➜* nButtons**      
returns the number of buttons that a mouse has! 
