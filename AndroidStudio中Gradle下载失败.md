在download gradle-7.5-bin.zip环节失败，猜测是网络的问题，打开了项目文件夹下的`\gradle\wrapper\gradle-wrapper.properties`文件；

发现其中一行：

`distributionUrl=https\://services.gradle.org/distributions/gradle-7.5-bin.zip`

我把这个网址拿到Google浏览器（删掉了冒号前的`'\'`符号）发现可以下载到gradle-7.5-bin.zip

那应该就不是网络问题。

突然有发现这里的`'\'`本身就是不需要的
![Snipaste_2023-03-05_22-27-32](https://user-images.githubusercontent.com/89308523/222966783-426f36cf-c0d6-4765-9518-3fd701b7c71d.png)

> **_于是在gradle-wrapper.properties文件中直接删掉了这个`'\'`，重新Sync一次_**


![Snipaste_2023-03-05_22-04-40](https://user-images.githubusercontent.com/89308523/222966846-801e3aba-4b99-4608-81cd-73d627072d08.png)

发现可以下载了，只是速度奇慢无比，想要快一点可以找一下有没有镜像?

小声BB：只是不知道gradle-wrapper.properties文件中的网址为什么会出现那个`'\'`，着急往后学，不管了...