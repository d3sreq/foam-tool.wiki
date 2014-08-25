# Installation

## Java
Make sure that you have Java Runtime Environment installed by running `java -version` (tested with OpenJDK 7)

## Graphviz and NuSMV
1. Download and install [GraphViz](http://www.graphviz.org/Download.php). Make sure that `dot -V` works from command line.
2. Download and install [NuSMV binaries](http://nusmv.fbk.eu/NuSMV/download/getting_bin-v2.html). Choose version without ZCHAFF. Add `bin` directory to the `PATH` variable and make sure that `NuSMV -h` works.
Latest version can be downloaded from:

## Foam tool runnable
1. Download latest build of runnable from:
https://foam-tool.ci.cloudbees.com/job/foam-tool/lastSuccessfulBuild/artifact/release/distribution/
2. Run `java -jar foam-tool.jar ReportApplication -i <usecase-input-directory> -o <output-directory> -t <TADL-formula-directory>`

# Tutorial
here be dragons...
