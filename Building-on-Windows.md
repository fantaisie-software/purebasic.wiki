
Info, tips and troubleshooting on compiling the PureBasic IDE under Microsoft Windows.

-----

**Table of Contents**

<!-- MarkdownTOC autolink="true" bracket="round" autoanchor="false" lowercase="only_ascii" uri_encoding="true" levels="1,2,3" -->

- [Introduction](#introduction)
- [System Requirements](#system-requirements)
    - [PureBasic Installation](#purebasic-installation)
    - [Microsoft Visual C](#microsoft-visual-c)
        - [Visual Studio 2013](#visual-studio-2013)
    - [MS Windows SDK](#ms-windows-sdk)
        - [Windows 7 SDK](#windows-7-sdk)
        - [Windows 10 SDK](#windows-10-sdk)
    - [Unix and GNU Tools](#unix-and-gnu-tools)
        - [UnxUtils](#unxutils)
- [Troubleshooting](#troubleshooting)
    - [Windows 7 SDK Installation](#windows-7-sdk-installation)
    - [Installation Order Matters](#installation-order-matters)
    - [Visual C++ 2010 Redistributable Conflicts](#visual-c-2010-redistributable-conflicts)
    - [RTM .NET Framework 4 Error](#rtm-net-framework-4-error)
- [External References](#external-references)
    - [Windows SDK Links](#windows-sdk-links)
    - [PureBasic Forums](#purebasic-forums)

<!-- /MarkdownTOC -->

-----

# Introduction

The build system for compiling the PureBasic IDE under Windows is still being worked upon in order to improve it.
With the help and feedback from end users we aim to ultimately provide a build toolchain that works seamlessly on every operating system, and to provide detailed instructions on how to do so.

This Wiki page is intended as a complement to [`BUILD.md`][BUILD.md] instructions document included with the project, offering tips and advise on how to setup your local machine correctly and to help troubleshooting known issues which might be encountered during setup or compiling.

# System Requirements

In order to compile the IDE you'll need the following software and tools to be available on your system:

- A PureBasic installation.
- Microsoft C Compiler.
- The Windows SDK.
- Some Unix and GNU tools for Windows.

The [PureBasic Team] uses the following tools to build the IDE:

- [MS Visual Studio 2013][MSVS 2013]
- [Windows SDK for Windows 7][Win7 SDK]
- [UnxUtils]  — native Win32 ports of some GNU tools.

Alternative tools to those listed above might also work, and we shall cover in this document some known alternatives which were reported to successfully build the IDE.

[@ChrisRfr] has successfully compiled the IDE using __MSVS 2013__ and the __Windows 10 SDK__, and is currently working to update the build scripts of the project to support this alternative configuration too.

If you've managed to compiler the IDE using different tools, please update this Wiki page or let us know about it.

## PureBasic Installation

The build process requires access to a PureBasic installation which can be overwritten — i.e. the build system needs this installation not only to access the PureBasic compiler, libraries and SDK, but it will also compile the new IDE in this folder, overwriting the original files.

You should therefore create a dedicated installation of PureBasic for this task, outside of the usual programs installation folders on system drive (which are protected from changes).

- If possible, install PureBasic in a drive (or disk partition) other than the system drive (i.e. where Windows resides, usually `C:\`).
- If no secondary drives or partitions are available, avoid installing inside system-managed folders, which might be protected from modifications by third party applications.
- Don't include spaces in the path of the installation, because it would cause failure with the GNU tools.
    E.g. don't choose an installation path like:

        E:\my pb ide\PureBasic\

    but use `E:\my_pb_ide\PureBasic\` or `E:\my-pb-ide\PureBasic\` instead.

Later, you'll need to edit the build scripts to correctly set the environment variables to point to this installation path, so that the build system will now were to look for to access the PureBasic compiler, etc., and where to generate the newly compiled IDE executable.

## Microsoft Visual C

The PureBasic IDE project includes some components written in C language, so you'll also need to install the Microsoft C compiler in order to build the project, which is included in the Microsoft Visual Studio (MSVS) products.

### Visual Studio 2013

The official build by the [PureBasic Team] uses VS 2013, which is also available as _Community Edition_, which is free to use for open source projects:

- [MS Visual Studio 2013 download page][MSVS 2013]

Later versions of Visual Studio might also work, but they haven't been tested.
You could try using different versions yourself, but, you'll need to tweak the build scripts in order to set the correct paths to the VC bins and headers folders of other VS products.

## MS Windows SDK

The __Windows SDK__ (previously called __Platform SDK__), is a collection of software development kits (SDKs) from Microsoft.
It contains documentation and examples, along with the required header files, libraries and tools to develop applications for Microsoft Windows.

The Windows SDK is designed to integrate with MS Visual Studio, but there are compatibility issues when combining products versions from different different "eras".
For a full list of downloadable SDK versions visit the Microsoft [Windows SDK archive].

### Windows 7 SDK

The SDk used by [PureBasic Team] to build the IDE is the __Windows SDK for Windows 7__:

- [Windows 7 SDK download page][Win7 SDK]

### Windows 10 SDK

[@ChrisRfr] has successfully built the IDE using __MSVS 2013__ and the __Windows 10 SDK__ and is currently working on an update of the build scripts of the project to support this alternative configuration.

- [Windows 10 SDK download page][Win10 SDK]

## Unix and GNU Tools

Because the build system relies on a Makefile, you'll also need to make available on your [PATH] some Unix/Linux shell command and GNU tools, ported to Windows executables:

- GNU Make
- cp
- pwd
- rm
- touch
- zip

### UnxUtils

The Unix and GNU tools used by [PureBasic Team] to build the IDE are those found in the [UnxUtils] package.

- [UnxUtils download page]

These tools are known to work without problems under Windows and with the build system of this project.

There have been numerous ports of these tools for Windows in the course of time, but not all of them are able (or even intended) to handle correctly Windows path, especially GNU Make ports.
UnxUtils was one of the few fully-native Win32 ports of these tools, when it was originally published.

Today many viable alternatives to UnxUtils are available, and you are free to use whichever tools you feel comfortable with.


> __WARNING__ — The [UnxUtils] package is very old (1999-2000) and you should avoid adding it permanently to your system [PATH].
> Its usage recommendation is limited to the context of building the IDE, and therefore just adding the [UnxUtils] to the PATH of the CMD session used to build the IDE.
>
> Also, the [UnxUtils] package contains 118 executables, between shell commands and GNU tools, some of them having the same name of native CMD commands, which they end up replacing entirely.
> Besides, only the six commands and tools mentioned above are required for building the IDE, out of the 118 binaries of the package (123 if you also downloaded `UnxUpdates.zip`).

<!-- separator -->

> __NOTE__ — [@ChrisRfr] is currently preparing an _ad hoc_ Zip archive containing only the commands and tools required for building the IDE, carefully selected from more recent packages, and tested for compatibility.
>
> The Zip archive will soon be made available for download on this Wiki.

-------------------------------------------------------------------------------

# Troubleshooting

There are a number of known problems when installing older Visual Studio Windows SDK versions on recent Windows versions.
This section tries to gather useful information on these known issues and their solutions.

Please, feel free to edit this page and add the problems and solutions you've experienced in your own setup process.

## Windows 7 SDK Installation

Chances are that if you're installing the Win 7 SDK from scratch you'll encounter a number of problems due to Windows containing more recent versions of the tools that the Win 7 SDK wants to install.

For a good tutorial on how to install the Windows 7 SDK

- _[How do I install Microsoft Windows SDK 7.1?]_ — by MathWorks Support Team.

## Installation Order Matters

Beware that installation order matters, and that in some cases you'll have to uninstall MSVS, the Win SDK and other VC related components in order to successfully install them and update them in right succession, preventing these applications from blocking each other's setup and/or updates.

## Visual C++ 2010 Redistributable Conflicts

_**PROBLEM**_ — The __Windows 7 SDK__ fails to complete installation reporting error code 5100.

_**CAUSE**_ — This error occurs when installing the __Windows 7 SDK__ on a computer that has a more recent version of the __[Visual C++ 2010 Redistributable]__ installed.

_**SOLUTION**_ — Uninstall all versions of the __Visual C++ 2010 Redistributable__ before installing the __Windows 7 SDK__.
The VC++ 2010 components will be reinstalled by the SDK and updated again, so you won't loose them.

For more details, see the following article by Microsoft support:

- [Windows SDK Fails to Install with Return Code 5100]

## RTM .NET Framework 4 Error

_**PROBLEM**_ — The __Windows 7 SDK__ fails to install reporting that the __RTM .NET Framework 4__ component can't be installed.

_**CAUSE**_ — This error occurs because a more recent version of the .NET Framework (__.NET Framework 4.5__) is already installed on your computer.

_**SOLUTION**_ — Uninstall the __.NET Framework 4.5__ and run the Win 7 SDK installer again, this should fix the problem.
After the Win 7 SDK is installed and updated, you'll get the __.NET Framework 4.5__ back on your machine.

For more details on this problem, see:

- _[How do I install Microsoft Windows SDK 7.1?]_ — by MathWorks Support Team.

-------------------------------------------------------------------------------

# External References

## Windows SDK Links

- [Wikipedia » Microsoft Windows SDK][WinSDK]
- [Windows SDK archive] — older Windows SDKs download page.


## PureBasic Forums

Links to relevant discussions on the PureBasic Forums.

- [PureBasic OpenSource Projects][PBF_545582] — Original announcement for the creation of this repository.
- [[SOLVED] compiling the PureBasic IDE on Windows][PBF_545627] — by IceSoft.
- [Compiling the PureBasic IDE on Windows][PBF_545941] — by kenmo.

<!-----------------------------------------------------------------------------
                               REFERENCE LINKS
------------------------------------------------------------------------------>

[PureBasic Team]: https://www.purebasic.com/support.php "More info about the Fantaisie Software Team"
[PureBasic OpenSource Projects]: https://github.com/fantaisie-software/purebasic

[PATH]: https://en.wikipedia.org/wiki/PATH_(variable) "See Wikipedia page on 'PATH (variable)'"

<!-- repository links -->

[BUILD.md]: ../blob/master/BUILD.md "Read the BUILD document in the main repository"

<!-- PB Forum links -->

[PBF_545582]: https://www.purebasic.fr/english/viewtopic.php?p=545582 "PB Forum Topic: PureBasic OpenSource Projects"
[PBF_545627]: https://www.purebasic.fr/english/viewtopic.php?p=545627 "PB Forum Topic: [SOLVED] compiling the PureBasic IDE on Windows"
[PBF_545941]: https://www.purebasic.fr/english/viewtopic.php?p=545941 "PB Forum Topic: Compiling the PureBasic IDE on Windows"

<!-- 3rd party tools -->

[UnxUtils]: http://unxutils.sourceforge.net "Visit UnxUtils website"
[UnxUtils download page]: https://sourceforge.net/projects/unxutils/

<!-- references -->

[PATH]: https://en.wikipedia.org/wiki/PATH_(variable) "See Wikipedia page on 'PATH (variable)'"

<!-- MSVS -->

[MSVS 2013]: https://visualstudio.microsoft.com/vs/older-downloads/#visual-studio-2013-and-other-products "Go to the download page of MSVS 2013"

<!-- Win SDK -->

[WinSDK]: https://en.wikipedia.org/wiki/Microsoft_Windows_SDK "See Wikipedia page on Microsoft Windows SDK"

[Windows SDK archive]: https://developer.microsoft.com/en-us/windows/downloads/sdk-archive "Go to the Windows SDK and emulator archive"

[Win7 SDK]: https://www.microsoft.com/en-us/download/details.aspx?id=8279 "Go to the Windows 7 SDK download page"
[Win10 SDK]: https://developer.microsoft.com/en-US/windows/downloads/windows-10-sdk "Go to the Windows 10 SDK download page"

[How do I install Microsoft Windows SDK 7.1?]: https://www.mathworks.com/matlabcentral/answers/101105-how-do-i-install-microsoft-windows-sdk-7-1
[Windows SDK Fails to Install with Return Code 5100]: https://support.microsoft.com/en-us/help/2717426/windows-sdk-fails-to-install-with-return-code-5100 "Microsoft Support"

<!-- MS packages -->

[Visual C++ 2010 Redistributable]: https://www.microsoft.com/en-us/download/details.aspx?id=5555

<!-- people -->

[@ChrisRfr]: https://github.com/ChrisRfr "View @ChrisRfr's GitHub profile"

<!-- EOF -->
