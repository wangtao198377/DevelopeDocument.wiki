项目开发的第一步，需要生成项目结构，通常的方式是拿一个现成的项目删除掉无用的目录和文件。
这样的问题是很繁琐。 更好的解决方案是用maven生成archetype模板，然后创建工程目录的时候用mvn archetype:generate 命令生成。

生成archetype模板的官方指南

从无到有生成一个archetype 
https://maven.apache.org/guides/mini/guide-creating-archetypes.html
大概步骤 
1.按照约定的目录结构编辑好下列文件
a. archetype的pom.xml
b. 描述文件archetype.xml文件
c. prototype的pom文件
d.archetype-resources下面的资源文件
英文描述：

* an archetype descriptor (archetype.xml in directory: src/main/resources/META-INF/maven/). It lists all the files that will be contained in the archetype and categorizes them so they can be processed correctly by the archetype generation mechanism.
* the prototype files that are copied by the archetype plugin (directory: src/main/resources/archetype-resources/)
* the prototype pom (pom.xml in: src/main/resources/archetype-resources)
* a pom for the archetype (pom.xml in the archetype's root directory).

2. 运行mvn install
3. 用 mvn archetype:generate命令生成工程。

https://stackoverflow.com/questions/4795515/any-good-advanced-guides-on-how-to-create-new-maven-archetypes

下面文档的内容描述了如何从一个现成的工程生成一个archetype
https://code.google.com/archive/p/jianwikis/wikis/HowToCreateMavenArchetypeFromProject.wiki

基本内容： 在工程目录下运行 mvn archetype:create-from-project命令 然后会生成上面第一部分所述的目录结构，然后剩下的步骤雷同。

https://dzone.com/articles/creating-a-custom-maven-archetype

用maven输入是代入的变量值替代模板中变量的文档。

