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
3. Install Xtend and Xtext. Both can be installed via Help -> Eclipse Marketplace (tested with version 2.6.0)
4. Again using Eclipse Marketplace install Gradle IDE Pack
5. Import projects. 
  1. Select File -> Import -> Git -> Projects from Git -> Existings local repository and browse to the directory of the cloned project.
  2. Select "Import existing projects", select all projects and finish the wizard. Projects should automatically compile.

## Graphviz and NuSMV
1. Download and install [GraphViz](http://www.graphviz.org/Download.php). Make sure that `dot -V` works from command line.
2. Download and install [NuSMV binaries](http://nusmv.fbk.eu/NuSMV/download/getting_bin-v2.html). Choose version without ZCHAFF. Add `bin` directory to the `PATH` variable and make sure that `NuSMV -h` works.

## Indexed BND repository
FOAM tool is developed as a set of loosely coupled OSGI bundles. To use them as a libraries access
[[https://foam-tool.ci.cloudbees.com/job/foam-tool/lastSuccessfulBuild/artifact/release/repository/]]

[[img/MethodDetailSimple.png]]