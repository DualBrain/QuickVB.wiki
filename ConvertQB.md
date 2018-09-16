# Converting QB to VB.NET

> !!!THIS PAGE IS A WORK-IN-PROGRESS!!!
> 
> At this point, it's more of a set of notes that will eventually be restructured into something more presentable as the QuickBasic.Compatibility library progresses toward completion.

Converting from QBasic / QB4.5 to VB.NET is not too complicated; however, there are definitely some differences and changes will be necessary.  This page will attempt to document notes related to converting code from QB to VB.NET.

These conversion notes assume that the QuickBasic.Compatibility library is being used.

## General

* All subroutine calls need to have parameters specified between parens.

## Keywords that "Don't Exist"

The following keywords are completely unavailable:

* $DYNAMIC
* $INCLUDE
* $STATIC
* CALL ABSOLUTE
* CALL INT86OLD, CALL INT86XOLD
* CALL INTERRUPT, CALL INTERUPTX
* CHAIN
* COMMON
* DATE$ (Statement)
* DECLARE
* DEF FN
  Usually pretty easy to translate by replacing with an actual function; I usually name the function the same as DEF defined.
* DEF SEG
* DEFtype
* GOSUB...RETURN
  This is a limitation of VB.NET; GOSUB just doesn't exist.
* IMP
* IOCTL
* IOCTL$
* KEY
* KEY(n) ON/OFF/STOP
* LET
* ON...GOSUB
* ON...GOTO
* OPTION BASE
* SHARED
* TIME$ (Statement)
* WIDTH LPRINT

## Keywords that "Don't Work"

The following keywords are "available"; however, they will not function due to (most likely) environment restrictions (ie. Microsoft Windows).  As such they are included in the library allowing the code to compile, but will (most likely) generate an exception when an attempt to execute.

* PEEK
* POKE

## Keywords that "Require Reformatting"

The following keywords require format changes in order to get working:

* LINE INPUT
* MID$ (Statement)
* [TYPE...END TYPE](TypeEndType)

