## Add a Syscall

Get the source: `apt-get source linux-image-$(uname -r)`.
Define the new syscall:

hello/hello.c

```
#include <linux/kernel.h>
asmlinkage long sys_hello(void)
{
  printk("Hello world\n");
  return 0;
}
```
hello/Makefile

```obj-y := hello.o```

Makefile:

```core-y          += kernel/ mm/ fs/ ipc/ security/ crypto/ block/ hello/```


