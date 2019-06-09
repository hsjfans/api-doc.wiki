Welcome to the api-doc wiki!

![](https://raw.githubusercontent.com/hsjfans/git_resource/master/20190609204505.png)

## 主要作用

`api-doc` 主要功能是生成 `java api` 文档, 它拓展了`JavaDoc` 标准注释，无需使用注解，减少了入侵。同时，可以规范你的`java` 文档规范.

### 原理

首先感谢，[javaparser](https://github.com/javaparser/javaparser)，本项目采用`javaparser` 进行 `java`源码扫描，同时，对其源码进行简单拓展使其支持了自定义的`javaDocTag`,简化开发，修改版的`javaparser`详见[这里](https://github.com/hsjfans/javaparser)。 

其次，除了使用源码扫描工具之外，为了对项目代码的入侵，还自定义了一个简单的类加载器，用户只需自定义`web`项目路径以及预输出路径即可启动。
使用类加载主要是为了，更加准确对源码进行解析(利用反射)。

### 使用文档

- [Get Start](./Get-Start)
- [Java Doc Tag](./Java-Doc_Tag)
- [JavaParser](./JavaParser)