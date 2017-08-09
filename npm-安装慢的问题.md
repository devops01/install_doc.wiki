# 解决npm安装超级慢的现象
npm 是node.js 环境下的包管理器,非常强大智能.node.js安装相关软件基本都是直接使用npm安装。但是我们生活在天朝这片神奇的土地上，国内环境造成npm获取国外数据包经常失败或者速度缓慢，下载的速度着实让我崩溃，那就要要提高npm安装速度了。

npm的官方站点是http://www.npmjs.org/，其并没有被墙，但是下载第三方的速度依然很慢，让人蛋疼。

设置npm镜像站点的方法有以下三种，都亲测可用，但是重点还是所换镜像地址的可用度

1.通过npm config参数设置

npm config set registry http://registry.cnpmjs.org

2.通过npm指令指定下载源，

npm --registry http://registry.cnpmjs.org info  需要安装的包名称

3.编辑~/.npmr配置文件，如果没有新建文件即可

registry =https://registry.npm.taobao.org

其他推荐npm安装技巧：

a.查看你npm全部配置项的结果：npm config ls -l

b.cnpmjs.org网站可以直接搜索镜像，入口地址：http://cnpmjs.org

c.国内一些高可用性镜像组员 

http://r.cnpmjs.org/

使用最多的NPM镜像，不过因为使用量越来越大，最近越来越慢。

http://registry.npm.taobao.org

淘宝的 NPM 镜像是一个完整的 npmjs.org 镜像。可以用此代替官方版本(只读)，同步频率目前为 15分钟 一次以保证尽量与官方服务同步。

http://npm.cbyun.com

一个NPM 国内高速镜像

作者：左昭右穆
链接：http://www.jianshu.com/p/394071ddafe7
來源：简书
著作权归作者所有。商业转载请联系作者获得授权，非商业转载请注明出处。