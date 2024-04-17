* 0 1 2 순서대로 stdin stdout stderr File Description을 의미  
0 /dev/tty0  
1 /dev/tty0  
2 /dev/tty0  

* “>&” stdout과 stderr  
$ command 1> file 2>&1  
명령어 실행 결과 stdout을 file에 저장  
stderr은 fd1의 연결을 복사  
결과  
0 /dev/tty0  
1 file  
2 file  

* 버리기  
$ command 1> /dev/null  
stdout 출력 내용을 버림. /dev/null은 특수 디바이스를 의미.  

