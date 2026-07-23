# Linux 基础命令

本页记录 Linux 最常用的基础命令。

## 1. pwd

```bash
pwd
```

**作用：** 显示当前所在的文件夹路径。  
`pwd` 是 `print working directory` 的缩写。

## 2. ls

```bash
ls
```

**作用：** 显示当前文件夹中的文件和文件夹。

常用写法：

```bash
ls -l
```

显示更详细的信息，例如权限、所有者、文件大小和修改时间。

```bash
ls -a
```

连同以 `.` 开头的隐藏文件一起显示。

## 3. cd

```bash
cd 文件夹名称
```

**作用：** 进入指定文件夹。  
`cd` 是 `change directory` 的缩写。

常用写法：

```bash
cd ..
```

返回上一级文件夹。

```bash
cd ~
```

回到当前用户的家目录。

## My practice

- [ ] Run `pwd`
- [ ] Run `ls`
- [ ] Run `ls -l`
- [ ] Run `ls -a`
- [ ] Practice moving between folders with `cd`
