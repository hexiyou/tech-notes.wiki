1. linux中创建软链接源文件要写绝对路径，而硬链接没有此要求

2. 不改名创建 ```ln -s $(pwd)/test.txt /tmp```  

3. 改名创建 ```ln -s $(pwd)/test.txt /tmp/test.soft.txt```

4. $(命令) 可以用来取命令的输出结果，作为命令行的一部分

   - ```chown -R $(whoami)```
   - ```ln -s $(pwd)/test.txt /tmp/test.soft.txt```
   - 进入node命令所在的命令 ```cd $(which node)/../``` 

