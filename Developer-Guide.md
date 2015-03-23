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
2. Install Bndtools plugin. Use the [update site for version 2.3.0](http://bndtools-updates.s3.amazonaws.com/2.3.0.REL). **Do not use the newer version 2.4.0**
3. Install Xtend and Xtext. Both can be installed via Help -> Eclipse Marketplace (tested with version 2.7.2)
4. Again using Eclipse Marketplace install Gradle IDE Pack
5. Import projects. 
  1. Select File -> Import -> Git -> Projects from Git -> Existing local repository and browse to the directory of the cloned project.
  2. Select "Import existing projects", select all projects and finish the wizard. Projects should automatically compile.

## Graphviz and NuSMV
Follow steps for Graphviz and NuSMV installation in [User Guide](User-Guide#graphviz-and-nusmv).

## Orion server and client

Editor for use-cases is based on [Eclipse Orion](eclipse.org/orion/). Developed Orion plugins have to be accessible via http so that they can be tested in the running Orion instance. We use [http-server](https://github.com/nodeapps/http-server) for this reason.

1. Download and install [Eclipse Orion](http://download.eclipse.org/orion/) (tested with version 7.0S5)
2. Add `orion.conf` file into orion root dir (on the same level as executable `orion` file) and insert following setting (adjust path according to location of your repository clone):
```orion.file.allowedPaths=/home/jirka/projects/foam-tool/org.foam.orion.client``` This configuration allows orion server to access specified path on local file system. This way you can develop FOAM plugin for Orion directly in the running Orion instance.
3. Start Eclipse Orion and log in.
4. Install http server providing developed Orion plugins via http:
  1. Install http-server using `npm install http-server -g`
  2. Start server in `org.foam.editor` directory by executing `http-server ./ -p 8083`. 
5. Install FOAM Orion plugin(s). Choose Settings -> Plugins -> Install. Enter http://0.0.0.0:8083/usecasePlugin/web/plugins/languages/usecase/usecasePlugin.html into "Plugin URL" field and click "Submit".
6. Import `foam-client` plugin into Orion. Choose File -> New -> Link to Server. Set `org.foam.orion.client` as Name and `/home/jirka/projects/foam-tool/org.foam.orion.client` as Server path (adjust path)
7. Add `NuSMV` and `dot` binaries to the `PATH` env. variable in the Eclipse run configuration. Select Run -> Run Configuration -> OSGi Framework -> run-equinox.bndrun -> Environment -> New. Add `PATH` to the Name field and path to `NuSMV` binary and `dot` binary separated by colon (e.g.`/home/jirka/Downloads/NuSMV-2.5.4-x86_64-unknown-linux-gnu/bin:/usr/bin`).
8. Create symlink for Orion workspace. Go into directory `org.foam.orion.server` and execute `ln -s /home/jirka/orion5/eclipse/serverworkspace/ workspace` (change according to Orion installation). This way running Orion server and developed FOAM Orion servlet share Orion workspace.
9. From Eclipse project `org.foam.orion.server` run `run-equinox.bndrun` configuration.

When you click on _Resolve_ in `run-equinox.bndrun` remove manually bundles `slf4j.api` and `javax.servlet;version='[3.0.0,3.0.1)'` from Run Bundles.

## OSGi repository
FOAM tool is developed as a set of loosely coupled OSGi bundles.
OSGi repository with latest successful build is accesible at:

http://india.ms.mff.cuni.cz/hudson/view/foam-tool/job/foam-tool/lastSuccessfulBuild/artifact/release/repository/

It can be nicely integrated with the [BND build system](http://www.aqute.biz/Bnd) and [BNDTOOLS plugin for Eclipse](http://bndtools.org/) as an indexed repository.

## Problems with build in Eclipse
Sometimes xtend evinces strange behavior - it shows compile errors but as soon as you do some insignificant change (add whitespace) and save the file, the error marks are grayed out in the editor. The error dissapears from the editor but remains in the problem view.

When this situation occurs, try to remove all projects from the workspace and import them again from the local git clone.

