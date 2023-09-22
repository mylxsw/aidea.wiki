## 错误详情

Android 编译报错如下：

```
Module was compiled with an incompatible version of Kotlin. The binary version of its metadata is 1.8.0, expected version is 1.6.0
```

<img width="1176" alt="image" src="https://github.com/mylxsw/aidea/assets/2330911/b394eeb4-b50e-48cc-b9e0-77582bf019d5">


## 解决方案

在 Android Studio 中，修改以下配置

<img width="1251" alt="image" src="https://github.com/mylxsw/aidea/assets/2330911/f1bc5977-6a7b-4653-a9b4-1786c560bc06">

> 即使是 1.9 版本也不行，要改为 1.8。