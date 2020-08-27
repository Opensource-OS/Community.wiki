**한컴구름에서 구름브라우저 사용**

1. 선행 설치파일 준비
   * $sudo apt-get update
   * $sudo apt-get install ethtool net-tools libnss3 libnss3-tools cpuid dconf-tools dconf-cli hdparm
   * $sudo apt-get install --fix-broken
   ![1 선행](https://user-images.githubusercontent.com/68671972/91386648-6febea80-e86e-11ea-93c5-e312fd1faef4.png)

1. 공직자통합메일(https://mail.korea.kr) 사이트의 보안 프로그램 중, anysign4pc_linux_x86_64.deb (ubuntu 용 64bit deb 파일) 을 다운로드 합니다.

1. 국민은행(https://www.kbstar.com)  사이트의 보안 프로그램 중 , astx_u64.deb ( ubuntu 용 ahnlab 64bit deb 파일)을 다운로드 합니다.

1. dpkg -i *.deb 명령으로 설치합니다.

1. apt-get install --fix-broken 명령으로 의존성 패키지를 설치합니다.

1. dpkg -i *.deb 명령으로 설치가 완료되었음을 확인합니다.

1. GPKI 인증서를 복사 후 경로를 /home/[user]/GPKI/Certificate/Class2/[인증서]처럼 Class2의 경로명을 소문자에서 대문자 ‘C’ 로 변경 합니다.

1. 이후 정상적으로 로그인 및 사용이 가능합니다.


**의견**

> 만약 공직자통합메일 사이트에서 안랩의 ASTX용 개방형OS용 모듈을 제공하면

> 매우 편리하게 이용가능. 참고로, 우본에서는 위 과정을 자동화 하거나 미리 설치하여 제공


**상세설명**

1. 첫번째 이슈사항은 mail.kore.kr 사이트의 SSL 인증서가 유효하지 않은 인증서로 인식된다는 점입니다. (아래 "주의 요함" 표기 확인)
   발급기관의 rootCA 인증서가 브라우저에 탑재되어 있지 않기 떄문이며, 현재 windows의 IE 브라우저만 기본 탑재되도록 하는 것으로 알고 있습니다.
![01](https://user-images.githubusercontent.com/68671972/89495223-caa3a080-d7f2-11ea-8e7a-a00c1e57d388.png)

1. 설치용 보안프로그램 중, 안랩의 safe transaction 파일이 exe 형태를 제공합니다. Anysign 과 ASTx 파일은 필수 설치이므로, 안랩의 파일을 구하기 위해
   kbstar.com 에서 다운로드하여 설치하는 방법을 찾아 진행했습니다.
![02](https://user-images.githubusercontent.com/68671972/89495227-cd9e9100-d7f2-11ea-9752-80ae268a56d8.png)

1.  kbstar.com 에서 astx 파일을 다운로드하고 설치하면, 공직자 통합메일에서도 인식됩니다.
![03](https://user-images.githubusercontent.com/68671972/89495235-d1caae80-d7f2-11ea-8dc2-59ef02a7f3d7.png)

1. 두 프로그램을 설치하면 비로소 인증서 입력창이 보입니다. 여기에 GPKI 인증서가 인식되기 위해서는 windows에 설치된 GPKI 인증서를 경로
  그대로 복사한 뒤, /home/[user]/GPKI/Certificate/Class2/[인증서]처럼 Class2의 경로명을 소문자에서 대문자 ‘C’ 로 변경하면 인식합니다.
  GPKI 인증서가 없어서, 인증서 입력 화면만 보여지는 화면을 추가합니다.
![04](https://user-images.githubusercontent.com/68671972/89495240-d42d0880-d7f2-11ea-9715-16aade8d7cd2.png)
