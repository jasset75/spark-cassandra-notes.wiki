# Scala Apps Template

A possible template to compile Scala projects which would be submitting into a Spark Cluster by spark-submit.

Tree folder:

>|--lib
>|  |... (i.e.: dependency jars)   
>|--src
>|  |--main
>|  |  |--scala
>|        |... (i.e: .scala files)
>|--built.sbt (sbt configuration)
>|

- At root folder we have built.sbt with configuration stuff about sbt project compilation.
- Below **src->main->scala** we could deploy Scala Scripts which are part of the project
- s