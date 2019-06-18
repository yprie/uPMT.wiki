# What is uPMT

Click [here](https://github.com/coco35700/uPMT/wiki) to know what is uPMT and how to use it.

# How to contribute

uPMT is an open-source project and we need developers to help us. You can help by fixing issues, adding content etc..

## Getting Started

### 1. Download Eclipse
> Eclipse IDE is an integrated development environment (IDE) used in computer programming, and is the most widely used Java IDE.[6] It contains a base workspace and an extensible plug-in system for customizing the environment. - Source Wikipedia

More information in the [Eclipse official website](http://www.eclipse.org/home/index.php).

* Download Eclipse Oxygen [here](http://www.eclipse.org/downloads/).
* Install by following the instructions.

### 2. Download Java FX
> JavaFX is a software platform for creating and delivering desktop applications, as well as rich internet applications (RIAs) that can run across a wide variety of devices. JavaFX is intended to replace Swing as the standard GUI library for Java SE, but both will be included for the foreseeable future. [...] JavaFX 2.0 and later is implemented as a "native" Java library, and applications using JavaFX are written in "native" Java code. JavaFX Script has been scrapped by Oracle, but development is being continued in the Visage project.

* Follow the [tutorial](https://www.eclipse.org/efxclipse/install.html) to install Java FX in Eclipse.
* You can learn Java FX thanks to this tutorial : [In french](http://code.makery.ch/library/javafx-8-tutorial/fr/) - [In english](https://docs.oracle.com/javafx/2/get_started/jfxpub-get_started.htm).
* How to use Scene Builder in Eclipse: [here](https://docs.oracle.com/javafx/scenebuilder/1/use_java_ides/sb-with-eclipse.htm).

### 3. Download Git Bash
_We recommand to use Git Bash instead of git in Eclipse. But if you really want to use git in eclipse, this step is useless._
> Git is a free and open source distributed version control system designed to handle everything from small to very large projects with speed and efficiency.
Git is easy to learn and has a tiny footprint with lightning fast performance. It outclasses SCM tools like Subversion, CVS, Perforce, and ClearCase with features like cheap local branching, convenient staging areas, and multiple workflows. - Source Official website

More information in the [Git official website](https://git-scm.com/).

* Download Git [here](https://git-scm.com/downloads).
* Install by following the instructions.
* Git documentation [here](https://git-scm.com/doc).

### 4. Download Gson
> Gson is a Java library (by Google) that can be used to convert Java Objects into their JSON representation. It can also be used to convert a JSON string to an equivalent Java object. Gson can work with arbitrary Java objects including pre-existing objects that you do not have source-code of.

* Download Gson 2.8.2 jar [here](http://repo1.maven.org/maven2/com/google/code/gson/gson/2.8.2/gson-2.8.2.jar).
* Create "Gson" folder like "C:\Program Files\Java\Gson" and put the jar in it to be sure he is safe.
* In the project properties, edit the path of Gson library if needed to give the path of your jar file.
* How to use Gson in Eclipse: [here](http://www.vogella.com/tutorials/JavaLibrary-Gson/article.html).
* Git for doc or source code: [here](https://github.com/google/gson).

# How to create a release of uPMT 

1. On GitHub, navigate to the main page of the repository.

2. Under your repository name, click ‘Releases' .

3. Click 'Draft a new release'.

4. Type a version number for your release accordingly to the previous versions. 

5. Use the drop-down menu, and select the branch that contains the project you want to release.

6. Type a title and description for your release.

7. Optionally, to include binary files such as compiled programs in your release, drag and drop or select files manually in the binaries box.

8. If the release is unstable, to notify users that the release is not ready for production, select 'This is a pre-release'.

9. If you're ready to publicize your release, click ‘Publish' release. To work on the release later, click 'Save draft'.


For more details, click on the following link : `https://help.github.com/en/articles/creating-releases`