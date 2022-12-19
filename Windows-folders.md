# Windows 7,8,10,11 에서 폴더 사용.

## 기본 규칙
* 폴더명은 숫자, 영문자, _(언더바) 만 사용.
* 프로그램 개발자 고유 번호는 항상 8자리 십진수.
* 64비트 시스템에서 다수의 32, 64 비트 실행 파일이 하나의 프로그램을 구성 할 때, 메인이 되는 하나의 프로그램이 32비트면 %ProgramFiles% 는 %ProgramFiles(x86)% 이다.
* 프로그램의 설치 위치는 "%ProgramFiles%\프로그램 개발자 고유 번호\메인프로그램" 이름.
* exe 실행 파일의 설치 위치는  "%ProgramFiles%\프로그램 개발자 고유 번호\메인프로그램 이름\bin" .
* dll 파일의 설치 위치는  "%ProgramFiles%\프로그램 개발자 고유 번호\메인프로그램 이름\dll" .
* 변경되지 않는 데이타 파일의 설치 위치는 "%ProgramFiles%\프로그램 개발자 고유 번호\메인프로그램 이름" 의 하위 폴더.( 이름은 자유 )
* 변경 될수 있는 데이타 파일의 설치 위치는 "%ProgramData%\프로그램 개발자 고유 번호\프로그램 이름"의 하위 폴더.( 이름은 자유 )
* 변경 될수 있는 프로그램 설정 파일의 설치 위치는 "%ProgramData%\프로그램 개발자 고유 번호\프로그램 이름"
* log 파일 저장 위치는 "%ProgramData%\프로그램 개발자 고유 번호\프로그램 이름\log"


## 예시
### 가정.
* 메인 프로그램 이름 abc.exe.
* 메인 프로그램에서 사용하는 설정 파일로, 사용자가 편집 가능한 파일 abc.ini
* 프로그램 개발자 고유 번호 133
* 보조 프로그램 이름 d.exe
* 메인이나 보조 프로그램이 사용하는 dll 이름  m1.dll, m2.dll
### 적용한 예
1. 프로그램 설치 위치는 %ProgramFiles%\00000133\abc 로 한다.
2. abc.exe 는 %ProgramFiles%\00000133\abc\bin 폴더에 저장.
3. d.exe 는 %ProgramFiles%\00000133\abc\bin 폴더에 저장.
4. m1.dll, m2.dll 는  %ProgramFiles%\00000133\abc\dll 폴더에 저장.
5. 변경되지 않는 데이타 파일은  %ProgramFiles%\00000133\abc 아래에 원하는 폴더명으로 폴더만들어서 사용.
6. abc.ini 는  %ProgramData%\00000133\abc 폴더에 저장.
7. abc.exe 의 로그 폴더는 %ProgramData%\00000133\abc\log
8. d.exe 의 로그 폴더는 %ProgramData%\00000133\d\log
9. abc.exe 사용하는 데이타 파일 중, 파일이 변경될 수 있는 파일은 %ProgramData%\00000133\abc\data
