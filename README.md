> [!CAUTION]
> A plain-language summary


# uLister

Version: **4.2.0.0**  

## About

A Total Commander plugin for viewing more than 500 file formats directly in Lister.  


## Supported formats

The plugin displays many of the formats used by popular programs such as Microsoft Office (Word, Excel, PowerPoint), OpenOffice and LibreOffice (Writer, Calc, Impress, Draw), Corel WordPerfect Office, IBM Lotus, Microsoft Outlook, Apple Mail, AutoCad and Microsoft Visio. These include:  

- formatted text documents and their templates: _.doc_, _.docx_, _.rtf_, _.dot_, _.dotx_, _.odt_, _.ott_, _.wpd_, etc.;
- spreadsheets and their templates: _.xls_, _.xlsx_, _.xlsb_, _.xlt_, _.xltx_, _.ods_, _.ots_, _.qpw_, etc.;
- presentations and their templates: _.ppt_, _.pptx_, _.odp_, _.otp_, _.shw_, etc.;
- email messages: _.msg_, _.eml_;
- Microsoft Outlook personal and offline data stores: _.pst_, _.ost_;
- databases: _.mdb_, etc.;
- engineering drawings: _.dwg_, _.dxf_;
- diagrams: _.vmd_ (Microsoft Visio 2003–2010);
- web pages: _.htm_, _.html_;
- archives:  
  - _.7z_ (except split);
  - _.cab_ (Microsoft Cabinet with MSZIP compression);
  - _.rar_ (except solid);
  - _.zip_ (and its variants _.apk_, _.jar_, _.xpi_, etc.);
  - _.tar_, _.gz_, etc.
- bitmap and vector images.

The full list is in the file `OutsideIn_8.5.7_Supported_File_Formats.pdf` and [on the Oracle website](https://docs.oracle.com/en/middleware/standalone/outsidein/8.5/oit-supported-fileformats/toc.htm).  


## Dependencies

The plugin uses the third-party libraries Oracle® Outside In Technology: Viewer Technology (hereinafter **OIT**).  

The OIT libraries use files from the Microsoft Visual C++ Redistributable libraries.  

The full technical description of the OIT libraries is given in the Oracle® Outside In Viewer Developer's Guide (hereinafter **OIVWR**). It is available [on the Oracle website](https://docs.oracle.com/en/middleware/standalone/outsidein/8.5/oivwr/index.html) (for version 8.5.8) and in the plugin repository, file [OIVWR 854.pdf](https://github.com/evgen0xb/uLister/blob/main/doc/OIVWR%20854.pdf).


## Installation

### Plugin

The latest version of the plugin can be downloaded from [github.com/evgen0xb/uLister/releases](https://github.com/evgen0xb/uLister/releases).  

1. Download the file `wlx-ulister.cab`.  
2. In the Total Commander window, double-click the downloaded file to start the installation.  
3. Follow the on-screen instructions.  

### Libraries

The OIT libraries can be downloaded from:  
[www.oracle.com/middleware/technologies/outside-in-technology-downloads.html](https://www.oracle.com/middleware/technologies/outside-in-technology-downloads.html).  

Recommended versions for Windows 11, 10, 8 and 7:  

- `oit-8.5.8.204-vw-win-x64.zip` for a 64-bit environment;
- `oit-8.5.7.243-vw-win-x32.zip` for a 32-bit environment.

Recommended versions for Windows XP x64 SP2 or Windows XP x86 SP3:  

- `oit-8.5.5.12-vw-win-x86-64.zip` for a 64-bit environment;
- `oit-8.5.5.12-vw-win-x86-32.zip` for a 32-bit environment.

1. Unpack the downloaded archives.
2. From the unpacked `redist` folder, copy:
   - the 64-bit files to the `redist64` folder (located in the plugin folder);
   - the 32-bit files to the `redist32` folder (in the same place).
3. If you are going to use the plugin on different versions of Windows, including the older Vista or XP, create the folders `XPdist64` and/or `XPdist32` and copy the corresponding files into them. See the section _Setup for several Windows versions_ for details.

Current versions of the Microsoft Visual C++ Redistributable libraries can be downloaded from the official [Microsoft](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170) page or from alternative sources, for example [github.com/abbodi1406/vcredist](https://github.com/abbodi1406/vcredist). Instead of the standard system-wide installation, it is enough to copy the files `msvcpN.dll`, `msvcrN.dll` and `vcruntimeN.dll` (if present) to the folders `redist64` and/or `redist32`, where `N` is the version number (for example, `msvcr140.dll`, etc.):  

- OIT 8.5.7 and 8.5.8 require VC++ 14.0 (`msvcp140.dll`, `msvcr140.dll` and `vcruntime140.dll`);
- OIT 8.5.5 requires VC++ 12.0 (`msvcp120.dll` and `msvcr120.dll`).



#### Setup for several Windows versions

Starting with version 4.0.0.6, uLister can be equipped with different versions of the OIT libraries for different versions of Windows. This can be useful when Total Commander is used in portable mode. For such cases, the libraries are loaded as follows:  

- during initialization, the plugin determines the Windows version;
- if the Windows version is lower than 7 (i.e. Vista or XP), the plugin looks for the libraries in the folders `XPdist64` and `XPdist32`, and if these do not exist, in the folders `redist64` and `redist32`;
- if the Windows version is 7 or higher, the search starts directly with the folders `redist64` and `redist32`.

So you can create 4 folders — `XPdist32`, `XPdist64`, `redist32`, `redist64` — and equip the plugin with 4 versions of the OIT libraries. Then, for example, the plugin will load the older libraries when started on Windows XP, and the newer ones when started on Windows 11.  

### Patch

> [!IMPORTANT]
> For the `optionsdir` setting to work (_see its description under "Section [ulister]"_), download the archive `OIT_DATA_PATH support.7z` from the page [github.com/evgen0xb/uLister/tree/main/OIT_DATA_PATH support](https://github.com/evgen0xb/uLister/tree/main/OIT_DATA_PATH%20support). Then:  
>  
> 1. Unpack the downloaded archive.
> 2. Copy the file `sccut.dll` to the folder `redist64` and/or `redist32` (depending on 64-bit or 32-bit), replacing the existing file.


## Settings

Because the plugin uses functions of third-party libraries, the settings of these functions are in fact accessed in two different ways: through the **plugin's ini file** and through the **library interface (right-click menu)**. The reason is as follows.

The OIT libraries come with their own interface for managing settings. However, not all settings are available through it. To fill this gap, the plugin provides its own separate way to manage settings — through the ini file.  

> [!IMPORTANT]
> **About the value `skip`**  
> If a setting in the plugin's ini file has the value `skip`, it is managed through the library interface. With any other value, it is managed through the plugin's ini file.  
>  
> **How the two ways interact**  
> The settings of some functions are available both from the library interface and through the plugin's ini file. If, while a document is displayed, the library interface is used to change a setting that is defined in the ini file (any value except `skip`), the change remains in effect until the current document is closed. When the next document is opened, the setting returns to the value specified in the ini file. See the descriptions of the ini file sections for examples.

### Right-click menu

In the libraries, the settings are accessed through a context menu that opens when you right-click while a document is displayed in the Lister window. The commands in this menu depend on the format of the displayed document.  

Changes made to settings in the right-click menu are written to a special folder `.oit`, so they can be kept between viewing sessions and applied each time Lister is opened.  

The location of the special folder `.oit` is controlled by the ini file setting `optionsdir` <i>(see its description under "Section [ulister]")</i>. The files in the `.oit` folder are binary and are not intended for manual editing.  

### Plugin INI file

The file is named `ulister.ini` and can be located in one of the following folders, in order of priority:  

1. The plugin folder.
2. The folder defined in the variable `%COMMANDER_INI%`.
3. The folder defined in the variable `%APPDATA%`.

The path to `ulister.ini` must not be longer than 260 characters (a Windows limitation), otherwise the plugin will not be able to access it.  

If the plugin does not find `ulister.ini` at startup, it creates the file in its own folder with the default settings.  

The settings in `ulister.ini` are changed by editing the file manually. If Total Commander was open during editing, it must be restarted for the changes to take effect, because the plugin reads the ini file at startup.  

The contents of `ulister.ini` are divided into three sections:  

1. `[ulister]` — settings for how the plugin works.
2. `[clipboard]` — settings for copying to the clipboard while viewing documents.
3. `[viewer]` — settings for how documents are displayed.

#### Section `[ulister]`

Settings for how the plugin works.  

<table>
    <tr>
        <th>Key</th>
        <th>Values</th>
        <th colspan=2>Description</th>
    </tr>
    <tr>
        <td><tt>keepinmemory</tt></td>
        <td><tt>0</tt><br>
            <tt>1</tt> <sup>(default)</sup></td>
        <td colspan=2>— do not unload the OIT libraries from memory each time the viewer window is closed. This shortens document loading time but increases memory usage.</td>
    </tr>
    <tr>
        <td><tt>noloadtypes</tt></td>
        <td><tt><i>list</i></tt></td>
        <td>— formats the plugin must not open</td>
        <td rowspan=4><tt><i>list</i></tt> — four-digit format codes with a separator between them:<br><br>
            <ul><li>the format codes and their descriptions are listed in the file <i>formats.txt</i>;
                <li>any character other than a digit can be the separator, for example a comma or a space;
                <li>if a list of allowed formats is used, the list of forbidden formats is ignored.</ul>
            The file <i>formats.txt</i> can be created by clicking the button in the "File Information" window (opened with <kbd>Ctrl</kbd>+<kbd>I</kbd>, <i>see the section Keyboard shortcuts for details</i>).</td>
    </tr>
    <tr>
        <td><tt>onlyloadtypes</tt></td>
        <td><tt><i>list</i></tt></td>
        <td>— formats the plugin is allowed to open</td>
    </tr>
    <tr>
        <td><tt>nopreviewtypes</tt></td>
        <td><tt><i>list</i></tt></td>
        <td>— formats for which thumbnails must not be shown</td>
    </tr>
    <tr>
        <td><tt>onlypreviewtypes</tt></td>
        <td><tt><i>list</i></tt></td>
        <td>— formats for which thumbnails are allowed</td>
    </tr>
    <tr>
        <td><tt>optionsdir</tt></td>
        <td><tt><i>path</i></tt></td>
        <td colspan=2>— path to the location of the special folder <tt>.oit</tt> (used internally by the OIT libraries, <i>see the section Right-click menu for details</i>):<br><br>
            <ul><li>environment <tt>%variables%</tt> are supported;
                <li>the path must not be longer than 260 characters (a Windows limitation).</ul>
                For this key to work, you need to download and use the patched version of the library <tt>sccut.dll</tt> <i>(see the section Installation for the link)</i>.
                <br><br>If the key is not specified, <tt>.oit</tt> is created as designed in the libraries. In this case, <tt>.oit</tt> will be created in one of the following folders, in order of priority:<br><br>
            <ol><li>in <tt>%APPDATA%</tt>;
                <li>in <tt>%LOCALAPPDATA%</tt>;
                <li>in the folder with the libraries.</ol></td>
    </tr>
    <tr>
        <td><tt>mwhscrollinvert</tt></td>
        <td><tt>on</tt> <sup>(default)</sup><br>
            <tt>off</tt></td>
        <td colspan=2>
            — invert horizontal scrolling with the mouse wheel.</td>
    </tr>
    <tr>
        <td><tt>tooltipsdelayms</tt></td>
        <td><i>milliseconds</i></td>
        <td colspan=2>
            — how long the tooltip is displayed (<i>when switching modes with</i> <kbd>Ctrl</kbd>+<kbd>M</kbd> / <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>M</kbd>, <i>and when reloading with</i> <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>R</kbd>, <i>see the section Keyboard shortcuts for details</i>).
            <br><br>Default: <tt>3000</tt>.</td>
    </tr>
    <tr>
        <td><tt>tooltipstransparency</tt></td>
        <td><i>from</i> <tt>0</tt> <i>to</i> <tt>255</tt> <i>inclusive</i></td>
        <td colspan=2>
            — transparency of the tooltip <i>(see above)</i>:<br><br>
            <ul><li><i>transparency is only used on Windows 8 and higher, so as not to burden older systems</i>;
                <li>default: <tt>244</tt>;
                <li><tt>-1</tt> — turn transparency off.</ul></td>
    </tr>
</table>


#### Section `[clipboard]`

Settings for copying to the clipboard while viewing documents.  


> [!IMPORTANT]
> **How this interacts with the right-click menu**  
> Some of the settings in this section can also be changed through the right-click menu → Options → Clipboard... → Clipboard options dialog. This interacts with the values in the ini file as follows.  
>  
> If any value except `skip` is selected in the ini file and you change it through the right-click menu, the new value remains in effect only until the current document is closed. When the next document is opened, the value from the ini file is applied.
> 
> If the value `skip` is selected in the ini file, a change made in the right-click menu is saved after the current document has been viewed and is applied to subsequent documents.


<table>
    <tr>
        <th>Key</th>
        <th>Values</th>
        <th colspan=2>Description</th>
    </tr>
    <tr>
        <td><tt>ascii</tt></td>
        <td><tt>skip</tt> <sup>(default)</sup><br>
            <tt>on</tt><br>
            <tt>off</tt></td>
        <td>— copy text in a non-Unicode encoding supported by the OS</td>
        <td rowspan=8 width=35%>
            <ul>Description of the values:<br><br>
                <li><tt>skip</tt><br>
                    manage the setting through the right-click menu (→ Options → Clipboard…)
                <li><tt>on</tt><br>
                    enable copying in the specified format
                <li><tt>off</tt><br>
                    disable copying in the specified format
            </ul>
        <br>The recommended value for all these keys (especially <tt>unicode</tt>) is <tt>on</tt>.
        <sub><br><br><i>Described in OIVWR: section A.10.10 SCCID_TOCLIPBOARD.</i></sub></td>
    </tr>
    <tr>
        <td><tt>rtf</tt></td>
        <td><tt>skip</tt> <sup>(default)</sup><br>
            <tt>on</tt><br>
            <tt>off</tt></td>
        <td>— copy text with formatting (Rich Text Format)</td>
    </tr>
    <tr>
        <td><tt>unicode</tt></td>
        <td><tt>skip</tt> <sup>(default)</sup><br>
            <tt>on</tt><br>
            <tt>off</tt></td>
        <td>— copy text in Unicode.
            <br><br><sup>ℹ️ <i>In the OIT libraries this option was off by default, which produced garbled text when copying Unicode characters.</i></sup></td>
    </tr>
    <tr>
        <td><tt>bitmap</tt></td>
        <td><tt>skip</tt> <sup>(default)</sup><br>
            <tt>on</tt><br>
            <tt>off</tt></td>
        <td>— copy bitmap images in the Windows Bitmap format</td>
    </tr>
    <tr>
        <td><tt>windib</tt></td>
        <td><tt>skip</tt> <sup>(default)</sup><br>
            <tt>on</tt><br>
            <tt>off</tt></td>
        <td>— copy images in the Windows Device Independent Bitmap format</td>
    </tr>
    <tr>
        <td><tt>metafile</tt></td>
        <td><tt>skip</tt> <sup>(default)</sup><br>
            <tt>on</tt><br>
            <tt>off</tt></td>
        <td>— copy vector images in the Windows Metafile format</td>
    </tr>
    <tr>
        <td><tt>palette</tt></td>
        <td><tt>skip</tt> <sup>(default)</sup><br>
            <tt>on</tt><br>
            <tt>off</tt></td>
        <td>— copy color in the Windows Palette format</td>
    </tr>
    <tr>
        <td><tt>dragdrop</tt></td>
        <td><tt>skip</tt> <sup>(default)</sup><br>
            <tt>on</tt><br>
            <tt>off</tt></td>
        <td>— copy using drag-and-drop.
            <br><br><sub>⭐ <i>This setting is only available in the ini file.</i></sub>
                <sub><br><i>Described in OIVWR: section A.10.6 <tt>SCCID_OLEFLAGS</tt>.</i></sub></td>
    </tr>
    <tr>
        <td><tt>spreadsheet</tt></td>
        <td><tt>skip</tt> <sup>(default)</sup><br>
            <tt>rtf</tt><br>
            <tt>tabs</tt><br>
            <tt>optimizedtabs</tt></td>
        <td colspan=2 rowspan=2>— format for copying cells from spreadsheets and databases.<br><br>
            <ul>Description of the values:<br><br>
                <li><tt>skip</tt><br>
                    manage the setting through the right-click menu
                <li><tt>rtf</tt><br>
                    copy with text and table formatting (Rich Text Format)
                <li><tt>tabs</tt><br>
                    copy as plain text, with tab characters as cell separators
                <li><tt>optimizedtabs</tt><br>
                    like <tt>tabs</tt>, but skip empty cells
            </ul>
        <sub><br><i>Described in OIVWR: sections A.4.8 <tt>SCCID_SSCLIPBOARD</tt> and A.4.1 <tt>SCCID_DBCLIPBOARD</tt>.</i></sub>
        </td>
    </tr>
    <tr>
        <td><tt>database</tt></td>
        <td><tt>skip</tt> <sup>(default)</sup><br>
            <tt>rtf</tt><br>
            <tt>tabs</tt><br>
            <tt>optimizedtabs</tt></td>
    </tr>
</table>


#### Section `[viewer]`

Settings for how documents are displayed.


> [!IMPORTANT]
> **How this interacts with the right-click menu**  
> Some of the settings in this section can also be changed through the right-click menu → View and Size submenus. This interacts with the values in the ini file as follows.  
>  
> If any value except `skip` is selected in the ini file and you change it through the right-click menu, the new value remains in effect only until the current document is closed. When the next document is opened, the value from the ini file is applied.
> 
> If the value `skip` is selected in the ini file, a change made in the library interface is saved after the current document has been viewed and is applied to subsequent documents.

<table>
    <tr>
        <th>Key</th>
        <th>Values</th>
        <th colspan=2>Description</th>
    </tr>
    <tr>
        <td><tt>wpdisplaymode</tt></td>
        <td><tt>skip</tt> <sup>(default)</sup><br>
            <tt>draft</tt><br>
            <tt>normal</tt><br>
            <tt>preview</tt><br>
            <tt>weblayout</tt></td>
        <td>display mode for formatted text documents (<i>.docx</i>, <i>.odt</i>, <i>.wpd</i>, etc.)</td>
        <td rowspan=3>
            <ul>Description of the values:<br><br>
                <li><tt>skip</tt><br>
                    manage the setting through the right-click menu (→ View)
                <li><tt>draft</tt>
                    <ul><li>draft display, the document's original formatting is ignored;
                        <li>graphics and other auxiliary elements are not displayed;
                        <li>the display font is set through the right-click menu → Options → Display → Default font.</ul>
                <li><tt>normal</tt>
                    <ul><li>the document's original formatting;
                        <li>no division into pages (as in a browser);
                        <li>no page size settings;
                        <li>the font size is adjusted through the right-click menu → Font size.</ul>
                <li><tt>preview</tt>
                    <ul><li>the document's original formatting;
                        <li>the text is divided into pages (as when printing);
                        <li>the page size is controlled by the <tt>*fitmode</tt> keys <i>(see below)</i>.</ul>
                <li><tt>weblayout</tt>
                    <ul><li>the document's original formatting;
                        <li>no division into pages (as in a browser);
                        <li>the page size is controlled by the <tt>*fitmode</tt> keys <i>(see below)</i>.</ul>
            </ul>
            <sub><br><i>Described in OIVWR: section A.7.2 <tt>SCCID_WPDISPLAYMODE</tt> / <tt>SCCID_HTMLDISPLAYMODE</tt> / <tt>SCCID_EMAILDISPLAYMODE</tt>.</i></sub>
        </td>
    </tr>
    <tr>
        <td><tt>htmldisplaymode</tt></td>
        <td><tt>skip</tt> <sup>(default)</sup><br>
            <tt>draft</tt><br>
            <tt>normal</tt><br>
            <tt>preview</tt><br>
            <tt>weblayout</tt></td>
        <td>display mode for web pages (<i>.html</i>)</td>
    </tr>
    <tr>
        <td><tt>emaildisplaymode</tt></td>
        <td><tt>skip</tt> <sup>(default)</sup><br>
            <tt>draft</tt><br>
            <tt>normal</tt><br>
            <tt>preview</tt><br>
            <tt>weblayout</tt></td>
        <td>display mode for email messages (<i>.msg</i>, <i>.eml</i>)</td>
    </tr>
    <tr>
        <td><tt>spreadsheetdisplaymode</tt></td>
        <td><tt>skip</tt> <sup>(default)</sup><br>
            <tt>draft</tt><br>
            <tt>normal</tt><br>
            <tt>normalhidden</tt></td>
        <td>display mode for spreadsheets (<i>.xlsx</i>, <i>.ods</i>, <i>.qpw</i>, etc.)</td>
        <td>
            <ul>Description of the values:<br><br>
                <li><tt>skip</tt><br>
                    manage the setting through the right-click menu
                <li><tt>draft</tt><br>
                    draft view of the document in a single font of one size, without graphics, etc.
                <li><tt>normal</tt><br>
                    display without restrictions
                <li><tt>normalhidden</tt><br>
                    like <i>normal</i>, but also display hidden rows and columns
            </ul>
        <sub><i>Described in OIVWR: sections A.4.9 <tt>SCCID_SSDRAFTMODE</tt> and A.4.19 <tt>SCCID_SSSHOWHIDDENCELLS</tt>.</i></sub>
        </td>
    </tr>
    <tr>
        <td><tt>webprevwpfitmode</tt></td>
        <td><tt>skip</tt> <sup>(default)</sup><br>
            <tt>original</tt><br>
            <tt>width</tt><br>
            <tt>window</tt></td>
        <td>page size of formatted text documents (<i>.docx</i>, <i>.odt</i>, etc.) in the <tt>preview</tt> and <tt>weblayout</tt> modes</td>
        <td rowspan=3>
            <ul>Description of the values:<br><br>
                <li><tt>skip</tt><br>
                    manage the setting through the right-click menu (→ Size)
                <li><tt>original</tt><br>
                    in <tt>preview</tt> mode — the page size defined in the document
                <li><tt>width</tt><br>
                    in <tt>preview</tt> mode — the page width fits the window width
                <li><tt>window</tt>
                    <ul><li>in <tt>preview</tt> mode — the longer side of the page fits the window;
                        <li>in <tt>weblayout</tt> mode — the page width fits the window width.</ul>
            </ul>
            ⚠️ Because of a bug in the OIT libraries, Total Commander must be restarted twice for these settings to be applied correctly. You can also use <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>R</kbd> <i>(see the section Keyboard shortcuts for details)</i>.
          <sub><br><br><i>Described in OIVWR: section A.7.3 <tt>SCCID_WPFITMODE</tt> / <tt>SCCID_HTMLFITMODE</tt> / <tt>SCCID_EMAILFITMODE</tt>.</i></sub>
        </td>
    </tr>
    <tr>
        <td><tt>webprevhtmlfitmode</tt></td>
        <td><tt>skip</tt> <sup>(default)</sup><br>
            <tt>original</tt><br>
            <tt>width</tt><br>
            <tt>window</tt></td>
        <td>size of web pages (<i>.html</i>) in the <tt>preview</tt> and <tt>weblayout</tt> modes</td>
    </tr>
    <tr>
        <td><tt>webprevemailfitmode</tt></td>
        <td><tt>skip</tt> <sup>(default)</sup><br>
            <tt>original</tt><br>
            <tt>width</tt><br>
            <tt>window</tt></td>
        <td>page size of email messages (<i>.msg</i>, <i>.eml</i>) in the <tt>preview</tt> and <tt>weblayout</tt> modes</td>
    </tr>
    <tr>
        <td><tt>vectorfitmode</tt></td>
        <td><tt>skip</tt> <sup>(default)</sup><br>
            <tt>best</tt><br>
            <tt>original</tt><br>
            <tt>window</tt><br>
            <tt>height</tt><br>
            <tt>width</tt><br>
            <tt>stretch</tt></td>
        <td>scaling of vector images relative to the viewer window
            <br><br>
            <sub>ℹ️ <i>Formats such as Macintosh Pict can contain both vector and bitmap graphics. In the OIT libraries, however, they are processed by the vector engine.</i></sub></td>
        <td rowspan=2>
            <ul>Description of the values:<br><br>
                <li><tt>skip</tt><br>
                    manage the setting through the right-click menu (→ Size)
                <li><tt>best</tt><br>
                    <ul><li>if the image is larger than the window, fit the image to the window;
                        <li>if the image is smaller than the window, display it at its original size.</ul>
                <li><tt>original</tt><br>
                    vector images are displayed at one pixel per unit of their coordinate system, bitmap images pixel for pixel; the window size is ignored.
                <li><tt>window</tt><br>
                    the image is stretched to fill as much of the window as possible while keeping its aspect ratio
                <li><tt>height</tt><br>
                    the image is stretched so that its height fits the window height, but its width may not fit
                <li><tt>width</tt><br>
                    the image is stretched so that its width fits the window width, but its height may not fit
                <li><tt>stretch</tt><br>
                    <ul><li>the image is stretched to fill the window, ignoring its aspect ratio;
                        <li><sup>⚠️</sup>although this option is provided for both types of images, it actually has no effect on bitmap images.</ul>
                <li><tt>imagesize</tt><br>
                    <i>bitmap images only</i>: display at print size
            </ul>
          <sub><br><i>Described in OIVWR: sections A.5.11 <tt>SCCID_VECFITMODE</tt>, A.5.4 <tt>SCCID_BMPFITMODE</tt>.</i></sub>
        </td>
    </tr>
    <tr>
        <td><tt>bitmapfitmode</tt></td>
        <td><tt>skip</tt> <sup>(default)</sup><br>
            <tt>best</tt><br>
            <tt>original</tt><br>
            <tt>window</tt><br>
            <tt>height</tt><br>
            <tt>width</tt><br>
            <tt>stretch</tt><sup>⚠️</sup><br>
            <tt>imagesize</tt></td>
        <td>scaling of bitmap images relative to the viewer window</td>
    </tr>
</table>


## Keyboard shortcuts

Keyboard shortcuts are mainly handled by the OIT libraries. What a shortcut does depends on the document type and the viewing mode.  

<table>
    <tr>
        <th>Shortcut</th>
        <th colspan=2>Action / Notes</th>
    </tr>
    <tr>
        <td><kbd>Ctrl</kbd>+<kbd>F</kbd>,<br>
            <kbd>F7</kbd></td>
        <td colspan=2>open the Lister search dialog.<br><br>
            Case-insensitive search is supported.<br>
            Search is not available in all formats.</td>
    </tr>
    <tr>
        <td><kbd>F3</kbd>  /<br>
            <kbd>Shift</kbd>+<kbd>F3</kbd></td>
        <td colspan=2>find next/previous (<i>SEARCHFORWARD</i> / <i>SEARCHBACK</i>); the search text is taken from the last entry in the history of the Lister search dialog</td>
    </tr>
    <tr>
        <td><kbd>Ctrl</kbd>+<kbd>+</kbd>  /<br>
            <kbd>Ctrl</kbd>+<kbd>-</kbd>,<br>
            <kbd>Ctrl</kbd>+ <i>mouse wheel</i></td>
        <td colspan=2>zoom in/out
            <br><i>(with older versions of OIT, for example 8.5.5.12 for Win XP, zooming does not work in all viewing modes)</i></td>
    </tr>
    <tr>
        <td><kbd>Ctrl</kbd>+<kbd>NUM*</kbd>,<br>
            <kbd>Ctrl</kbd>+<kbd>0</kbd>,<br>
            <kbd>Ctrl</kbd>+ <i>middle mouse button</i></td>
        <td colspan=2>reset zoom to 100%</td>
    </tr>
    <tr>
        <td><kbd>Shift</kbd>+ <i>mouse wheel</i></td>
        <td colspan=2>(<i>also a separate horizontal mouse wheel</i>)<br>horizontal scrolling</td>
    </tr>
    <tr>
        <td><kbd>Ctrl</kbd>+<kbd>PgDn</kbd><br>
            <kbd>Ctrl</kbd>+<kbd>PgUp</kbd></td>
        <td colspan=2>switch between sheets in databases and spreadsheets</td>
    </tr>
    <tr>
        <td><tt>PgDn</tt> / <tt>PgUp</tt>,<br>
            <i>cursor keys</i>,<br>
            <i>mouse wheel</i></td>
        <td colspan=2>switch slides in presentations</td>
    </tr>
    <tr>
        <td rowspan=5><kbd>Ctrl</kbd>+<kbd>M</kbd>  /<br>
            <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>M</kbd>,<br>
            <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+ <i>mouse wheel</i></td>
        <tr>
            <td><i>for formatted text documents, email messages and web pages</i>:
                <br>switch between viewing modes:
                <br>draft → normal → preview → weblayout</td>
            <td rowspan=4 width=35%>When you switch between these modes, a tooltip shows the name of the current mode. The appearance of the tooltip is controlled by the settings <i>tooltipsdelayms</i> and <i>tooltipstransparency</i> in the section <i>ulister</i> <i>(see above for details)</i>.</td>
        </tr>
        <tr>
            <td><i>for spreadsheets</i>:
                <br>switch between viewing modes:
                <br>draft → normal → normalhidden</td>
        </tr>
        <tr>
            <td><i>for archives</i>:
                <br>change the sort order:
                <br>none → name → size → date</td>
        </tr>
        <tr>
            <td><i>for bitmap images</i>:
                <br>rotate by 90 degrees</td>
        </tr>
    </tr>
    <tr>
        <td><kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>R</kbd></td>
        <td>reload the settings from the ini file (some of them may take effect immediately)</td>
        <td>A tooltip confirms the reload <i>(see above)</i>.</td>
    </tr>
    <tr>
        <td><kbd>Ctrl</kbd>+<kbd>I</kbd></td>
        <td colspan=2>open the "File Information" window with selected technical details about the file being viewed.
            <br><br>The button at the bottom of the window creates the file <tt>formats.txt</tt> with a list of the codes and descriptions of the formats supported by the connected version of the OIT libraries. The file <i>formats.txt</i> is used with the keys <i>(no/only)loadtypes</i> and <i>(no/only)previewtypes</i> in the section <i>ulister</i> <i>(see above for details)</i>.</td>
    </tr>
</table>

In documents of some formats, a selected block can be copied to the clipboard or dragged with the mouse.  

When you view the contents of files such as _.zip_, _.cab_, _.pst_, etc. (simple containers), double-clicking a file name unpacks the file to a temporary folder and opens it in a new Lister window.  

When you view email messages, a single click on a link to an attached file unpacks it to a temporary folder and opens it in a new Lister window. The file gets an arbitrary name and the extension _.tmp_. The same happens with embedded images when you double-click them.  

<sup>ℹ️</sup> _For non-graphical documents, zooming is only done by changing the font size. In some cases this slightly disrupts the document's formatting, which is still better than nothing at all. Full zooming for non-graphical documents was never implemented in the OIT libraries, and it seems that the mouse message interface for zooming and horizontal scrolling was in fact deliberately restricted in the code to avoid display artifacts._  


## Building it yourself

To edit the project's source code in modern versions of Visual Studio, use the file `vs2015.sln`.  
To compile the project into compact code with Windows XP 32/64 support using Visual Studio 2005 (the Pro version is needed for x64), use the file `vs2005.sln`.  
To create the file `wlx-ulister.cab`, which installs the plugin in Total Commander automatically, use the script `MAKECAB.CMD`.  


## License

The plugin is provided as is, without any warranty, under the GPLv3 license.  

© 2011 Egor Vlaznev  
© 2016 Michael Loster (aka milo1012)  
© 2024 Marek Jasinski (aka Marek)  
© 2024 Vogelbacher Andreas (aka avogelba)  
© 2026 evgen\_b (aka evgen\_b)  

README_RU.MD design 🄯 2026 yozhic  

The third-party OIT libraries required for the plugin to work fully are available under the [Oracle Technology Network License Agreement](https://www.oracle.com/downloads/licenses/standard-license.html)  
Outside In Viewer © 1991, 2026 Oracle®  

[Additional permission under Section 7 of the GPLv3 license](https://github.com/microsoft/WindowsAppSDK/discussions/3511#discussioncomment-10121323):  

> As an exception, the copyright holders of this software permit linking this product with the Microsoft Visual C++ Redistributable and Windows SDK libraries (and their derivative versions) and distributing the result.

The plugin's source code is available at [github.com/evgen0xb/uLister](https://github.com/evgen0xb/uLister).  

## History

### Old versions

```
1.0.0 (20.01.2011)
Initial release

1.0.1 (21.01.2011)
All dll now load dynamically, older Total Commander version and another programs that use wlx plugin now supported.
Added attachments support for Total Commander 7.50 and higher

1.0.2 (21.01.2011)
Attachments support now really work for Total Commander 7.50 and higher.
Automatic saving option on exit.

1.0.3 (21.01.2011)
Fixed serious bug introduced in 1.0.2 version
New option in oilister.ini allow keep Outside In Viewer library in memory, it reduce document load time but increase memory consumption.

1.0.4 (22.01.2011)
Fixed vertical scroll.
Added horizontal scroll, if your mouse support it.
Added zoom hotkey: Ctrl +/- or mouse scroll
Fixed search, Shift F3 now works.

1.1.0 (29.01.2011)
Fixed critical bug: vector image loading now working stable.
Fixed html navigation.
Added ListGetPreviewBitmap,ListGetPreviewBitmapW

1.2.0 (03.02.2011)
Added content plugin function for search files contain the specified text.

1.2.1 (03.02.2011)
Content plugin speed dramatically increased.

1.3.0 (09.02.2011)
Added conversion feature, you can convert files to txt,pdf,html,mhtml.

1.4.0 (17.02.2011)
Fixed many bugs in conversion routine(Unicode + Save file dialog).
Fixed dynamic library loading function (Now unicode).
Added conversion to jpeg 2000,jpeg,tiff,png,gif,bmp.
Added position saving feature.
Ini parser now accept only UTF-8 file and can work with unicode filenames.

2.0.0 (02.03.2011)
Added toolbar
Added context menu items
Fixed display unicode file name in lister window title
Fixed ini parser

2.5.0 (17.03.2011)
Added options dialog
Fixed many bugs

2.6.0 (18.03.2011)
Added wcx compatiblity for Document Converter, now it can convert many file at once
Fixed bugs

3.0.0 (29.03.2011)
Added tabs
Added bookmarks browser
Added converters options
Added filetypes filter in options dialog
Fixed many bugs

3.0.1 (31.03.2011)
Tabs removed

3.0.2 (8.04.2011)
Quick view mode fix
Window resize fix

4.0.0 (September 20, 2011)
Removed all untrusted code, keep only the basic file viewing functions.
Added x64 support.
```

### New versions

```
2016-06-01 4.0.0.1 (Fork by Michael Loster (aka milo1012), author of plugins _RegXtract.wcx_ and _PCREsearch.wdx_.)
Changed external search for Oracle libraries:
Previously: First, search for files in the plugin directory, then in the redist subdirectory
Now: No longer search for files in the plugin directory; searching for 32-bit libraries only in the redist32 subdirectory and 64-bit libraries only in the redist64 subdirectory.

2024-06-18 4.0.0.2 (Fork by Marek Jasinski (aka Marek))
https://freecommander.com/forum/viewtopic.php?p=42993
Added Delphi 12 fix to support FreeCommander 909 and higher.
Changes to the external Oracle library search again,
search steps:
1. Initially, as in the previous version, there were 32-bit libraries in the redist32 subdirectory and 64-bit libraries in the redist64 subdirectory
(then compatibility with versions up to and including 4.0.0.0 was added, i.e.)
2. If they aren't there, then search in the plugin directory
3. If they aren't there either, then search in the "redist" subdirectory
(This method was suitable for the transitional version at the time, but is no longer relevant)

2024-10-09 4.0.0.3 (Fork by avogelba)
https://github.com/avogelba/uLister
(!) This version inherits from 4.0.0.1 and doesn't contain any fixes from version 4.0.0.2.
(!) It was created to build in Visual Studio 2022, and PlatformToolset v143 does not contain code for Windows XP.
To compile the project, you must add the Oracle and Total Commander SDKs.
(!) This project is configured incorrectly for generating 32-bit code.
Added original files from Egor Vlaznev with an (outdated) plugin description (html), etc.
As it turns out, unused macros still remained in the project properties, making the code very difficult to understand.
Added:
    - In the new version of VS2022, using C legacy functions leads to compilation errors, so bypass directives have been added
    - Minor fix to the search functionality to align with the modern Oracle API
Therefore, this code contains the maximum number of regressions (with an exclamation mark).

2026-03-14 4.0.0.4 (Fork by evgen_b)
It so happens that the files from version 4.0.0.3 https://github.com/avogelba/uLister were used as a basis

Plugin initialization has been completely rewritten
    - Buffer expansion error when parsing ulister.ini have been fixed
    - Clear steps for searching for the ulister.ini file: first in the plugin directory; if it's not there, then in the Wincmd.ini directory;
        if it's not there either, then in %APPDATA% (the original algorithm did not match the description, and the search priority was reverse direction)
    - The path to ulister.ini will also be ignored if it contains more than 260 characters (Windows limitation)
    - Detailed, human-readable error messages to make it clear what is being loaded and from where
    - Fixed a regression in 4.0.0.3 - it was impossible to build a correct 32-bit file
    - Added vs2005 template for generating compact 32-bit code
    - Added modified the sccut.dll version from oit-8.5.8.204-vw-win-x64.zip to dynamically obtain the OIT_DATA_PATH parameter at runtime
    - Removed dead source file

2026-03-15
    - Added modified the sccut.dll version from oit-8.5.7.243-vw-win-x32.zip (latest 32-bit) to dynamically obtain the OIT_DATA_PATH parameter at runtime

2026-03-16
    - Added modified the sccut.dll version from oit-8.5.5.12-vw-win-x86-32.zip for WinXP SP3 x86
    and version from oit-8.5.5.12-vw-win-x86-64.zip for SP2 x64 to dynamically obtain the OIT_DATA_PATH parameter at runtime

2026-03-18
    - Now compiles in both x86 and x64 targets for VS2005 to reach most compact code;
    - Preprocessor macros have been brought into uniformity; unused macros removed from project properties
    - Regression fix in 4.0.0.3: Returned compatibility with Delphi 12 to support FreeCommander 909 and higher (from the 4.0.0.2 branch)

2026-03-19
    - Added a template for VS2015.
Use the vs2015.sln file to edit project source code in modern versions of Visual Studio.
Use the vs2005.sln file to compile the project to reach most compact code with Windows XP 32/64 support using Visual Studio 2005.
    - A readme_ru.txt file has been created describing the current version of the plugin.

2026-03-20
    - Added the CLEAN.CMD script to clean the project of Visual Studio activity.
    - Fixed a typo in the sccut.dll patch for oit-8.5.5.12-vw-win-x86-32.zip - incorrect handling of OIT_DATA_PATH longer than 260 characters
    - For very old versions of Windows XP, likely SP0, the following sccut.dll patches have been added:
        oit-8.3.5-vw-win-x86-32.zip
        oit-8.4.1-vw-win-x86-32.zip
        oit-8.4.1-vw-win-x86-64.zip
    - Added the pluginst.inf and ulister.ini config examples

2026-03-21
    - Added the MAKECAB.CMD script to create an automatic installation file plugin wlx-ulister.cab for Total Commander.
    - A readme_en.txt file has been created

2026-03-22
    https://github.com/evgen0xb/uLister

2026-03-31 4.0.0.5 (Fork by evgen_b)
    - Implemented support for UTF16 search using Oracle's built-in tools https://www.ghisler.ch/board/viewtopic.php?p=459162#p459162
      (but it seems that the string is converted back to ANSI inside Outside In Viewer)
    - Fixed a potential overflow when calculating the search string length (if the input string is longer than 79 characters - an Oracle limitation)
    - If the search fails, the actual search string is displayed (always truncated to 79 characters), not what was entered in the search field.
    - Bug fix: keepinmemory (unloading "SCCVW.DLL") had no effect, because The number of newly opened documents in uLister wasn't counted.
Finally, the search procedure has been rewritten:
    - After opening a document in uLister, you can immediately use the SEARCHFORWARD/SEARCHBACK keys (F3/Shift+F3) if a search string was previously entered in TC (Ctrl+F/F7).
    - Previously, the search string was shared across all open uLister windows, which was very confusing for the user. Now, a search string is
      correctly supported for each open uLister window (in the original, there was no synchronization between what was actually searched for,
      what was entered into the searchbox, and what was shown in the "Not found" window).
      (Giesler implemented the SEARCHFORWARD/SEARCHBACK "case-sensitive/case-insensitive" etc search settings for each individual window - this was confirmed experimentally.)

2026-04-02
    - Compilation hacks in VS2005

2026-04-04 4.0.0.6 (Fork by evgen_b)
    - Refactoring and dead code removal
    - Slightly more detailed error messages (if library files exist but cannot be loaded, for example, when the library and plugin bit depths don't match,
      VCREDIST isn't installed, or some files are missing)
    - Added a link to Visual C++ Redistributables to the installation description
    - Changed the search order for Oracle(R) Outside In Technology: Viewer Technology libraries
      (try search in XPdist32 or XPdist64 directories first for Outside In libraries for XP/Vista, then in redist32 or redist64 as usual; no changes for other newer OSes)

2026-04-11
    - For ListSearchTextW, the Outside In Technology library now explicitly uses the internal UNICODE search engine.
    - For ListSearchText, the internal ASCII search engine is explicitly used (as was previously the case).
      (The internal UNICODE search engine allows you to use of specific UNICODE characters, but this only works correctly if
      the Outside In Technology library "knows" them and can interpret them correctly. Unfortunately, it does not support many new characters.)

2026-04-12 4.0.0.7 (Fork by evgen_b)
    - added clipboard settings to the [clipboard] section of the ulister.ini file (such as Unicode support, drag-and-drop copying of
      a selected block, selection format for spreadsheets, etc.)
    - refactoring

2026-04-25
    - refactoring and memory optimization

2026-05-09
    - clipboard setting for the database has been added to ulister.ini
    - added [viewer] section and wpdisplaymode, htmldisplaymode and emaildisplaymode settings

2026-05-10 4.0.1.0
    - refactoring and code optimization
    - added webprevwpfitmode, webprevhtmlfitmode, and webprevemailfitmode settings

2026-05-12
    - added vectorfitmode and bitmapfitmode settings
    - refactoring of the SCCVW_VIEWTHISFILE event handling procedure (should now work on FreeCommander/Double Commander as well)

2026-05-20 4.0.2.0
    - Complete redesign for windows messages handling
    - Separate zoom settings for graphics and documents
    - Added: Ctrl+NUM*/Ctrl+8 - Reset zoom to 100%
    - Oracle bug fix: Ctrl + Mouse Wheel (zoom) now works on all documents (but not in all viewing modes; in the original, it only works on graphics)
    - Oracle bug fix: Shift + Mouse Wheel - Added horizontal scrolling
    - Documentation update

2026-05-23
    - added: Ctrl + middle mouse button - reset zoom to 100%
    - added: Ctrl+Shift+R reload the configuration options from the ini file
    - refactoring
    - added option mwhscrollinvert (invert mouse wheel horizontal scroll)

2026-05-24
    - oracle bug workaround: zoom not working if preview or weblayout mode of Word Processor / HTML / EMAIL (A.10.5 SCCID_FONTSCALINGFACTOR Note)
    - code optimization
    - view optimization

2026-05-28 4.0.3.0
    - added SDK PDF "OIVWR 854.pdf", links from the readme lead to its sections
    - clarifying the license

2026-05-30
    - refactoring keepinmemory option
    - refactoring keepinmemory for SCCFI.DLL

2026-05-31
    - in accordance with the TC SDK standard, ListLoadW and ListLoadNext now actually return an error if the document format is not supported
    - added minimal mode for debug messages
    - original bugfix: the plugin don't destroy its view window after loading an unsupported file type
    - original bugfix: memory leak
    - bugfix related to unclear TC SDK

2026-06-01
    - code for testing the keepinmemory option (OK)

2026-06-07 4.1.0.0
    - added: Ctrl+M/Ctrl+Shift+M and Ctrl+Shift + Mouse Wheel - switching between Word Processor / HTML / EMAIL viewing modes (draft->normal->preview->weblayout)
    - added: Ctrl+M/Ctrl+Shift+M and Ctrl+Shift + Mouse Wheel - 90 degree rotation for bitmaps (gif, jpeg, png, ...)
    - added: Ctrl+M/Ctrl+Shift+M and Ctrl+Shift + Mouse Wheel - change sort order for archives (none->name->size->date)
    - added: Ctrl+M/Ctrl+Shift+M and Ctrl+Shift + Mouse Wheel - switching between spreadsheet viewing modes (draft->normal->normal with hidden rows and columns displayed)
    - added spreadsheetdisplaymode option

2026-06-12
    - added display of viewing mode when changing
    - added options tooltipsdelayms and tooltipstransparency
    - if the ulister.ini file is not found, try creating a default one in the plugin directory

2026-06-13
    - ulister can now export the actual version of formats.txt corresponding to the used Viewer Technology library

2026-06-15
    - added a "File Information" window with some technical information about the file viewing mode, accessible by pressing Ctrl+I
    - added the ability to export a file with format types (formats.txt) from the "File Information" window

2026-06-17 4.2.0.0
    - tooltip transparency only works in Windows 8 and above (without overloading older systems)
    - formats.txt has been updated (OutsideIn version 8.5.8)
    - added FILID.pdf documentation
    - updating plugin documentation
```
