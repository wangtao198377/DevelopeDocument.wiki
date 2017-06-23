项目开发的第一步，需要生成项目结构，通常的方式是拿一个现成的项目删除掉无用的目录和文件。
这样的问题是很繁琐。 更好的解决方案是用maven生成archetype模板，然后创建工程目录的时候用mvn archetype:generate 命令生成。

生成archetype模板的官方指南

https://maven.apache.org/guides/mini/guide-creating-archetypes.html
https://stackoverflow.com/questions/4795515/any-good-advanced-guides-on-how-to-create-new-maven-archetypes

