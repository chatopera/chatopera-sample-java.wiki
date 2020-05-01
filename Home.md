Welcome to the chatopera-sample-java wiki!


<p align="center">
  <b>Chatopera开发者平台：809987971， <a href="https://jq.qq.com/?_wv=1027&k=5S51T2a" target="_blank">点击链接加入群聊</a></b><br>
  <img src="https://user-images.githubusercontent.com/3538629/48105854-0bfcca00-e274-11e8-8eb4-ffb46a2c9179.png" width="200">
</p>

Chatopera聊天机器人开发者平台帮助企业快速获得智能问答服务，关于Chatopera提供的产品详细介绍请参考[官方文档](https://docs.chatopera.com/)。

本文档是针对聊天机器人开发者/企业（以下简称“开发者”）使用Java接入聊天机器人的说明。

# 项目设置
Chatopera发布的Java SDK的安装方式建议使用Maven，开发者需要在Maven项目的*pom.xml*中添加如下的信息。

```
<project>
...
    <repositories>
        <repository>
            <id>chatopera</id>
            <name>Chatopera Inc.</name>
            <url>https://nexus.chatopera.com/repository/maven-public</url>
            <releases>
                <enabled>true</enabled>
            </releases>
            <snapshots>
                <enabled>true</enabled>
            </snapshots>
        </repository>
    </repositories>
</project>
```

该repository为Chatopera发布的Maven包管理服务，在依赖*com.chatopera.xxx*的包时会从该库下载。

# SDK包描述

在pom.xml中，添加如下包到依赖关系中。

```
        <dependency>
            <groupId>org.apache.commons</groupId>
            <artifactId>commons-lang3</artifactId>
            <version>3.0</version>
        </dependency>
        <dependency>
            <groupId>org.apache.httpcomponents</groupId>
            <artifactId>httpclient</artifactId>
            <version>4.3.6</version>
        </dependency>
        <dependency>
            <groupId>org.apache.httpcomponents</groupId>
            <artifactId>httpasyncclient</artifactId>
            <version>4.0.2</version>
        </dependency>
        <dependency>
            <groupId>org.apache.httpcomponents</groupId>
            <artifactId>httpmime</artifactId>
            <version>4.3.6</version>
        </dependency>
        <dependency>
            <groupId>org.json</groupId>
            <artifactId>json</artifactId>
            <version>20140107</version>
        </dependency>
        <dependency>
            <groupId>com.mashape.unirest</groupId>
            <artifactId>unirest-java</artifactId>
            <version>1.4.9</version>
        </dependency>
        <dependency>
            <groupId>com.chatopera.bot</groupId>
            <artifactId>sdk</artifactId>
            <version>1.0.1</version>
        </dependency>
```


```pom.xml```配置[参考示例](https://github.com/chatopera/chatopera-sample-java/blob/master/app/pom.xml)。


# 快速开始

通过[示例程序](https://github.com/chatopera/chatopera-sample-java)，开发者可以快速获得一个集成聊天机器人的Java项目，并掌握集成SDK的技能。

# 接口文档

| 版本 | 功能 |
| --- | --- |
| 1.0.1 | 提供知识库查询，多轮对话查询，根据用户ID屏蔽用户，取消屏蔽，查看聊天历史记录，查看用户列表等接口。 |
| 2.1.0 | 提供知识库管理，意图识别接口，等API |
| 2.2.0 | 提供心理咨询问答 API，聊天和查询接口。[关于心理问答API的详细介绍](https://docs.chatopera.com/products/psych-assistant/index.html) |

核心类为```com.chatopera.bot.sdk.Chatbot```，请参考下面的Java Docs进一步了解。

[https://chatopera.github.io/chatopera-sample-java/](https://chatopera.github.io/chatopera-sample-java/)


关于各接口返回值的描述参考[开发者平台文档](https://docs.chatopera.com/products/chatbot-platform/index.html)。

## 开源许可协议

Copyright (2018) [北京华夏春松科技有限公司](https://www.chatopera.com/)

[Apache License Version 2.0](./LICENSE)

Copyright 2017-2018, [北京华夏春松科技有限公司](https://www.chatopera.com/). All rights reserved. This software and related documentation are provided under a license agreement containing restrictions on use and disclosure and are protected by intellectual property laws. Except as expressly permitted in your license agreement or allowed by law, you may not use, copy, reproduce, translate, broadcast, modify, license, transmit, distribute, exhibit, perform, publish, or display any part, in any form, or by any means. Reverse engineering, disassembly, or decompilation of this software, unless required by law for interoperability, is prohibited.

[![chatoper banner][co-banner-image]][co-url]

[co-banner-image]: https://user-images.githubusercontent.com/3538629/42383104-da925942-8168-11e8-8195-868d5fcec170.png
[co-url]: https://www.chatopera.com

