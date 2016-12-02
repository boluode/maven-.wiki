##maven学习
###常用命令
1、mvn -v 查看maven版本

2、mvn compile 编译

3、mvn test 测试

4、mvn package 打包

5、mvn clean 清除target

6、mvn install 安装jar包到本地仓库中

###创建目录的两种方式

1、mvn archetype:generate 按照提示进行选择

2、mvn archetype:generate -DgroupId=... -DartifactId=... -Dversion=... -Dpackage=...

###生命周期
1、clean 清理项目

pre-clean clean post-clean

2、default 构建项目（最核心）

compile test package install

3、site 生成项目站点

pre-site  site post-site  site-deploy

###pom.xml解析

1、modelVersion 当前pom的版本

2、groupId 网址+项目名

3、artifactId 项目名+模块名

4、version 版本号  三个号 大版本号.分支版本号.小版本号 例如：0.0.1SNAPSHOT

snapshot 快照
alpha 内部测试
beta 公测
Release 稳定
GA 正式发布

5、packaging 默认jar 还有war zip pom

6、url 项目地址

7、dependencies 依赖项  

scope 依赖范围

optional 设置依赖是否可选

exclusions 排除依赖传递列表

8、dependencyManagement 依赖的管理 用于子模块的继承，在父模块未被使用

###依赖范围

###依赖传递

###依赖冲突
1、短路优先

2、先声明先优先
