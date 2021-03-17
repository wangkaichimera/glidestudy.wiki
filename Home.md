# Glide学习和相关知识图谱
## 1.Glide和GlideApp
GlideApp是由@GlideModule注解生成的代码
### 1.1 GlideApp的生成
application工程里需要声明类继承自AppGlideModule,该类有注解@GlideModule.在编译代码阶段,由注解处理([Annotation Process](https://github.com/bumptech/glide/tree/master/annotation)),生成代码.

