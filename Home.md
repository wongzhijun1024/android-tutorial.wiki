# 1 android概述

## 1.1 android简史

​         Android软件开发工具包(SDK)的第一个测试版由Google于2007年发布，作为第一个商业版本Android 1.0于2008年9月发布。

​        2012年6月27日，在Google I/O大会上，Google发布了下一个Android版本4.1 Jelly Bean。 *Jelly Bean*版本是一个增量更新，主要目的是改善用户界面，无论是在功能和性能方面都有明显地改善。

​         当前Android的代号从A到N，如：Aestro, Blender, Cupcake, Donut, Eclair, Froyo, Gingerbread, Honeycomb, Ice Cream Sandwitch, Jelly Bean, KitKat, Lollipop 和 Marshmallow 。

![](http://www.yiibai.com/uploads/images/201712/0812/108161220_48249.jpg)

## 1.2 android系统

### 1.2.1 系统架构

Android操作系统是一堆软件组件，大致分为五个部分，四个主要的层次

![](http://www.yiibai.com/uploads/images/201712/1712/617121257_17507.jpg)

#### 1.2.1.1 Linux内核

​        底层是Linux ： 它提供了设备硬件之间的抽象级别，它包含了所有必要的硬件驱动程序，如相机，键盘，显示器等。此外，内核还处理Linux真正擅长的所有事情，例如网络连接和大量设备驱动程序 ，这消除了与外设硬件接口的痛苦。

#### 1.2.1.2 类库

​        在Linux内核之上，有一套库，包括开源Web浏览器引擎WebKit，众所周知的库libc，SQLite数据库，它是存储和共享应用程序数据的有用存储库，播放和记录音频和视频的库，SSL 负责互联网安全的类库.

#### 1.2.1.3 Android库

​        这个类别包含那些特定于Android开发的基于Java的库。 此类库中的示例包括除了便于用户界面构建，图形绘制和数据库访问的应用程序框架库之外的应用程序框架库。

Android库的总结如下：

- *android.app* - 提供对应用程序模型的访问，是所有Android应用程序的基石。
- *android.content* - 便于应用程序和应用程序组件之间的内容访问，发布和消息传递。
- *android.database* - 用于访问内容提供者发布的数据，包括SQLite数据库管理类。
- *android.opengl* - OpenGL ES 3D图形渲染API的Java接口。
- *android.os* - 为应用程序提供对标准操作系统服务的访问，包括消息，系统服务和进程间通信。
- *android.text* - 用于渲染和操纵设备显示器上的文本。
- *android.view* - 应用程序用户界面的基本构建块。
- *android.widget* - 丰富的预建用户界面组件，如按钮，标签，列表视图，布局管理器，单选按钮等。
- *android.webkit* - 一组旨在允许将web浏览功能内置到应用程序中的类。

#### 1.2.1.4 Android运行时

​        这是架构的第三部分，可以从底部的第二层获得。 本节提供了一个名为**Dalvik虚拟机** 的关键组件，它是一种专为Android设计和优化的Java虚拟机。

​        Dalvik VM利用Linux内核特性，如内存管理和多线程，这在Java语言中是固有的。 Dalvik虚拟机使每个Android应用程序都能在自己的进程中运行，并拥有自己的Dalvik虚拟机实例。

​        Android运行时还提供了一组核心库，使Android应用程序开发人员可以使用标准Java编程语言编写Android应用程序。

#### 1.2.1.5 应用框架

​       应用程序框架层以Java类的形式向应用程序提供了许多更高级别的服务。 应用程序开发人员可以在他们的应用程序中使用这些服务。

Android框架包含以下关键服务：

1. **活动管理器** - 控制应用程序生命周期和活动堆栈的所有方面。
2. **内容提供者** - 允许应用程序发布和与其他应用程序共享数据。
3. **资源管理器** - 提供对非代码嵌入式资源(如字符串，颜色设置和用户界面布局)的访问。
4. **通知管理器** - 允许应用程序向用户显示警报和通知。
5. **视图系统** - 用于创建应用程序用户界面的一组可扩展的视图。

#### 1.2.1.6 应用程序

在顶层是所有的Android应用程序。可以理解成我们写的项目。

## 1.3 环境搭建

### 1.3.1 android官网

​         Android Studio是Android应用程序开发的官方IDE，它基于IntelliJ IDEA，可以下载最新版本的Android Studio。但是尽量用国内的镜像。

![](http://www.yiibai.com/uploads/images/201712/0812/983171216_39930.png)

### 1.3.2 安装

**第1步：** 进入欢迎页面，如下所示

![](http://www.yiibai.com/uploads/images/201712/1012/977091204_89038.png)

**第2步：** 选择安装的组件，为了方便学习这里全选，如下所示 

![](http://www.yiibai.com/uploads/images/201712/1012/889091206_82555.png)

**第3步：** 选择安装的路径

![](http://www.yiibai.com/uploads/images/201712/1012/401091208_87808.png)

开始安装

![](http://www.yiibai.com/uploads/images/201712/1012/776091209_97140.png)

安装过程

![](http://www.yiibai.com/uploads/images/201712/1012/621091211_88806.png)

安装完成

![](http://www.yiibai.com/uploads/images/201712/1012/712091212_65137.png)

完成提示

![](http://www.yiibai.com/uploads/images/201712/1012/387091213_92112.png)

动 *Android Studio* 后

![](http://www.yiibai.com/uploads/images/201712/1012/278091216_51050.png)

![](http://www.yiibai.com/uploads/images/201712/1012/139091219_93357.png)

选择安装类型，这里选择*标准*

![](http://www.yiibai.com/uploads/images/201712/1012/608091220_98658.png)

选择UI主题模板，这里选择一个你需要的风格

![](http://www.yiibai.com/uploads/images/201712/1012/429091237_22568.png)

验证测试完成

![](http://www.yiibai.com/uploads/images/201712/1012/882091238_23445.png)

开始下载

![](http://www.yiibai.com/uploads/images/201712/1012/430091246_14145.png)

## 1.4 创建Android应用程序

### 1.4.1 创建项目

第一步是使用Android Studio创建一个简单的Android应用程序。

![](http://www.yiibai.com/uploads/images/201712/1812/566141241_23604.png)

可以通过调用*Start a new Android Studio Project* 来开始创建应用程序开发。

![](http://www.yiibai.com/uploads/images/201712/1812/363141244_14761.png)

下一级安装应该包含选择移动设备的活动，它指定应用程序的默认布局。

![](http://www.yiibai.com/uploads/images/201712/1812/522141249_46800.png)

选择一个空的Activity

![](http://www.yiibai.com/uploads/images/201712/1812/944141251_35853.png)

配置Activity，默认即可，点击完成。

![](http://www.yiibai.com/uploads/images/201712/1812/820141253_37785.png)

在完成之后，开发开发工具将显示如下界面，我们可以开始编写应用程序的代码了。

![](http://www.yiibai.com/uploads/images/201712/1812/401151202_87133.png)

### 1.4.2 运行项目

![](http://www.yiibai.com/uploads/images/201712/1812/249151206_22365.png)

选择发布目标

![](http://www.yiibai.com/uploads/images/201712/1812/637151208_29688.png)

在这个过程中，*Android Studio* 可能需要安装一些其它的依懒组件，这就要求必须能连接到互联网络了

![](http://www.yiibai.com/uploads/images/201712/1812/133151211_56377.png)

*Android Studio* 在配置的AVD上安装应用程序并启动它

![](http://www.yiibai.com/uploads/images/201712/1812/471211248_89123.png)

## 1.5 Android项目结构概述

### 1.5.1 AndroidManifest.xml

​       这个文件作为Android OS和应用程序之间的接口，所以如果没有在这个文件中声明你的组件，那么操作系统将不会考虑它。

```
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.ff.tutorial">

    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/AppTheme">
        <activity android:name=".MainActivity">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>

</manifest>
```

### 1.5.2 res/mipmap

​        在使用Android应用程序时偶尔遇到的一个问题是，比如看到的图像比较模糊，像素化或笨拙地拉伸。 解决此问题的方法是为Android支持的每种密度创建一个可绘制的文件夹，并将正确缩放的图像放在每个文件夹中。

Android支持6种不同的密度范围

1. ldpi*：低密度屏幕; 大约*120dpi。
2. *mdpi*：中等密度(在传统的HVGA)屏幕上; 大约*160dpi*。
3. *hdpi*：高密度屏幕; 大约*240dpi*。
4. *xhdpi*：超高密度屏幕; 大约*320dpi*。 在API级别8中添加
5. *nodpi*：这可以用于位图资源，不想缩放到匹配设备密度。
6. *tvdpi*：屏幕介于*mdpi*和*hdpi*之间; 大约*213dpi*。这不被视为“主要”密度组。 它主要用于电视机，大多数应用程序不需要它 - 为大多数应用程序提供*mdpi*和*hdpi*资源已足够，系统将根据需要进行扩展。

### 1.5.3 res/layout

这是定义应用程序用户界面的文件的目录

```
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Hello World!"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintLeft_toLeftOf="parent"
        app:layout_constraintRight_toRightOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

### 1.5.4 res/values

这是包含资源集合(如字符串和颜色定义)的其他各种XML文件的目录

颜色

```
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <color name="colorPrimary">#6200EE</color>
    <color name="colorPrimaryDark">#3700B3</color>
    <color name="colorAccent">#03DAC5</color>
</resources>
```

字符串

```
<resources>
    <string name="app_name">android-tutorial</string>
</resources>
```

样式

```
<resources>

    <!-- Base application theme. -->
    <style name="AppTheme" parent="Theme.AppCompat.Light.DarkActionBar">
        <!-- Customize your theme here. -->
        <item name="colorPrimary">@color/colorPrimary</item>
        <item name="colorPrimaryDark">@color/colorPrimaryDark</item>
        <item name="colorAccent">@color/colorAccent</item>
    </style>

</resources>
```

# 2 UI入门

## 2.1 常用组件

### 2.1.1 button

Button是一个按钮式，可按下，或者点击，由用户执行的动作。

#### 2.1.1.1 属性

| 属性               | 描述                       |
| ------------------ | -------------------------- |
| android:text       | 要显示的文本               |
| android:visibility | 控制视图的初始可视性       |
| android:background | 这是一个可拉伸使用来做背景 |

#### 2.1.1.2 设置布局文件

```
    <RelativeLayout
        android:layout_width="match_parent"
        android:layout_height="match_parent">
        <Button
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:id="@+id/button"
            android:text="按钮"
            />
        </RelativeLayout>
```

#### 2.1.1.3 获得按钮

```
        Button button=this.findViewById(R.id.button);
```

#### 2.1.1.4 设置监听

```
        button.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                Log.i("调试","按钮信息");
            }
        });
```



### 2.1.2 TextView

| 属性                     | 描述                                       |
| ------------------------ | ------------------------------------------ |
| android:text             | 要显示的文字                               |
| android:textColor        | 文本颜色                                   |
| android:textIsSelectable | 表示可被选择的非可编辑的文本的内容。       |
| android:textSize         | 大小的文字。                               |
| android:textStyle        | 样式的文本。normal - 0;bold - 1;italic - 2 |



#### 2.1.2.1 设置布局文件

```
        <TextView
            android:id="@+id/textView"
            android:layout_centerInParent="true"
            android:layout_width="wrap_content"
            android:text="测试信息"
            android:layout_height="wrap_content"/>
```

#### 2.1.2.2 获得组件

```
textView = this.findViewById(R.id.textView);
```

#### 2.1.2.3 修改文本

```
textView.setText("信息");
```

## 2.2 调试

### 2.2.1 Log

Log（android.util.log）是Android Studio中的日志工具类

1. Log.v()：打印一些最为繁琐、意义不大的日志信息
2. Log.d()：打印一些调试信息(logd+tab)
3. Log.i()：打印一些比较重要的数据，可帮助你分析用户行为数据（logi+tab）
4. Log.w()：打印一些警告信息，提示程序该处可能存在的风险(logw+tab)
5. Log.e()：打印程序中的错误信息(loge+tab)

### 2.2.2 断点调试

1. step over：一步步往下走
2. step into：看到方法往里走
3. force step into :所有方法看完整
4. step out ：有断点下一个，走完断点继续走

## 2.3 视图层次

​        布局中的所有元素均使用 View 和 ViewGroup 对象的层次结构进行构建。View 通常绘制用户可查看并进行交互的内容。然而，ViewGroup 是不可见容器，用于定义 View 和其他 ViewGroup 对象的布局结构。ViewGroup 是不可见容器，用于定义 View 和其他 ViewGroup 对象的布局结构。

![](E:\01developer\02code\05android\android-笔记\imgs\02布局\viewgroup_2x.png)

- View 对象通常称为“微件”，可以是众多子类之一，例如 Button 或 TextView。
- ViewGroup 对象通常称为“布局”，可以是提供其他布局结构的众多类型之一，例如 LinearLayout 或 RelativeLayout。

### 2.3.1 编写 XML

​        每个布局文件都必须只包含一个根元素，并且该元素必须是视图对象或 ViewGroup 对象。定义根元素后，您可以子元素的形式添加其他布局对象或微件，从而逐步构建定义布局的视图层次结构。

```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
              android:layout_width="match_parent"
              android:layout_height="match_parent"
              android:orientation="vertical" >
    <TextView android:id="@+id/text"
              android:layout_width="wrap_content"
              android:layout_height="wrap_content"
              android:text="Hello, I am a TextView" />
    <Button android:id="@+id/button"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Hello, I am a Button" />
</LinearLayout>
```

### 2.3.2 加载 XML 资源

​        当您编译应用时，系统会将每个 XML 布局文件编译成 View 资源。您应在 Activity.onCreate() 回调实现内加载应用代码中的布局资源。通过调用 setContentView()，并以 R.layout.layout_file_name 形式向应用代码传递布局资源的引用，您即可执行此操作。

```
public void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.main_layout);
}
```

启动 Activity 时，Android 框架会调用 Activity 中的 onCreate() 回调方法。

### 2.3.3 属性

每个 View 对象和 ViewGroup 对象均支持自己的各种 XML 属性。

#### 2.3.3.1 ID

​        任何 View 对象均可拥有与之关联的整型 ID，用于在结构树中对 View 对象进行唯一标识。编译应用后，系统会以整型形式引用此 ID，但在布局 XML 文件中，系统通常会以字符串的形式在 id 属性中指定该 ID。这是所有 View 对象共有的 XML 属性（由 View 类定义），并且您会经常使用该属性

```
android:id="@+id/my_button"
```

#### 2.3.3.2 布局参数

​        所有视图组均包含宽度和高度（`layout_width` 和 `layout_height`），并且每个视图都必须定义它们。许多 LayoutParams 还包括可选的外边距和边框。

​       使用以下某种常量来设置宽度或高度：

- wrap_content 指示您的视图将其大小调整为内容所需的尺寸。
- match_parent 指示您的视图尽可能采用其父视图组所允许的最大尺寸。



## 2.4 常见布局



### 2.4.1 线性布局

​        LinearLayout 是一个视图组，用于使所有子视图在单个方向（垂直或水平）保持对齐。您可使用 android:orientation 属性指定布局方向。

![](E:\01developer\02code\05android\android-笔记\imgs\02布局\linearlayout.png)

#### 2.4.1.1 布局权重

​         LinearLayout 还支持使用 android:layout_weight 属性为各个子视图分配权重。此属性会根据视图应在屏幕上占据的空间大小，向视图分配“重要性”值。如果拥有更大的权重值，则视图便可展开，进而填充父视图中的任何剩余空间。子视图可指定权重值，然后系统会按照子视图所声明的权重值比例，为其分配视图组中的任何剩余空间。默认权重为零。

#### 2.4.1.2 均等分布

​          如要创建线性布局，让每个子视图使用大小相同的屏幕空间，请将每个视图的 android:layout_height 设置为 "0dp"（针对垂直布局），或将每个视图的 android:layout_width 设置为 "0dp"（针对水平布局）。然后，请将每个视图的 android:layout_weight 设置为 "1"。

#### 2.4.1.3 实例代码

```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:paddingLeft="16dp"
    android:paddingRight="16dp"
    android:orientation="vertical" >
    <EditText
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="@string/to" />
    <EditText
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="@string/subject" />
    <EditText
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="1"
        android:gravity="top"
        android:hint="@string/message" />
    <Button
        android:layout_width="100dp"
        android:layout_height="wrap_content"
        android:layout_gravity="right"
        android:text="@string/send" />
</LinearLayout>
```

### 2.4.2 相对布局

​        RelativeLayout 是一个以相对位置显示子视图的视图组。每个视图的位置可以指定为相对于同级元素的位置或相对于父级 RelativeLayout 区域的位置。

![](E:\01developer\02code\05android\android-笔记\imgs\02布局\relativelayout.png)

​        RelativeLayout 是一个非常强大的界面设计实用工具，因为它可以消除嵌套视图组并使布局层次结构保持扁平  化，从而提高性能。

#### 2.4.2.1 放置视图

​         RelativeLayout 可以指定子视图相对于父视图或彼此（由 ID 确定）的位置。因此，您可以按照右边框对齐两个元素，或者使它们一上一下，屏幕居中，左侧居中，等等。默认情况下，所有子视图均绘制在布局的左上角，因此您必须使用 RelativeLayout.LayoutParams 中提供的各种布局属性定义每个视图的位置。

- android:layout_alignParentTop：如果为 "true"，会将此视图的上边缘与父视图的上边缘对齐。
- android:layout_centerVertical：如果为 "true"，会将此子级在父级内垂直居中。
- android:layout_below：将此视图的上边缘放置在使用资源 ID 指定的视图下方。
- android:layout_toRightOf：将此视图的左边缘放置在使用资源 ID 指定的视图右侧。

#### 2.4.2.2 代码示例

```
<?xml version="1.0" encoding="utf-8"?>
    <RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:paddingLeft="16dp"
        android:paddingRight="16dp" >
        <EditText
            android:id="@+id/name"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:hint="@string/reminder" />
        <Spinner
            android:id="@+id/dates"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_below="@id/name"
            android:layout_alignParentLeft="true"
            android:layout_toLeftOf="@+id/times" />
        <Spinner
            android:id="@id/times"
            android:layout_width="96dp"
            android:layout_height="wrap_content"
            android:layout_below="@id/name"
            android:layout_alignParentRight="true" />
        <Button
            android:layout_width="96dp"
            android:layout_height="wrap_content"
            android:layout_below="@id/times"
            android:layout_alignParentRight="true"
            android:text="@string/done" />
    </RelativeLayout>
```



# 3 Activity

​        Activity 类是 Android 应用的关键组件，而 Activity 的启动和组合方式则是该平台应用模型的基本组成部分。

## 3.1 Activity 简介

​         Activity 类是 Android 应用的关键组件，而 Activity 的启动和组合方式则是该平台应用模型的基本组成部分。应用是通过 main() 方法启动的，它会调用与其生命周期特定阶段相对应的特定回调方法来启动 Activity 实例中的代码。

### 3.1.1 Activity 的概念

​      移动应用体验与桌面体验的不同之处在于，用户与应用的互动并不总是在同一位置开始，而是经常以不确定的方式开始。例如，如果您从主屏幕打开电子邮件应用，可能会看到电子邮件列表，如果您通过社交媒体应用启动电子邮件应用，则可能会直接进入电子邮件应用的邮件撰写界面。

​       Activity 类的目的就是促进这种范式的实现。当一个应用调用另一个应用时，调用方应用会调用另一个应用中的 Activity，而不是整个应用。

​       大多数应用包含多个屏幕，这意味着它们包含多个 Activity。通常，应用中的一个 Activity 会被指定为主 Activity，这是用户启动应用时出现的第一个屏幕。然后，每个 Activity 可以启动另一个 Activity，以执行不同的操作。要在应用中使用 Activity，您必须在应用的清单中注册关于 Activity 的信息，并且必须适当地管理 Activity 的生命周期。

### 3.1.2 配置清单

要使应用能够使用 Activity，您必须在清单中声明 Activity 及其特定属性。

#### 3.1.2.1 声明 Activity

​       请打开清单文件，并添加 <activity> 元素作为 <application> 元素的子元素。

```
    <manifest ... >
      <application ... >
          <activity android:name=".ExampleActivity" />
          ...
      </application ... >
      ...
    </manifest >
```

#### 3.1.2.2 声明 intent 过滤器

​        Intent 过滤器是 Android 平台的一项非常强大的功能。

```
        <activity android:name=".MainActivity">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
```



## 3.2 管理 Activity 生命周期

​        Activity是支持屏幕或UI的Java代码。用户界面的构建块就是Activity。 Activity类是Android中的一个预定义类，每个拥有UI的应用程序都必须继承它来创建窗口。Activity的一个生命周期描述了一个Activity开始启动后的进程，直到应用程序关闭。 包括Activity暂时停止的进程，恢复等等。

![](http://www.yiibai.com/uploads/images/201712/1912/991141221_91702.png)

| 回调方法  | 描述                                                         |
| :-------: | ------------------------------------------------------------ |
| onCreate  | 它会在系统创建您的 Activity 时触发。您的实现应该初始化 Activity 的基本组件 |
|  onStart  | onCreate() 退出后，Activity 将进入“已启动”状态，并对用户可见。 |
| onResume  | 系统会在 Activity 开始与用户互动之前调用此回调。此时，该 Activity 位于 Activity 堆栈的顶部，并会捕获所有用户输入。应用的大部分核心功能都是在 onResume() 方法中实现的。 |
|  onPause  | 当 Activity 失去焦点并进入“已暂停”状态时，系统就会调用 onPause()。 |
|  onStop   | 当 Activity 对用户不再可见时，系统会调用 onStop()。出现这种情况的原因可能是 Activity 被销毁，新的 Activity 启动，或者现有的 Activity 正在进入“已恢复”状态并覆盖了已停止的 Activity。 |
| onRestart | 当处于“已停止”状态的 Activity 即将重启时，系统就会调用此回调。 |
| onDestroy | 系统会在销毁 Activity 之前调用此回调。                       |



## 3.3 Intent进行页面跳转

​         intent是android程序中各组件之间进行交互的一种重要方式，它不仅可以指明当前组件要执行的动作，还可以在不同组件之间进行传递数据。intent一般可被用于启动活动，启动服务以及发送广播等场景。

### 3.3.1 显式 Intent

​       通过提供目标应用的软件包名称或完全限定的组件类名来指定可处理 Intent 的应用。通常，您会在自己的应用中使用显式 Intent 来启动组件，这是因为您知道要启动的 Activity 或服务的类名。例如，您可能会启动您应用内的新 Activity 以响应用户操作，或者启动服务以在后台下载文件。

#### 3.3.1.1 启动对应的activity

##### 3.3.1.1.1 Componen

```
Intent intent = new Intent(this, SecondActivity.class);  
startActivity(intent);  
```

##### 3.3.1.1.2 setComponent

```
Intent intent = new Intent();    
intent.setClass(this, SecondActivity.class);    
startActivity(intent);  
```



#### 3.3.1.2 传递参数

##### 3.3.1.2.1 Extra

```
Intent intent = new Intent();
intent.setClass(this,NextAcitivity.class);
intent.putExtra("key",value);
intent.putExtra(int,value);
```

##### 3.3.1.2.2 Bundle传值

```
Intent intent = new Intent();
intent.setClass(this,NextAcitivity.class);
Bundle bundle = new Bundle();
bundle.putString("key",value);
intent.putExtras(bundle);
startAcitivity(intent);
```

##### 3.3.1.2.3 Acitivity里取值

```
String value = getAcitivity().getIntent().getExtras("key");
```

#### 3.3.1.3 获取返回值

（1）从第一个页面跳转到第二个页面

```
Intent intent = new Intent();
intent.setClass(A-Acitivity,B-Acitivity);
startAcitivityForResult(intent, requestCode);
```

*requestCode是请求识别码*

（2）第二个页面返回数据

```
Intent intent = new Intent();
Bundle bundle = new Bundle();
bundle.putString("key",value);
... //放你的数据
intent.putExtras(bundle);
getActivity().setResult(RESULT_OK, intent);//RESULT_OK是resultCode的值
finish();
```

（3）第一个页面接受第二个页面的值

```
@Override
    public void onActivityResult(int requestCode, int resultCode, Intent data) {

        if (resultCode == RESULT_OK){
            String value = data.getExtras().getString("key");
            ...//接受到这个数据以后，把数据在A中使用吧！
        }
    }
```



### 3.3.2 隐式 Intent

​       不会指定特定的组件，而是声明要执行的常规操作，从而允许其他应用中的组件来处理。例如，如需在地图上向用户显示位置，则可以使用隐式 Intent，请求另一具有此功能的应用在地图上显示指定的位置。

​        AndroidManifest.xml文件中，首先被调用的Activity要有一个带有<intent-filter>并且包含<action>的Activity，设定它能处理的Intent，并且category设为"android.intent.category.DEFAULT"。action的name是一个字符串，可以自定义，例如这里设成为"mark"：

```
<activity  
    android:name="com.example.app.SecondActivity">  
    <intent-filter>  
        <action android:name="mark"/>  
        <category android:name="android.intent.category.DEFAULT"/>  
    </intent-filter>  
</activity>  
```

然后，在MainActivity，才可以通过这个action name找到上面的Activity。下面两种方式分别通过setAction和构造方法方法设置Action，两种方式效果相同。

（1）setAction方法

```
Intent intent = new Intent();  
intent.setAction("mark");  
startActivity(intent);  
```

（2）构造方法直接设置Action

```
Intent intent = new Intent("mark");  
startActivity(intent);  
```



### 3.3.3 Intent用法

（1）调用拨号程序

```
// 直接拨打电话，需要加上权限 <uses-permission android:name="android.permission.CALL_PHONE" />
Uri callUri = Uri.parse("tel:10010"); 
Intent intent = new Intent(Intent.ACTION_CALL, callUri); 
```

（2）发送短信

```
Uri uri = Uri.parse("smsto:10010");
Intent intent = new Intent(Intent.ACTION_SENDTO, uri);
intent.putExtra("sms_body", "Hello");
startActivity(intent);
```

（3）通过浏览器打开网页

```
// 打开百度主页
Uri uri = Uri.parse("https://www.baidu.com");
Intent intent = new Intent(Intent.ACTION_VIEW, uri);
startActivity(intent);
```

（4）选择图片

```
Intent intent = new Intent(Intent.ACTION_GET_CONTENT);
intent.setType("image/*");
startActivityForResult(intent, 2);
```

（5）拍照

```
 // 打开拍照程序
Intent intent = new Intent(MediaStore.ACTION_IMAGE_CAPTURE);
startActivityForResult(intent, 1);
```



### 3.4 activity的启动模式

### 3.4.1 任务栈

​       任务栈Task，是一种用来放置Activity实例的容器，他是以栈的形式进行盛放，也就是所谓的先进后出，主要有2个基本操作：压栈和出栈，其所存放的Activity是不支持重新排序的，只能根据压栈和出栈操作更改Activity的顺序。启动一个Application的时候，系统会为它默认创建一个对应的Task，用来放置根Activity。默认启动Activity会放在同一个Task中，新启动的Activity会被压入启动它的那个Activity的栈中，并且显示它。当用户按下回退键时，这个Activity就会被弹出栈，按下Home键回到桌面，再启动另一个应用，这时候之前那个Task就被移到后台，成为后台任务栈，而刚启动的那个Task就被调到前台，成为前台任务栈，手机页面显示的就是前台任务栈中的栈顶元素。

### 3.4.2 四种启动模式

（1）standard：标准模式

​        在清单文件中声明 Activity 时，如果不设置Activity的启动模式，系统会 默认 将其设置为standard。每次启动一个标准模式的Activity都会重新创建一个新的实例，不管这个Activity之前是否已经存在实例，一个任务栈中可以有多个实例，每个实例也可以属于不同的任务栈，谁启动了这个Activity，那么这个Activity实例就运行在启动它的那个Activity所在的栈中 。

（2）singleTop：栈顶复用模式

​         在这种模式下，如果新启动的Activity已经位于任务战的栈顶，那么此Activity不会被重新创建，只会重新调用 **onNewIntent** 方法，这个Activity的onCreate、onStart都不会被系统调用。如果新Activity实例已经存在但不在栈顶，那么重新创建 Activity 并放入栈顶。
（3）singleTask：栈内复用模式

​       这是一种单实例模式，一个栈中同一个Activity只存在唯一一个实例，无论是否在栈顶，只要存在实例，都不会重新创建，和 singleTop 一样会重新调用 onNewIntent 方法。需要注意的是：如果一个Activity被设置为singleTask模式，那么当栈内已经存在该Activity实例时，再启动该Activity，会让该Activity实例之上的Activity被出栈。举个例子：有四个Activity 分别是 A、B、C和D,A是singleTask模式，当先执行A->B->C->D时，A在栈内已存在实例，此时再调用D->A启动A时，会让A实例之上的B、C、D都出栈。一般项目的MainActivity都设置为此模式，方便放回首页和清空中间Activity。

（4）singleInstance：单实例模式

​        这是一种加强的singleTask模式，它除了具有singleTask模式的所有特性外，还加强了一点，那就是此种模式的Activity只能单独地位于一个任务栈中，不同的应用去打开这个activity 共享公用的同一个activity。他会运行在自己单独，独立的任务栈里面，并且任务栈里面只有他一个实例存在。应用场景：呼叫来电界面。这种模式的使用情况比较罕见，在Launcher中可能使用。或者你确定你需要使Activity只有一个实例。

### 3.4.3 启动模式的设置

（1）在AndroidMainifest设置

```
<activity 
    android:name="com.demo.Main4Activity"
    //通过android:launchMode属性设置
    android:launchMode="singleTask"/>
```

（2）通过Intent设置标志位

```
Intent inten = new Intent (ActivityA.this,ActivityB.class);
//通过Intent的Flag设置
intent,addFlags(Intent,FLAG_ACTIVITY_NEW_TASK);
startActivity(intent); 
```

| 标记位属性               | **含义**                                                     |
| ------------------------ | ------------------------------------------------------------ |
| FLAG_ACTIVITY_SINGLE_TOP | 栈顶复用模式（`SingleTop`）                                  |
| FLAG_ACTIVITY_NEW_TASK   | 栈内复用模式（`SingleTask`）                                 |
| FLAG_ACTIVITY_CLEAR_TOP  | 有位于其上层的Activity都要移除，`SingleTask`模式默认具有此标记效果 |



# 4 开发组件

## 4.1 常用的组件

### 4.1.1 EditText

#### 4.1.1.1 设置默认提示文本

```
android:hint="默认提示文本"
android:textColorHint="#95A1AA"
```

#### 4.1.1.2 EditText输入类型

```
android:inputType="number"  
android:inputType="numberSigned"  
android:inputType="numberDecimal"  
android:inputType="phone"//拨号键盘  
android:inputType="datetime"  
android:inputType="date"//日期键盘  
android:inputType="time"//时间键盘
```

#### 4.1.1.3 设置最小行

```
android:minLines="3"
```

#### 4.1.1.4 设置最大行

```
android:maxLines="5"
```

#### 4.1.1.5 四周的间隔距离

*使用***margin***相关属性增加组件相对其他控件的距离*

```
android:marginTop = "5dp" 
```

#### 4.1.1.6 内部文字与边框间的距离

*使用***padding***增加组件内文字和组件边框的距离*

```
android:paddingTop = "5dp"
```

#### 4.1.1.7 设置字与字之间的距离

```
android:textScaleX="1.5"    //设置字与字的水平间隔
```

### 4.1.2 ImageView

#### 4.1.2.1 src属性和background属性的区别

ImageView有两个可以设置图片的属性，分别是：src和background

- background：通常指的都是背景,而src指的是内容!!
- src：填入图片时,是按照图片大小直接填充,并不会进行拉伸而使用background填入图片,则是会根据ImageView给定的宽度来进行拉伸

```
<ImageView
            android:id="@+id/image_view"
            android:layout_width="300dp"
            android:layout_height="100dp"
            android:layout_centerInParent="true"
            android:src="@drawable/cattle"
            android:background="@drawable/background"
             />
```

#### 4.1.2.2 scaleType设置缩放类型

- **fitXY**:对图像的横向与纵向进行独立缩放,使得该图片完全适应ImageView,但是图片的横纵比可能会发生改变
- **fitStart**:保持纵横比缩放图片,知道较长的边与Image的编程相等,缩放完成后将图片放在ImageView的左上角
- **fitCenter**:同上,缩放后放于中间;
- **fitEnd**:同上,缩放后放于右下角;
- **center**:保持原图的大小，显示在ImageView的中心。当原图的size大于ImageView的size，超过部分裁剪处理。
- **centerCrop**:保持横纵比缩放图片,知道完全覆盖ImageView,可能会出现图片的显示不完全
- **centerInside**:保持横纵比缩放图片,直到ImageView能够完全地显示图片
- **matrix**:默认值，不改变原图的大小，从ImageView的左上角开始绘制原图， 原图超过ImageView的部分作裁剪处理

```
        <ImageView
            android:id="@+id/image_view"
            android:layout_width="300dp"
            android:layout_height="200dp"
            android:background="#000000"
            android:layout_centerInParent="true"
            android:src="@drawable/cattle"
            android:scaleType="fitStart"
             />
```

### 4.1.3 ProgressBar

​       ProgressBar的应用场景很多，比如 用户登录时，后台在发请求，以及等待服务器返回信息，这个时候会用到进度条；或者当在进行一些比较 耗时的操作，需要等待一段较长的时间，这个时候如果没有提示，用户可能会以为程序Carsh或者手机死机 了，这样会大大降低用户体验，所以在需要进行耗时操作的地方，添加上进度条，让用户知道当前的程序 在执行中，也可以直观的告诉用户当前任务的执行进度等！

#### 4.1.3.1 常用属性讲解与基础实例

常用属性详解：

- android:**max**：进度条的最大值
- android:**progress**：进度条已完成进度值
- android:**progressDrawable**：设置轨道对应的Drawable对象
- android:**indeterminate**：如果设置成true，则进度条不精确显示进度
- android:**indeterminateDrawable**：设置不显示进度的进度条的Drawable对象
- android:**indeterminateDuration**：设置不精确显示进度的持续时间
- android:**secondaryProgress**：二级进度条，类似于视频播放的一条是当前播放进度，一条是缓冲进度，前者通过progress属性进行设置！

相关方法

- **getMax**()：返回这个进度条的范围的上限
- **getProgress**()：返回进度
- **getSecondaryProgress**()：返回次要进度
- **incrementProgressBy**(int diff)：指定增加的进度
- **isIndeterminate**()：指示进度条是否在不确定模式下
- **setIndeterminate**(boolean indeterminate)：设置不确定模式下

```
    <!-- 系统提供的圆形进度条,依次是大中小 -->

    <ProgressBar
        style="@android:style/Widget.ProgressBar.Small"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content" />

    <ProgressBar
        android:layout_width="wrap_content"
        android:layout_height="wrap_content" />

    <ProgressBar
        style="@android:style/Widget.ProgressBar.Large"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content" />

    <!--系统提供的水平进度条-->
    <ProgressBar
        style="@android:style/Widget.ProgressBar.Horizontal"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:max="100"
        android:progress="18" />

    <ProgressBar
        style="@android:style/Widget.ProgressBar.Horizontal"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="10dp"
        android:indeterminate="true" />
```

## 4.2 自定义控件

### 4.2.1 自定义ViewGroup

![](./imgs/clipboard.png)

所有的控件都是直接或者间接继承自View

### 4.2.2 通过组合的方式创建view

```
public class MyView extends RelativeLayout {

 public MyView(final Context context, AttributeSet attrs) {
  super(context, attrs);
  View.inflate(context, R.layout.my_view, this);
    }
}
```



## 4.3 ListView



#### 4.3.1 MVC模式的简单理解

![](https://www.runoob.com/wp-content/uploads/2015/09/11147289.jpg)

- **Model**：通常可以理解为数据,负责执行程序的核心运算与判断逻辑,,通过view获得用户 输入的数据,然后根据从数据库查询相关的信息,最后进行运算和判断,再将得到的结果交给view来显示
- **view**:用户的操作接口,说白了就是GUI,应该使用哪种接口组件,组件间的排列位置与顺序都需要设计
- **Controller**:控制器,作为model与view之间的枢纽,负责控制程序的执行流程以及对象之间的一个互动



### 4.3.2 简单ListView

1，设置布局

```
    <ListView
        android:id="@+id/list_view"
        android:layout_width="match_parent"
        android:layout_height="match_parent"/>
```

2，创建ArrayAdapter

```
  private String[] datas={"苹果公司" ,"google公司","华为公司","腾讯公司","阿里巴巴","亚马逊","特斯拉","思科","三星","联发科","台积电"};
ArrayAdapter<String> adpter=new ArrayAdapter<String>(MainActivity.this,android.R.layout.simple_list_item_1,datas);
```

3，设置listView

```
listView.setAdapter(adpter);
```

ListView用来展示大量数据，我们先将数据准备好，比如这里的datas数组。不过数据无法直接传递给ListView,需要借助适配器来完成。ArrayAdapter就是Android提供的一个适配器的实现类，它可以通过泛型来指定要适配的数据类型，然后在构造函数中把要适配的数据传入。

### 4.3.3 Adapter概念解析

![](https://www.runoob.com/wp-content/uploads/2015/09/77919389.jpg)

- **BaseAdapter**：抽象类，实际开发中我们会继承这个类并且重写相关方法，用得最多的一个Adapter！
- **ArrayAdapter**：支持泛型操作，最简单的一个Adapter，只能展现一行文字~
- **SimpleAdapter**：同样具有良好扩展性的一个Adapter，可以自定义多种效果！
- **SimpleCursorAdapter**：用于显示简单文本类型的listView，一般在数据库那里会用到，不过有点过时， 不推荐使用！

### 4.3.4 自定义ListView

1，定义实体类

```
public class User {
    private int img;
    private String name;
    private String infor;
    private String time;

    public User(int img, String name, String infor, String time) {
        this.img = img;
        this.name = name;
        this.infor = infor;
        this.time = time;
    }
}
```

2，创建BaseAdapter对象

```
public class UserAdapter extends BaseAdapter {

    List<User> lists;
    Context context;
    private LayoutInflater mInflater;//布局装载器对象
    public UserAdapter(List<User> lists, Context context){
        this.lists=lists;
        this.context=context;
        mInflater = LayoutInflater.from(context);
    }

    /**
     *
     * @return  填充的数据集数
     */
    @Override
    public int getCount() {
        return lists==null?0: lists.size();
    }

    /**
     *
     * @param position
     * @return  数据集中指定索引对应的数据项
     */
    @Override
    public Object getItem(int position) {
        return lists==null?null:lists.get(position);
    }

    /**
     *
     * @param position
     * @return  指定行所对应的ID
     */
    @Override
    public long getItemId(int position) {
        return position;
    }

    @Override
    public View getView(int position, View convertView, ViewGroup parent) {

        View view = mInflater.inflate(R.layout.user_view,null);

        TextView icon = view.findViewById(R.id.img);
        icon.setBackgroundResource(lists.get(position).getImg());

        TextView name = view.findViewById(R.id.name);
        name.setText(lists.get(position).getName());

        TextView infor = view.findViewById(R.id.infor);
        infor.setText(lists.get(position).getInfor());

        TextView time = view.findViewById(R.id.text_view_time);
        time.setText(lists.get(position).getTime());
        return view;
    }
}
```

3 设置数据

```
        listView = this.findViewById(R.id.list_view2);
        for (int i = 0; i < icons.length; i++) {
            User user = new User(icons[i], "姓名" + i, "信息" + i, "星期" + i);
            list.add(user);
        }
        UserAdapter userAdapter = new UserAdapter(list,this);
        listView.setAdapter(userAdapter);
```



### 4.3.4 相关属性

#### 4.3.4.1 表头表尾分割线的设置

- **footerDividersEnabled**：是否在footerView(表尾)前绘制一个分隔条,默认为true
- **headerDividersEnabled**:是否在headerView(表头)前绘制一个分隔条,默认为true
- **divider**:设置分隔条,可以用颜色分割,也可以用drawable资源分割
- **dividerHeight**:设置分隔条的高度

- **addHeaderView(View v)**：添加headView(表头),括号中的参数是一个View对象
- **addFooterView(View v)**：添加footerView(表尾)，括号中的参数是一个View对象
- **addHeaderView(headView, null, false)**：和前面的区别：设置Header是否可以被选中
- **addFooterView(View,view,false)**：同上

#### 4.3.4.2 设置点击颜色

*如果你为ListView设置了一个图片作为Background的话，当你拖动或者点击listView空白位置会发现 item都变成黑色了，这是时候我们可以通过这个***cacheColorHint***将颜色设置为透明:#00000000*

#### 4.3.4.3 隐藏滑动条

*通过设置：android:scrollbars="none" 或者 setVerticalScrollBarEnabled(true); 解决这个问题！*

### 4.3.5 BaseAdapter优化

#### 4.3.5.1 复用ConvertView

```
    public View getView(int position, View convertView, ViewGroup parent) {

        if(convertView==null)
            convertView = mInflater.inflate(R.layout.user_view,null);
            
        return view;
    }
```

#### 4.3.5.2 ViewHolder重用组件

```
@Override
public View getView(int position, View convertView, ViewGroup parent) {
    ViewHolder holder = null;
    if(convertView == null){
        convertView = LayoutInflater.from(mContext).inflate(R.layout.item_list_animal,parent,false);
       
        convertView.setTag(holder);   //将Holder存储到convertView中
    }else{
        holder = (ViewHolder) convertView.getTag();
    }
    holder.img_icon.setBackgroundResource(mData.get(position).getaIcon());

    return convertView;
}

static class ViewHolder{
    ImageView img_icon;
    TextView txt_aName;
    TextView txt_aSpeak;
}
```

























































## 4.4 RecyclerView



# 5 Fragment

## 5.1 Fragment使用方式

## 5.2 生命周期

## 5.3 动态布局技巧



# 6 网络

## 6.1 联网

## 6.2 异步处理



# 7 应用架构

## 7.1 移动应用用户体验

​       在大多数情况下，桌面应用会将桌面或程序启动器当做单个入口点，然后作为单个整体流程运行。Android 应用则不然，它们的结构要复杂得多。典型的 Android 应用包含多个应用组件，包括 Activity、Fragment、Service、内容提供程序和广播接收器。

​       您需要在应用清单中声明其中的大多数应用组件。Android 操作系统随后会使用此文件来决定如何将您的应用集成到设备的整体用户体验中。鉴于正确编写的 Android 应用包含多个组件，并且用户经常会在短时间内与多个应用进行互动，因此应用需要适应不同类型的用户驱动型工作流和任务。

​        例如，思考一下当您在自己喜欢的社交网络应用中分享照片时会发生什么：

- 该应用将触发相机 intent。Android 操作系统随后会启动相机应用来处理请求。此时，用户已离开社交网络应用，但他们的体验仍然是无缝的。
- 相机应用可能会触发其他 intent（如启动文件选择器），而这可能会再启动一个应用。
- 最后，用户返回社交网络应用并分享照片。

​       在此过程中，用户随时可能会被电话或通知打断。处理之后，用户希望能够返回并继续分享照片。这种应用跳跃行为在移动设备上很常见，因此您的应用必须正确处理这些流程。

​       移动设备的资源也很有限，因此操作系统可能会随时终止某些应用进程，以便为新的进程腾出空间。

​       鉴于这种环境条件，您的应用组件可以不按顺序地单独启动，并且操作系统或用户可以随时销毁它们。由于这些事件不受您的控制，因此您不应在应用组件中存储任何应用数据或状态，并且应用组件不应相互依赖。

## 6.2 架构原则

如果您不应使用应用组件存储应用数据和状态，那么您应该如何设计应用呢？

### 6.2.1 分离关注点

​       一种常见的错误是在一个 Activity 或 Fragment 中编写所有代码。这些基于界面的类应仅包含处理界面和操作系统交互的逻辑。您应尽可能使这些类保持精简，这样可以避免许多与生命周期相关的问题。

​        请注意，您并非拥有 Activity 和 Fragment 的实现；它们只是表示 Android 操作系统与应用之间关系的粘合类。操作系统可能会根据用户互动或因内存不足等系统条件随时销毁它们。为了提供令人满意的用户体验和更易于管理的应用维护体验，您最好尽量减少对它们的依赖。



### 6.2.2 模型驱动界面

​       应该通过模型驱动界面。模型是负责处理应用数据的组件。它们独立于应用中的 View 对象和应用组件，因此不受应用的生命周期以及相关的关注点的影响。

持久性是理想之选，原因如下：

- 如果 Android 操作系统销毁应用以释放资源，用户不会丢失数据。
- 当网络连接不稳定或不可用时，应用会继续工作。

## 6.3 应用架构

### 5.3.1 概览

该图显示了设计应用后所有模块应如何彼此交互

![](./imgs/应用架构/final-architecture.png)

​        每个组件仅依赖于其下一级的组件。例如，Activity 和 Fragment 仅依赖于视图模型。存储区是唯一依赖于其他多个类的类；在本例中，存储区依赖于持久性数据模型和远程后端数据源。

### 6.3.2 构建界面

界面由 Fragment UserProfileFragment 及其对应的布局文件 user_profile_layout.xml 组成。

- **用户 ID**：用户的标识符。
- **用户对象**：用于存储用户详细信息的数据类。

ViewModel 对象为特定的界面组件（如 Fragment 或 Activity）提供数据，并包含数据处理业务逻辑，以与模型进行通信。例如，ViewModel 可以调用其他组件来加载数据，还可以转发用户请求来修改数据。ViewModel 不了解界面组件，因此不受配置更改（如在旋转设备时重新创建 Activity）的影响。

定义了以下文件：

- user_profile.xml：屏幕的界面布局定义。
- UserProfileFragment：显示数据的界面控制器。
- UserProfileViewModel：准备数据以便在 UserProfileFragment 中查看并对用户互动做出响应的类。

UserProfileViewModel

```
class UserProfileViewModel : ViewModel() {
       val userId : String = TODO()
       val user : User = TODO()
}    
```

UserProfileFragment

```
    class UserProfileFragment : Fragment() {
       // To use the viewModels() extension function, include
       // "androidx.fragment:fragment-ktx:latest-version" in your app
       // module's build.gradle file.
       private val viewModel: UserProfileViewModel by viewModels()

       override fun onCreateView(
           inflater: LayoutInflater, container: ViewGroup?,
           savedInstanceState: Bundle?
       ): View {
           return inflater.inflate(R.layout.main_fragment, container, false)
       }
    }
```

UserProfileViewModel

```
    class UserProfileViewModel(
       savedStateHandle: SavedStateHandle
    ) : ViewModel() {
       val userId : String = savedStateHandle["uid"] ?:
              throw IllegalArgumentException("missing user id")
       val user : User = TODO()
    }

    // UserProfileFragment
    private val viewModel: UserProfileViewModel by viewModels(
       factoryProducer = { SavedStateVMFactory(this) }
       ...
    )
```

https://developer.android.google.cn/jetpack/docs/guide

# 7 组件优化