0 /dev/tty0  
1 /dev/tty0  
2 /dev/tty0  

$ command 1> file 2>&1  
명령어 실행 결과 stdout을 file에 저장  
stderr은 fd1의 연결을 복사  
결과  
0 /dev/tty0  
1 file  
2 file  