Here is the guide for installation of µPMT.

# Windows/Linux/Mac

* Make sure to have  [Java](https://www.java.com) installed.
* Download latest release of µPMT [here](https://github.com/coco35700/uPMT/releases).
* Unzip uPMT.zip in the folder of your choice.
* Launch the .jar file and that's it.

**Troubleshouting:** 

* If the application doesn't launch

** make sure Java and uPMT are up to date.

** try opening the .jar file by right clicking on it.

* If Java is not up to date, on Windows (from Katrin Heimann)
** Go to the JRE download page from https://www.oracle.com/technetwork/java/javase/downloads/in Qdex.html
** Go to your System Preferences -> Java -> Java -> View... -> System and copy the Path field
** Suppress "/bin/java" at the end of it
** Run the command "export JAVA_HOME=the.path" in the terminal
** Run java -version again, it should now say Java Version "1.8"
** Run uPMT from Terminal with "java -jar uPMT.jar" from the right path

Question? Send a mail to yannick.prie@univ-nantes.fr and mehdi.haddad@etu.univ-nantes.fr