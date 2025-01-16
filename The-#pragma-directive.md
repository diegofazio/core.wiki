
#### INTRODUCTION
This text explains what is and how to use the `#pragma` directive
with Harbour. Primarily, a `#pragma` directive gives control over the compiler's
command-line switches within source code. Besides this functionality, there are the so called [special pragmas](./The-%23pragma-directive#special-pragmas) which introduce some interesting build features, like f.e., incorporating/attaching text and/or binary data into executable, mixing C-code into .prg source files, et.c. 



#### WHAT IS
The `#pragma` is a directive used inside the source code in many compilers
to change the behavior of the compiler at compile time.


#### USAGE
Currently the `#pragma` directive can be used in two ways: 
 - the switch mode
 - and the command mode.

The syntax is:  
`#pragma <Expression>[=On/Off]` 
or
`#pragma -CompilerFlag[+|-]`

You can use both modes mixed in the same module and upper/lower case
without worry.

To enable or disable a command or a switch you simply do:
  
 |Command mode|Switch mode|
 |:------------|:----------
 #pragma \<CommandName>=On/Off |     #pragma \/\<SwitchName>+/-
 |Example:|Example: 
 #pragma DebugInfo=Off<br>/* Suppress debug info*/ | #pragma /B+<br>/* Add debug info from here */


#### IMPLEMENTATION

This is the list of the supported commands and switches:

 |Command |Switch|
 |:------------|:----------
 | #pragma AUTOMEMVAR =\<On/Off> | #pragma -a<+/->
 | #pragma DEBUGINFO           =\<On/Off> | #pragma -b\<+/->
 | #pragma DYNAMICMEMVAR       =\<On/Off> | #pragma -v\<+/->
 | #pragma ENABLEWARNINGS      =\<On/Off> | #pragma -w\<+/->
 | #pragma ESCAPEDSTRINGS      =\<On/Off>
 | #pragma EXITSEVERITY        =\<nLevel> | #pragma -es\<nLevel>
 | #pragma LINENUMBER          =\<On/Off> | #pragma -l\<+/->
 | #pragma NOSTARTPROC         =\<nLevel> | #pragma -n\<nLevel> (read-only)
 | #pragma PREPROCESSING       =\<On/Off> | #pragma -p\<+/->
 | #pragma SHORTCUT            =\<On/Off> | #pragma -z\<+/->
 | #pragma TEXTHIDDEN          =\<On/Off> |
 | #pragma TRACE               =\<On/Off> | #pragma -p+
 | #pragma WARNINGLEVEL        =\<nLevel> | #pragma -w\<nLevel>
 | #pragma TRACEPRAGMAS<br>               | This command shows pragma activity<br>at compile time when enabled.
 | #pragma RECURSELEVEL `<nIterations>`| This is the same as **`-r:<max>`** _command-line_ switch.<br>Sets the maximum number of pre-process iterations during the source code translation.


  The switches have the same behavior as the corresponding compiler ones
  and the commands are synonyms for the switches.\
  NOTE: You can use the abbreviated command mode by typing only the
        first eight chars.

#### EXAMPLES
```Harbour
// command mode pragma
#pragma linenumber=off 
// same pragma in switch mode
#pragma -l 
```
The above usage is the same as calling Harbour with the `-l` switch in the command-line,
but with the great benefit that if you forgot to pass the switch, it will
be used *anyway* and *always*, because it is included inside the source.
#

SPECIAL PRAGMAS
===============
  These pragmas allow to control the processing of `PRG` source within
the pre-processor. The special handling is done with a text enclosed
between the `'#pragma <type>'` and `'#pragma __endtext'`

### #pragma __text
Syntax:\
  `#pragma __text '|' [LineOutputCode] '|' [FinallyCode] '|' [StartupCode]`

  Every line of text is stringified using '[' and ']' markers and is
  passed to *'LineOutputCode'* using C `'%s'` formatting code. The result
  text is passed further to the syntax analyzer. The *'StartupCode'*
  is returned at the very beginning of processing. The *'FinallyCode'*
  is returned at the end. If *'LineOutputCode'* is omitted then all
  lines are ignored.

  For example, this pragma is used to implement `TEXT/ENDTEXT` command:
```Harbour
  #command TEXT => #pragma __text|QOut(%s)|QQOut()
  #command TEXT TO PRINTER => ;
           #pragma __text|QOut(%s)|__TextRestore()|__TextSave("PRINTER")
  #command TEXT TO FILE <file> => ;
           #pragma __text|QOut(%s)|__TextRestore()|__TextSave(<"file">)
 
  #xcommand TEXT INTO <v> => #pragma __text|<v>+=%s+hb_eol();<v>:=""
```

#
### #pragma __stream
Syntax:\
  `#pragma __stream '|' [JoinLineCode] '|' [EndingCode] '|' [StartingCode]`

  All lines are joined together. The result text is stringified and is
  appended to *'StartingCode'*. Finally the *'EndingCode'* is appended.
  The resulting text is returned for further syntax analysis.

  For example:
```Harbour
  #command TEXT TO VAR <var> => ;
           #pragma __stream|<var>:=%s

  #xcommand TEXT TO VAR <var> => #pragma __stream|<var>:=%s

  TEXT TO VAR v
  This is 'example' text with ''""[] embedded
  ENDTEXT
  ? v
```
  The above example is preprocessed into:
```Harbour
  v:=e"This is 'example' text with ''\"\"[] embedded\n"
  QOut( v )
```
  and at runtime the following is printed:\
  **This is 'example' text with ''""[] embedded**

#
### #pragma __cstream
Syntax:`
  `#pragma __cstream '|' [JoinLineCode] '|' [EndingCode] '|' [StartingCode]`

  This is similar to '#pragma __stream' with the additional conversion\
  of C-language `Esc` sequences e.g. `\n \t \r \b`

  For example:
```Harbour
   #command TEXT TO VAR <var> => ;
            #pragma __cstream|<var>:=%s

   #xcommand TEXT TO VAR <var> => #pragma __cstream|<var>:=%s

   TEXT TO VAR v
   This is 'example' text with ''""[] embedded and C-language\n sequence
   ENDTEXT
   ? v
```
  The above example is preprocessed into:
```Harbour
  v:=e"This is 'example' text with ''\"\"[] embedded and C-language\n sequence\n"
  QOut( v )
```
  and at runtime the following is printed:\
  **This is 'example' text with ''""[] embedded and C-language\
      new line sequence!**\
(note, in the above output, the line break, as a result of embedded `\n` sequence)

#
### #pragma __endtext
Syntax:\
  `#pragma __endtext`

  This pragma is used to *finish* the special processing defined with above mentioned pragmas:\
  `#pragma [__text | __stream | __cstream]`

  The following command is hardcoded in the preprocessor:
```Harbour
  #xcommand ENDTEXT => #pragma __endtext
```

#
### #pragma begindump ...  #pragma enddump
It is possible to encapsulate pure C-code into a Harbour .prg source file using a `begindump ... enddump` special #pragma pair!\
for example:
```Harbour
   PROCEDURE Main()

   // convert given acres to square meters
   ? Acre2Meter( 2.6 ) // -->  10521.83


   /*
     Encapsulated C-code that implements the function Acre2Meter()
   */
   #pragma begindump
   #include "hbapi.h"
   HB_FUNC( ACRE2METER ) /* Acres to Square Meters conversion */
   {	
      if( HB_ISNUM( 1 ) )
      {
         double dAcres = hb_parnd( 1 );
	 hb_retnd( dAcres * 4046.8564224 );
      }
      else
      {
         hb_errRT_BASE_SubstR( EG_ARG, 0, NULL, HB_ERR_FUNCNAME, HB_ERR_ARGS_BASEPARAMS );
      }
   }
   #pragma enddump
```
Please note that this method of mixing «Harbor» and «C»  code into same source file, is not encouraged by Harbour guru-developers and can hardly be considered a good programming practice! It's generally better to keep different languages code into separate files but exploiting this #prgama won't practically hurt the compiler. Harbour compiles happily the above sample and produces working executable. :-)

#
### #pragma RECURSELEVEL
Syntax:\
  `#pragma RECURSELEVEL <nNumberOfIterations>`

  This pragma sets the maximum number of pre-process iterations during
  the source code translation. The default value is 1024.
  This is the same as `-r:<max>` command-line switch

  For example:
```Harbour
  #pragma   RECURSELEVEL 2048
```
