# What is uPMT
Click [here](https://github.com/coco35700/uPMT/wiki) to know what is uPMT and how to use it.
# How to contribute
uPMT is an open-source project and we need developers to help us. You can help by fixing issues, adding content etc..
## Getting Started
uPMT use gradle. Download IntelliJi IDEA here: <https://www.jetbrains.com/fr-fr/idea/download>. For the repository and open the project folder with IntelliJ. IntelliJ will detect that it is a gradle project.

### Run the software
Go in the gradle menu and double click on the Run task.

### Debug the software
In IntelliJ, click on the debug button.

### Build the software
Go in the gradle menu and double click on runtimeZip, or type `gradle runtimeZip` in a terminal.

## Continuous integration
The project uses Github Action as a CI service. It builds the project and creates an artifact that you can download in the Action tab of the repository.

## How to create a release of uPMT
On GitHub, navigate to the main page of the repository.
Under your repository name, click ‘Releases'.
Click 'Draft a new release'.

Type a version number for your release accordingly to the previous versions.
Use the drop-down menu, and select the branch that contains the project you want to release.
Type a title and description for your release.

Optionally, to include binary files such as compiled programs in your release, drag and drop or select files manually in the binaries box.

If the release is unstable, to notify users that the release is not ready for production, select 'This is a pre-release'.

If you're ready to publicize your release, click ‘Publish' release. To work on the release later, click 'Save draft'.
For more details, click on the following link: https://help.github.com/en/articles/creating-releases

