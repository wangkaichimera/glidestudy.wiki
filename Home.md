# Glide学习和相关知识图谱
## 1.Glide和GlideApp
GlideApp是由@GlideModule注解生成的代码
### 1.1 GlideApp的生成
application工程里需要声明类继承自AppGlideModule,该类有注解@GlideModule.在编译代码阶段,由注解处理([Annotation Process](https://github.com/bumptech/glide/tree/master/annotation)),生成代码.


注解处理相关资料

[Java官方注解教程](https://docs.oracle.com/javase/tutorial/java/annotations/basics.html)

[AndroidStudio里注解处理十步指南(暂未跑通)](https://stablekernel.com/article/the-10-step-guide-to-annotation-processing-in-android-studio/)

[一个基于Android的注解工程,包含注解处理](https://github.com/Gavin-ZYX/APTTest)

[Annotation Processing101](https://hannesdorfmann.com/annotation-processing/annotationprocessing101/)

