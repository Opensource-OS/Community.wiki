**01. Kernel**
* 구름 : 4.19
* 하모니카 : 4.19(7월말 완료 예정)
* 티맥스 : 4.19(7월말 OE 버전 완료 예정)

**02. GTK**
* 구름 : GTK 3.24
* 하모니카 : GTK 3.7
* 티맥스 : GTK 3.7 (3.24.5-1 installed_7월29일 기준)

`GTK 3.24 하위호환성`

  * GTK 3.24 환경에서의 GTK 3.7 기준 응용 애플리케이션 실행 여부

      * GTK 특성 상 메이저 업데이트(ex. 2.x -> 3.x)가 아닌 이상은 같은 메이저 버전간의 하위 호환성을 보장

      * 문제가 발생하는 경우, GTK 내 Migration Guide를 통해 어떤 부분이 변경되었고 어떻게 수정해야 할지를 알려주는 웹 페이지가 존재

      * [세부 버전별 Migration가이드 참조](https://developer.gnome.org/gtk3/stable/gtk-migrating-3-x-to-y.html)

  * GTK3.7 ~ 3.24 Release Note 분석 결과

      * 각 버전의 Release Note분석 실시

      * [변경사항 확인](https://github.com/Opensource-OS/OpenOS_Community/blob/master/01.%20data/Overview%20of%20Changes%20In%20GTK_v1.0.pdf)

***


`1) 망간파일전송-한싹시스템 설치환경`
   * GTK3.20 이상
      * 구름 3.24
      * 티맥스 3.24
      * 하모니카 3.22
   * WEBKIT GTK2.28
      * 구름 (확인 필요)
      * 티맥스 (repo에 있는 lib install로 추가만 하면 바로 사용가능)
      * 하모니카 2.4.11
   * Gstreamer 1.16.2
      * 티맥스 1.14.4-1 installed
         * 16버전은 커널5.X 의존성이 있어 한싹시스템에서 조정이 필요(추가 확인중)
      * 하모니카 1.14.5


`2) 안랩`
   * QT - ASTx(non-activeX기반) 안랩에서 QT라이브러리를 추가 설치하여 진행 가능하지만, 개방형OS자체에 표준화 되었으면 좋겠다는 의견
      * 현재 ASTx 제품에서 사용하는 QT 버전은 5.5 입니다. 
      * WEB 방식에 비해 QT 방식은 사용자 인터페이스 측면에서 편의성 증대
   * Desktop entry - 바탕화면 바로가기에서 백신 실행 가능(사용자 편의성 측면)
      * 티맥스 제외하고 나머지 업체는 지원되는 현황
   * 파일관리자 규격화 
      * 파일 탐색기에서 원하는 파일 혹은 폴더를 대상으로 백신 검사를 진행할수 있음(사용자 편의성 측면)
   * 커널 및 패치 일정 사전 공유
      * 개방형OS 패치 적용전 사전에 보안SW 업체 호환성 체크 일정 제공필요

`99) 기타`
   * WebKit : 웹 브라우저 레이아웃 엔진

