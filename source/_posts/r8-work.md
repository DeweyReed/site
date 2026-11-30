---
layout: post
title: R8具体干了什么
date: 2026/11/30
categories: Android
---

R8会混淆、会优化、会删除资源，但具体干了什么？

<!--more-->

代码更少更快 -> 应用体积更小、应用运行更快（比如启动更快、ANR变少）、内存占用更少（比如OOM也会少）。

因为最近R8更新频繁，本文假定AGP 9.3及以上。

## 基础知识

用[几张老图](https://www.guardsquare.com/blog/proguard-and-r8)来表示其关系。这是原本的流程：

![dex](https://www.guardsquare.com/hs-fs/hubfs/Imported_Blog_Media/Diagram_dex-Apr-16-2021-06-36-23-06-PM.png?width=2000&height=270&name=Diagram_dex-Apr-16-2021-06-36-23-06-PM.png)

D8则替换了最后一步，用于开发过程中快速迭代。其运行快，支持增量构建，把stack-based Java字节码转换为register-based Dalvik字节码：

![D8](https://www.guardsquare.com/hs-fs/hubfs/Imported_Blog_Media/Diagram_D8-Apr-16-2021-06-36-25-69-PM.png?width=2000&height=270&name=Diagram_D8-Apr-16-2021-06-36-25-69-PM.png)

此外，D8还会：

- 把字节码分配到不同dex文件中
- Desugaring: 在旧系统上支持各种大大小小的新Java字节码、API特性。还有用[desugar_jdk_libs](https://github.com/google/desugar_jdk_libs)把新功能打包进应用。
- [解决一些碎片化问题](https://jakewharton.com/avoiding-vendor-and-version-specific-vm-bugs/)
- 一些基础代码优化。比如[常量替换](https://jakewharton.com/d8-optimizations/)等

R8是威力加强版D8，包括了D8的任务，还支持删除、优化和混淆来用于生产环境。开启AGP优化后生成安装包的过程，就唤醒了R8。

![R8](https://www.guardsquare.com/hs-fs/hubfs/Imported_Blog_Media/Diagram_R8-Apr-16-2021-06-36-23-95-PM.png?width=2000&height=270&name=Diagram_R8-Apr-16-2021-06-36-23-95-PM.png)

- 一种未证实的说法是D是Debug，R是Release，数字8和V8异曲同工。完全没有证据，仅用于记忆方便。
- R8也可以输出Java字节码。[R8正式版会使用自己优化自己](https://r8.googlesource.com/r8/+/main/BUILD.md#r8-compiler-suite)。

那么R8具体做了什么？以下内容挂一漏万。

## 删掉没用的

类似于垃圾回收，把不会运行的代码和逻辑删除。因为R8检测不到动态反射和JNI调用Java/Kotlin的方法，然后把一些方法删掉，所以这也是开启R8后应用崩溃的常见原因之一。

代码变少也间接帮助了Startup Profiles更好地把内容收集到第一个dex文件中，最后启动时间变少。

### 具体操作

- [删除Attributes](https://developer.android.com/topic/performance/app-optimization/full-mode#retain-classes-attributes)、[Keep attributes](https://developer.android.com/topic/performance/app-optimization/global-options#keep-attributes): 反射时会用到的代码和元数据
- [删除无参构造器](https://developer.android.com/topic/performance/app-optimization/full-mode#default-constructor): 针对咱家`newInstance()`反射
- [删除Kotlin元数据](https://developer.android.com/topic/performance/app-optimization/full-mode#kotlin-metadata): 针对咱家Kotlin反射
- [`-processkotlinnullchecks`](https://developer.android.com/topic/performance/app-optimization/global-options#global-options): 删除Kotlin Intrinsics的Null检查。现默认删除部分，但设置为全部删除更好。

  该配置相当于[`-convertchecknotnull`](https://developer.android.com/topic/performance/app-optimization/additional-rule-types#-convertchecknotnull)的一个特殊情况。都是把Null检查替换为`instance.getClass`。

- 删除从未被用到的默认参数
- 删除无用资源

  AGP 9默认开启`android.r8.optimizedResourceShrinking`，但有的SDK不太配合，所以只能酌情关闭。

### 测试代码

利用删除无用代码这个特性，可以通过静态`Boolean`，来将测试代码剥离出正式版应用。

- [`-assumevalues`](https://developer.android.com/topic/performance/app-optimization/additional-rule-types#assumevalues): 设置某个常量在R8运行时为特定值
- [`-checkdiscard`](https://developer.android.com/topic/performance/app-optimization/troubleshooting-rules#checkdiscard): 检查特定代码被删除

另一种方法是使用`buildConfigField`来控制开关，这样不需要管理规则，也可以在使用R8时打开一些功能。

## 优化剩下的

- 内联

  - 方法内联可以减少方法调用的开销
  - 简单lambda也可以内联哦
  - 一些在编译时可以计算出的结果也会直接计算好
  - Baseline Profile/Startup Profile也会帮助更好地决定是否内联。比如在Profile中的内容会被更优先考虑。

- [外联](https://jakewharton.com/r8-optimization-method-outlining/): 把重复内容抽出来，放到一个方法里。
- 类与接口合并: 更少的代码，devirtualization/减少Virtual dispatch。
- [修改方法visibility](https://developer.android.com/topic/performance/app-optimization/full-mode#access-mod-default)、[`-allowaccessmodification`](https://developer.android.com/topic/performance/app-optimization/global-options#global-options): 更多地内联。否则就会出现外部调用`private`的情况，那么如果把这个`private`改为`public`，就可以内联了。现默认打开。
- [Staticization/静态化](https://jakewharton.com/r8-optimization-staticization/): 将一些实例用法替换为静态。比如将Kotlin `companion object`中的方法转换为真正的`static`方法。
- [把异常等不常运行的代码放到指令序列的最后](https://jakewharton.com/r8-optimization-null-data-flow-analysis-part-2/)
- 枚举: [把判断换为int判断](https://jakewharton.com/r8-optimization-enum-ordinals-and-names/)、[`.name`内联](https://jakewharton.com/r8-optimization-enum-ordinals-and-names/)、[删除switch map](https://jakewharton.com/r8-optimization-enum-switch-maps/)
- [聚合多个lambda为一个类](https://jakewharton.com/r8-optimization-lambda-groups): 减少总class数量
- [`-repackageclasses`](https://developer.android.com/topic/performance/app-optimization/global-options#global-options): 把类放到统一包名下。算代码更短了。现默认打开。
- 为ART铺路: 生成一些特定的代码格式，让ART可以识别出来，然后更好地优化。比如ART有专用拼接两个`String`的优化。

## 混淆

名字更短，也算代码更少了。本质上也算上一部分的一个内容。但通常，混淆会被和删除、优化并列称为R8三大主要功能。

混淆会增加逆向难度，但只能作为应用安全的屏障之一，尤其是现在AI不吃这一套。

## 集结

各个功能一起工作时，效果就会更好。比如删除会帮助优化内联，后者也会帮助删除更多，最后得到更好的结果。

## Compose专用配置

- 混淆规则: [rules.keep](https://android.googlesource.com/platform/frameworks/support/+/refs/heads/androidx-main/compose/runtime/runtime/src/androidMain/keepRules/rules.keep)让R8来删掉一些用于Debug的代码、帮助类与接口合并、[避免异常生成过多字节码](https://www.romainguy.dev/posts/2024/practical-optimizations-at-android-makers-2024/)、减少异常中的统计信息、删掉一些测试功能。
- 优化`AtomicReferenceFieldUpdater`中不必要的检查: [Android: How R8 made Kotlin Coroutines on Android 2x faster](https://developer.android.com/blog/posts/how-r8-made-kotlin-coroutines-on-android-2x-faster)
- 自带Baseline Profile
- 使用位操作跟踪多个参数是否变化

## 开发建议

1. 配置`-processkotlinnullchecks remove`
1. 根据[R8 Configuration Analyzer](https://developer.android.com/topic/performance/app-optimization/r8-configuration-analyzer)优化ProGuard配置
1. 尽可能避免反射。不得不用时要么研究规则，要么试试现在还在alpha的[官方插件](https://developer.android.com/topic/performance/app-optimization/jetpack-keep-annotations)。
1. 配置[Baseline Profile + Startup Profile](https://developer.android.com/topic/performance/baselineprofiles/create-baselineprofile)

## 参考

- [Android: Enable app optimization with R8](https://developer.android.com/topic/performance/app-optimization/enable-app-optimization)
- [Android: Overview of Startup Profiles](https://developer.android.com/topic/performance/startupprofiles/overview)
- [Android: Difference between Baseline Profiles and Startup Profiles](https://developer.android.com/topic/performance/baselineprofiles/difference-baseline-startup)

  研究过程中，发现好几处官方文档的错误、不准确或过期之处了。🤷

- [Jake Wharton: Android's Java 8 Support](https://jakewharton.com/androids-java-8-support/)
- [Jake Wharton: Digging into D8 and R8](https://www.youtube.com/watch?v=THaCzRfLbAY)
- [Guardsquare: ProGuard and R8: Comparing Optimizers](https://www.guardsquare.com/blog/proguard-and-r8)
- [Guardsquare: Comparison of ProGuard vs. R8: October 2019 edition](https://www.guardsquare.com/blog/comparison-proguard-vs-r8-october-2019-edition)
- [Jake Wharton: Android's Java 9, 10, 11, and 12 Support](https://jakewharton.com/androids-java-9-10-11-and-12-support/)
- [Jake Wharton: Avoiding Vendor- and Version-Specific VM Bugs](https://jakewharton.com/avoiding-vendor-and-version-specific-vm-bugs/)
- [Jake Wharton: R8 Optimization: Staticization](https://jakewharton.com/r8-optimization-staticization/)
- [Jake Wharton: R8 Optimization: Null Data Flow Analysis (Part 1)](https://jakewharton.com/r8-optimization-null-data-flow-analysis-part-1/)
- [Jake Wharton: R8 Optimization: Null Data Flow Analysis (Part 2)](https://jakewharton.com/r8-optimization-null-data-flow-analysis-part-2/)
- [Jake Wharton: R8 Optimization: Value Assumption](https://jakewharton.com/r8-optimization-value-assumption/)
- [Jake Wharton: R8 Optimization: String Constant Operations](https://jakewharton.com/r8-optimization-string-constant-operations/)
- [Jake Wharton: R8 Optimization: Class Constant Operations](https://jakewharton.com/r8-optimization-class-constant-operations/)
- [Jake Wharton: R8 Optimization: Method Outlining](https://jakewharton.com/r8-optimization-method-outlining/)
- [Jake Wharton: R8 Optimization: Class Reflection and Forced Inlining](https://jakewharton.com/r8-optimization-class-reflection-and-forced-inlining/)
- [Jake Wharton: R8 Optimization: Enum Ordinals and Names](https://jakewharton.com/r8-optimization-enum-ordinals-and-names/)
- [Jake Wharton: R8 Optimization: Enum Switch Maps](https://jakewharton.com/r8-optimization-enum-switch-maps/)
- [Jake Wharton: D8 Optimizations](https://jakewharton.com/d8-optimizations/)
- [Jake Wharton: D8 Library Desugaring](https://jakewharton.com/d8-library-desugaring/)
- [Jake Wharton: D8 Optimization: Assertions](https://jakewharton.com/d8-optimization-assertions/)
- [Jake Wharton: R8 Optimization: Lambda Groups](https://jakewharton.com/r8-optimization-lambda-groups/)
- [Android: How Composition Works - Compiler Plugin](https://android.googlesource.com/platform/frameworks/support/+/refs/heads/androidx-main/compose/runtime/design/how-compose-works.md#compiler-plugin)
- [Android: Strong skipping mode](https://developer.android.com/develop/ui/compose/performance/stability/strongskipping)
- [/compose/runtime/runtime/src/androidMain/keepRules/rules.keep](https://android.googlesource.com/platform/frameworks/support/+/refs/heads/androidx-main/compose/runtime/runtime/src/androidMain/keepRules/rules.keep)
- [Romain Guy: Practical Optimizations at Android Makers 2024](https://www.romainguy.dev/posts/2024/practical-optimizations-at-android-makers-2024/)
- [Android: How R8 made Kotlin Coroutines on Android 2x faster](https://developer.android.com/blog/posts/how-r8-made-kotlin-coroutines-on-android-2x-faster)
- [Android Developers Backstage: What’s so great about R8?](https://www.youtube.com/watch?v=0B07A_c45_o)
- [R8 Build System Architecture & Overview](https://r8.googlesource.com/r8/+/main/BUILD.md)
