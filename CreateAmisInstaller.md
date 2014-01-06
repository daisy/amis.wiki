# Create an installer for AMIS

##What you need

* [NSIS](http://nsis.sourceforge.net) or [Unicode NSIS](http://www.scratchpaper.com Unicode NSIS), with the following plugins:
    * [Registry](http://nsis.sourceforge.net/Registry_plug-in)
    * [LogEx](http://nsis.sourceforge.net/LogEx_plug-in)
    * [AccessControl](http://nsis.sourceforge.net/AccessControl_plug-in)
    * [ExecDos](http://nsis.sourceforge.net/ExecDos_plug-in)
* [Perl](http://www.activestate.com/Products/ActivePerl/) and the LibXML module.  This works for installing the LibXML module:

    ppm repo add http://theoryx5.uwinnipeg.ca/ppms/
    ppm install XML::LibXML

 * [An AMIS build](BuildingAmis)
 * [A build of the language pack](Creating a Language Pack) you want to include (if not English)
 * Get the latest VC 2005 redistributable package from Microsoft and save as `c:\devel\vcredist_x86.exe` (or alter `make-amis-installer.bat` to refer to wherever you've saved it).


## Steps 
 
1. Generate an NSI file: https://github.com/daisy-consortium/amis/blob/master/trunk/amis/installer/README
2. From the source code of AMIS, open `/amis/trunk/amis/installer/main/setup-amis3.nsi`
3. Edit these lines so they are specific to your machine:

    ;this is the path to your windows system 32 directory
    !define WIN32_DIR "c:\windows\system32"

    ;this is the path to your Application Data directory
    !define LOCAL_APP_DATA "C:\Documents and Settings\All Users\Application Data"

3. Run `make-amis-installer.bat` and include the name of the language pack, both by language ID and language name, and the filename for the HTML user guide.  E.g.: `make-amis-installer.bat eng-US "U.S. English" amishelp.html`

4. If there were no errors, you should have an exe file ready for distribution in the same directory as the scripts.

