**한컴구름에서 구름브라우저 사용**

### 1. 선행 설치파일 준비
   * $sudo apt-get update
   * $sudo apt-get install ethtool net-tools libnss3 libnss3-tools cpuid dconf-tools dconf-cli hdparm
   * $sudo apt-get install --fix-broken
   ![1 선행](https://user-images.githubusercontent.com/68671972/91386648-6febea80-e86e-11ea-93c5-e312fd1faef4.png)

### 2. 경찰공제회(https://www.pmaa.or.kr/solution/installAnySign.jsp), x86_64.deb (ubuntu 용 64bit deb 파일) 을 다운로드 합니다.
![경찰공제회](https://user-images.githubusercontent.com/68671972/91387423-36b47a00-e870-11ea-9d8d-9e43b3cb0e52.png)

### 3. 국민은행(https://www.kbstar.com)  사이트의 보안 프로그램 중 , ubuntu 용 ahnlab 64bit deb 파일을 다운로드 합니다.
![국민은행](https://user-images.githubusercontent.com/68671972/91386820-d6710880-e86e-11ea-8c0d-7d1db6c87d0c.png)

### 4. 다운로드 받은 파일 확인 후 아래 그림처럼 설치 진행
![2 설치](https://user-images.githubusercontent.com/68671972/91386990-2c45b080-e86f-11ea-9642-9ef59225872f.png)

### 5. 윈도우 인증서 복사 
   * 해당 경로의 파일을 복사 C:\GPKI\Certificate\class2 

### 6. 개방형OS 접속후 인증서 경로 생성
   * /home/[user]/GPKI/Certificate/Class2/생성
   * 윈도우는 class에서 c가 소문자인데 개방형OS경로는  대문자 ‘C’ 로 변경
   * 해당 경로에 인증서 붙혀넣기

### 7. certutil 을 symbolic link
   * $sudo ln -s /usr/bin/certutil /opt/anysign4pc/amd64/

### 8. anysign postinst 스크립트 실행 - hancom secure 인증서를 웹브라우저에 적용 하기 위함
   * $sudo sh /var/lib/dpkg/info/anysign4pc.postinst

### 9. 공직자 통합메일 동작 확인 ( 정상설치 시 mail.korea.kr 접속하여 보안프로그램 설치화면으로 이동하지 않음)
![04](https://user-images.githubusercontent.com/68671972/89495240-d42d0880-d7f2-11ea-9715-16aade8d7cd2.png)

### 10. reboot 후 다시 공직자통합메일에 접근하면 anysign은 재설치 메시지가 보여집니다. 
   * 원인은 anysign4pc 데몬이 자동실행되지 않았기 때문이며, 아래의 작업을 추가
   * anysign4pc.service 파일 작성

![스크린샷, 2020-08-27 14-36-23](https://user-images.githubusercontent.com/68671972/91388642-c22f0a80-e872-11ea-9415-0a3dd1dbc00b.png)

### 11. 파일 저장후 아래 실행

   * $sudo systemctl enable anysign4pc.service
   * $sudo systemctl daemon-reload
   * $sudo systemctl start anysign4pc.service

### 12. reboot 후 다시 공직자 통합메일에 접속하여 확인
   * $ps -ef | grep AnySign

/opt/anysign4pc/amd64/AnySign.ex 가 보여지면 정상입니다






