## Git简介
  &nbsp;&nbsp;Git是一个开源的分布式版本控制系统，可以有效、高速的处理从很小到非常大的项目版本管理。是 Linus Torvalds 为了帮助管理 Linux 内核开发而开发的一个开放源码的版本控制软件。Torvalds 开始着手开发 Git 是为了作为一种过渡方案来替代 BitKeeper，后者之前一直是 Linux 内核开发人员在全球使用的主要源代码工具。开放源码社区中的有些人觉得BitKeeper 的许可证并不适合开放源码社区的工作，因此 Torvalds 决定着手研究许可证更为灵活的版本控制系统。尽管最初 Git 的开发是为了辅助 Linux 内核开发的过程,发展至今Git已经取得巨大的成功。
## Git编译安装
1. 下载git源码<br/>
`wget https://www.kernel.org/pub/software/scm/git/git-2.14.3.tar.gz`
2. 解压到/usr/local/src 编译安装目录为/usr/local/git<br/>
`mkdir /usr/local/git`<br/>
`tar -xzvf git-2.14.3.tar.gz -C /usr/local/src`
3. 安装依赖项<br/>
`yum -y install   openssl-devel curl-devel  perl perl-devel expat expat-devel zlib zlib-develasciidoc xmlto gettext-devel docbook2X openssh-clients getopt`<br/>
`ln -s /usr/bin/db2x_docbook2texi /usr/bin/docbook2x-texi`
4. 编译安装<br/>
`make prefix=/usr/local/git all doc info;`<br/>
`make prefix=/usr/local/git install  install-doc install-html  install-info;`
5. 进入/usr/local/git目录<br/>
`bin/git --version`<br/>
验证git是否安装成功
## Git使用流程

## Git命令详解

## Git完整开发示例

