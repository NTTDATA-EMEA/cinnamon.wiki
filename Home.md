Welcome to the jmcore wiki!
---------------
This project provides the libraries that are utilised by the jmcore.  

Getting started
---------------
This Wiki page contains information for getting setup and developing and also creating a template for a new project implementation using the page object pattern (with examples).


Contributing
------------
You must set your IDE to use:  

* UTF-8 file encoding
* LF (UNIX) line endings
* No wildcard imports, i.e. use Ctrl+Shift+O to organise your imports
* Curly brace on same line as block

Do not make your changes on the Git `master` branch. If you want to make a change you will need to create a branch from `develop` and then merge the changes after you're done.  


Prerequisites
-------------

To develop the framework you will need to download the following:

* __Java SDK, Version: 7__ - if it's not installed or older than 1.7, get it from the Oracle website:  
  [http://www.oracle.com/technetwork/java/javase/downloads/index.html](http://www.oracle.com/technetwork/java/javase/downloads/index.html)

* __Apache Maven, Version: 3__ - if it's not installed or older than 3, get it from the Apache Maven Project website:   
  [http://maven.apache.org/download.cgi](http://maven.apache.org/download.cgi)

* __Eclipse IDE for Java Developers (Version: Luna__ - if it's not installed, get it from the Eclipse website:  
  [http://www.eclipse.org/downloads/packages/eclipse-ide-java-developers/lunar](http://www.eclipse.org/downloads/packages/eclipse-ide-java-developers/lunar)

* __Git Bash (Version: Latest)__ - if it's not installed, get it from Git Scm Downloads website:  
  [http://git-scm.com/downloads](http://git-scm.com/downloads)  

   
Installation
------------

You will first need to determine the architecture of your operating system, i.e. 32bit (x86) or 64bit (x64).  

The following software can optionally be installed in no specific order:

	1. Git Bash

The following software must be installed in the specified order:

	1.	Java 7 jdk
	2.	Maven 3
	3.	Eclipse
	4.	Cygwin (on Windows)

###Git Bash

1.	Launch `Git-1.8.4-preview20130916.exe` and follow instructions
2.	On being prompted to Select components, deselect __Advanced context menu__ and instead select __Simple context menu__
3.	On being prompted to Adjust your PATH environment, select __Run Git from the Windows Command Prompt__
4.  On being prompted to Configure the line ending conversions, select __Checkout as-is, commit as-is__  
5.  On installation completion, launch Git Bash from the shortcut on the desktop

###Java SDK

1.	Launch the setup exe and follow instructions
2.	Set up __JAVA\_HOME__ environment variable
3.	Update the __Path__ environment variable to include __%JAVA_HOME%\bin__
4.	In `cmd.exe` console type:  `java -version`, to determine if the installation has been successful

###Maven

1.	Unzip maven into a folder, e.g. __C:\Program Files\maven__
2.	Setup __M2\_HOME__ environment variable as the installation folder, e.g. __C:\Program Files\maven__
3.	Setup __M2__ environment variable as __%M2_HOME%\bin__
4.	Update the Path environment variable to include __%M2%__
5.	In `cmd.exe` console type: `mvn --version`, to determine if the installation has been successful

###Eclipse

1.	For x86 on a 64bit operating system such as Windows 7, unzip into folder __C:\Program Files (x86)\eclipse__, else unzip into folder __C:\Program Files\eclipse__
2.	Add a shortcut of eclipse.exe to the desktop