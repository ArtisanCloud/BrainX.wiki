
* 在linux上启动后台，报错：/lib/x86_64-linux-gnu/libp11-kit.so.0: undefined symbol: ffi_type_pointer

[参考](https://blog.csdn.net/qq_38606680/article/details/129118491)

```
root@VM-1-11-ubuntu:/home/brainx/miniconda3/lib# ls -l libffi.*
...
lrwxrwxrwx 1 brainx brainx    15 Apr 15 12:07 libffi.so.7 -> libffi.so.8.1.2
...
```


```
sudo ln -s /lib/x86_64-linux-gnu/libffi.so.7.1.0 libffi.so.7 
```

```
root@VM-1-11-ubuntu:/home/brainx/miniconda3/lib# ls -l libffi.*
...
lrwxrwxrwx 1 root   root      37 Apr 15 22:19 libffi.so.7 -> /lib/x86_64-linux-gnu/libffi.so.7.1.0
...

```


