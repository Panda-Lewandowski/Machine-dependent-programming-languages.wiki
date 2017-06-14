**IFIDN<S1>,<S2>** — истинно,если строки(любойтекст) S1 и S2совпадают. (ifIDeNtical) <br>
**IFDIF <S1>,<S2>** — истинно, если строки S1 и S2 различаются. (if DIFferent)<br>
<,> ­ не метасимволы, они обязательны.

```asm
SOMETHING MACRO 
  IFIDN <A>, <B>
       DISPLAY 'ЭТОНИКОГДАНЕВЫПОЛНИТСЯ'
       EXITM 
  ENDIF
... 
ENDM
```