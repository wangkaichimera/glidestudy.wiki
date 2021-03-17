# Glide学习和相关知识图谱
## 1.Glide和GlideApp
GlideApp是由@GlideModule注解生成的代码
### 1.1 GlideApp的生成
application工程里需要声明类继承自AppGlideModule,该类有注解@GlideModule.在编译代码阶段,由注解处理([Annotation Process](https://github.com/bumptech/glide/tree/master/annotation)),生成代码.


注解处理相关资料

[Java官方注解教程](https://docs.oracle.com/javase/tutorial/java/annotations/basics.html)

[一个基于Android的注解工程,包含注解处理](https://github.com/Gavin-ZYX/APTTest)及[相关文档](https://www.jianshu.com/p/7af58e8e3e18).注意,如果需要调试Annotation Process(注解处理过程,通过注解编译时间内生成代码的逻辑),需要参考[传送门](https://blog.csdn.net/tomatomas/article/details/53998585)链接文档的配置思路,注意要点:
* Remote调试
* gradle task:compileDebugJavaWithJavac也是可以配置调试的
* 每次调试前执行各个project的clean,避免compileDebugJavaWithJavac不触发

[Annotation Processing101](https://hannesdorfmann.com/annotation-processing/annotationprocessing101/)

