# FOAM tool developer guide

## Checking out from Github
First clone git repository of the Foam tool using
`git clone https://github.com/d3sreq/foam-tool.git`

## Building from the command-line
1. Make sure that you have JDK installed by running `java -version` (tested with OpenJDK 7)
2. [Download Gradle 2.0](http://www.gradle.org/downloads) binaries and unpack the archive
3. Add `gradle-2.0/bin` to the `PATH` environmental variable
4. Run `gradle` from the project root dir. Compilation should finish without errors.

## Eclipse

1. Download and install [Eclipse Luna (Eclipse Modeling Tools)](https://www.eclipse.org/downloads/packages/eclipse-modeling-tools/lunar)
2. [Install Bndtools plugin](http://bndtools.org/installation.html) (tested with version 2.3.0)
3. Install Xtend and Xtext. Both can be installed via Help -> Eclipse Marketplace (tested with version 2.7.2)
4. Again using Eclipse Marketplace install Gradle IDE Pack
5. Import projects. 
  1. Select File -> Import -> Git -> Projects from Git -> Existings local repository and browse to the directory of the cloned project.
  2. Select "Import existing projects", select all projects and finish the wizard. Projects should automatically compile.

## Graphviz and NuSMV
Follow steps for Graphviz and NuSMV installation in [User Guide](User-Guide#graphviz-and-nusmv).

## OSGi repository
FOAM tool is developed as a set of loosely coupled OSGi bundles.
OSGi repository with latest successful build is accesible at:

https://foam-tool.ci.cloudbees.com/job/foam-tool/lastSuccessfulBuild/artifact/release/repository/

It can be nicely integrated with the [BND build system](http://www.aqute.biz/Bnd) and [BNDTOOLS plugin for Eclipse](http://bndtools.org/) as an indexed repository.