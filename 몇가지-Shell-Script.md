* Parameter 2개인지 확인  
```console
#!/bin/sh

if [ $# -ne 2 ]; then
 echo 'param not 2'
 exit
fi

echo 'param ok'
```