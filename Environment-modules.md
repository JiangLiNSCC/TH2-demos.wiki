# Environment modules
[下载主页](https://sourceforge.net/projects/modules/files/Modules/modules-3.2.10/)

环境变量管理工具 

# 安装，以 V3.2.10 为例

./configure --prefix=/BIGDATA/app --with-module-path=/BIGDATA/app/modulefiles
make 
make install

# 单用户配置 (自动配置)

执行

```
 /BIGDATA/app/Modules/3.2.10/bin/add.modules
```

然后在 ~/.bashrc 的 module() 这一行前添加 ： 

```
MODULE_VERSION=3.2.10
export MODULEPATH=/BIGDATA/app/modulefiles
```

# 单用户配置 （手动配置）

 cp ./etc/global/bashrc ~/.bashrc_modules

修改 ~/.bashrc_modules , 在 eval 语句前添加 ：
```
MODULE_VERSION=3.2.10
export MODULEPATH=/BIGDATA/app/modulefiles
```

或直接创建 ~/.bashrc_modules ， 内容为 ： 

```
export MODULEPATH=/BIGDATA/app/modulefiles
eval "module() { eval \`/BIGDATA/app/Modules/3.2.10/bin/modulecmd $modules_shell \$*\`; }"
```

在 ~/.bashrc 结尾添加 ：

```
        . ~/.bashrc_modules
```



# 


 


