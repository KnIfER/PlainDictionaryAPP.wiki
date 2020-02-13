## 《PlainDict 使用手册》 第一篇：平典的文件构成与加载逻辑等。（技术向）
### 一、词典加载。
&emsp;&emsp;点击“≡”按钮呼出左侧栏，点击“添加词典”呼出[内置文件浏览器](#2-%E6%96%87%E4%BB%B6%E6%B5%8F%E8%A7%88%E5%99%A8%E9%9A%90%E8%97%8F%E5%8A%9F%E8%83%BD)。  
&emsp;&emsp;长按选择一个文件夹，继而可扫描文件夹。  
&emsp;&emsp;打开词典文件会自动更新失效的记录。（根据文件名）  
&emsp;&emsp;可加载任意位置的词典文件，利用[内置文件浏览器](#2-%E6%96%87%E4%BB%B6%E6%B5%8F%E8%A7%88%E5%99%A8%E9%9A%90%E8%97%8F%E5%8A%9F%E8%83%BD)的收藏夹功能，用户可随意导航。  
  
&emsp;&emsp;关于词典主目录：[主程序](#6-%E4%B8%BB%E7%A8%8B%E5%BA%8F%E5%92%8C%E6%B5%AE%E5%8A%A8%E6%90%9C%E7%B4%A2)启动时会扫描主目录（浅层扫描），自动添加新的词典至[缓冲组](#3-%E7%BC%93%E5%86%B2%E7%BB%84%E6%96%87%E4%BB%B6)。  


### 二、词典管理。
&emsp;&emsp;在词典管理中心修改排序。“[全部词典](#4-%E5%85%A8%E9%83%A8%E8%AF%8D%E5%85%B8%E6%96%87%E4%BB%B6sdcardplodconfigmdlibstxt)”会记录所有添加过的词典。  
&emsp;&emsp;[分组配置](#5-%E5%88%86%E7%BB%84%E6%96%87%E4%BB%B6sdcardplodconfigset)一律保存在“/sdcard/PLOD/CONFIG/”文件夹下，是多个文本文件。  
&emsp;&emsp;分组配置不仅记录了词典的[相对或绝对路径](#1-%E8%AF%8D%E5%85%B8%E7%9B%B8%E5%AF%B9%E8%B7%AF%E5%BE%84)，还通过[:F:A:C:Z:H]前缀记录着各个词典的角色功能，5个字母分别代表：构词库、发音库、点译词库、默认折叠、隐藏词典。  
&emsp;&emsp;批量操作示意图：  
![image](https://raw.githubusercontent.com/wiki/KnIfER/PlainDictionaryAPP/IMG/词典管理器长按.jpg)  



### 三、各词典配置、重载页面、书签的保存位置。

* (3.3以前) 旧保存路径：`/sdcard/PLOD/bmDBs/.词典相对路径斜杠替换成点/` 文件夹下的 bookmarks.sql 与 spec.bin。  
```
例1:/sdcard/PLOD/bmDBs/.星辰变.txt/bookmarks.sql  
例2:/sdcard/PLOD/bmDBs/.storage.emualted.0.download.星辰变.txt/bookmarks.sql  
```
  
&emsp;&emsp;其中,数据库用于保存书签（表t1）与重载页面（表t2）。存取都依赖于条目是第几个条目。因此升级mdx词库或者使用改版的同名词库，词条数目不一致的话，可能会导致失效。  
spec.bin用于保存每个词典独立的配置。  
  
  
* (3.3以后) 新保存路径：`/sdcard/PLOD/bmDBs/.词典文件名称无后缀/` 文件夹下的 bookmarks.sql 与 spec.bin。  
```
例1:/sdcard/PLOD/bmDBs/.星辰变.txt/bookmarks.sql  
例2:/sdcard/PLOD/bmDBs/.星辰变.txt/bookmarks.sql  
``` 

&emsp;&emsp;**从此，不再分别对待不同位置的同名词典文件。**
 
#### &emsp;● (3.5以后) 新配置路径：  

&emsp;&emsp;为减少文件碎片，更加谨慎地使用文件系统，故将各词典的 spec.bin 统一合并至`/sdcard/PLOD/bmDBs/.spec.bin`。  
&emsp;&emsp;格式为：`文件名/[二进制数据]\n  `多行文件。  
&emsp;&emsp;随着词典总数的增大而增大，100 个词典文件产生约 10kb 数据。  
&emsp;&emsp;重命名、同时修改多个词典配置时，重写所有数据。只修改一个词典配置时，使用随机读写修改一小部分数据，写入操作只在切到桌面或任务管理器时统一发生。  
&emsp;&emsp;和启动组一样，总配置缓存在内存，反复启动程序不重复读取。

\
\
\
附注：
#### [1] 词典相对路径：
&emsp;&emsp;指相对于主目录的路径，均不以“/”开头。  
&emsp;&emsp;例：  
```
绝对路径：/storage/emualted/0/download/星辰变.txt
词典主目录：/storage/emualted/0/download
得相对路径：星辰变.txt
```

#### [2] 文件浏览器隐藏功能：
&emsp;&emsp;长按左上角的文件夹图标可呼出底栏，长按底栏“三个点”可迅速导航至文件夹与文件的分界线。  
&emsp;&emsp;点击文件夹图标来显示或隐藏收藏夹。

#### [3] 缓冲组文件：
&emsp;&emsp;`/sdcard/Android/data/com.knziha.plod.plaindict/files/default.txt`  
&emsp;&emsp;主程序首次启动时，若缓冲组文件存在且大小不为零，则读取缓冲组记录的词典路径，否则读取分组文件，它们都是启动组。  
&emsp;&emsp;启动组缓存在内存中，反复启动软件不再重新读取。  
&emsp;&emsp;若开启懒加载（默认开启），启动组只实例化一个词典，否则立即实例化所有词典。  

#### [4] 全部词典文件：/sdcard/PLOD/CONFIG/mdlibs.txt

#### [5] 分组文件：/sdcard/PLOD/CONFIG/*.set
&emsp;&emsp;分组次序文件：`/sdcard/PLOD/CONFIG/AllModuleSets.txt`  
&emsp;&emsp;浮动搜索不读取缓冲组文件，而是直接读取分组文件。  
&emsp;&emsp;主程序在切换分组时，会首先干掉缓冲组（已占空间变为 0.0 Byte），然后加载相应分组。  
&emsp;&emsp;主程序在修改分组时，会将分组写入至缓冲组。提交时，才会写回分组文件。  

#### [6] 主程序和浮动搜索：
&emsp;&emsp;主程序是主界面，只启动一个。而浮动搜索可相层叠启动。  
&emsp;&emsp;单实例浮动搜索：也只有一个。通过分享、监听版监听启动的是单实例浮动搜索，反复启动单实例不会造成内存波动和重复读盘，非常节省资源。  
&emsp;&emsp;多实例浮动搜索：通过民间的 ColorDict 接口或者标准的文字处理接口启动的是多实例浮动搜索。多实例会附着在调用者上面，层层相叠。调用者可能是第三方软件，也可以是单/多实例的浮动搜索，抑或是主程序。  

&emsp;&emsp;浮动搜索主要用来配合其他阅读器软件，比如：静读天下、EzPdfReader、网络浏览器。

![image](https://raw.githubusercontent.com/wiki/KnIfER/PlainDictionaryAPP/IMG/提示方法.jpg)  

&emsp;&emsp;注意，要想使用安卓的分享功能调用浮动搜索，必须先在设置中将分享目标设为浮动搜索。

























































