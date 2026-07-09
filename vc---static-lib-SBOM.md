# vs2022 + static 3'th part lib + ms builer + syft.exe

- 이 경우 [syft](https://github.com/anchore/syft) 가 static lib 내부 scan 에 안됌. 따라서 다음과 같은 작업을 수행하는 bat를 만들어 SBOM 생성
- package manager 를 사용 할 때는 [syft](https://github.com/anchore/syft) 가 scan 가능 한 것으로 사용.

## 생성 순서

1. installer 에 의해 설치되는 release 버전의 dll, exe 파일들 link 되는 static lib 를 전부  하나의 임시 디렉토리에 복사.
2. 이 임시 디렉토리를 `SYFT_FILE_METADATA_SELECTION=all` 를 가지고 scan 하게 해서, cyclonedx 와 spdx 형식의 두가지 SBOM 생성.
3. 임시 디렉토리 삭제
4. code sign 한 installer 와 함께 두 형식의 SBOM 배포.

## 생성 예제

- 다음은 lpu237_mapper_only_wix installer 프로젝트 에서 SBOM 생성 예제
- 프로젝트 디렉토리에서 lpu237_mapper_only-wix-sbom.bat 실행하면, lpu237-mapper-only-wix-sbom-cyclonedx.json 과 lpu237-mapper-only-wix-sbom-spdx.json 생성됨.
```
@echo off
setlocal

rem lpu237_mapper_only-wix-sbom.bat
rem Product.wxs install exe/dll -> syft.exe scan
rem output: lp230-wix-sbom-cyclonedx.json (cyclonedx-json format)

set SYFT_FILE_METADATA_SELECTION=all

set SOLUTION_DIR=C:\temp\vc\toy\
set PLATFORM=x86

set DIR_BIN=%SOLUTION_DIR%Release\
set DIR_DLL=%SOLUTION_DIR%common\dll\
set DIR_BOOST_LIB=C:\local\boost_1_80_0\stage\lib\

if "%PLATFORM%"=="x86" (
    set FILE_BOOST_THREAD=libboost_thread-vc143-mt-s-x32-1_80.lib
    set FILE_BOOST_SYSTEM=libboost_system-vc143-mt-s-x32-1_80.lib
    set FILE_BOOST_FILESYSTEM=libboost_filesystem-vc143-mt-s-x32-1_80.lib
) else (
    set FILE_BOOST_THREAD=libboost_thread-vc143-mt-s-x64-1_80.lib
    set FILE_BOOST_SYSTEM=libboost_system-vc143-mt-s-x64-1_80.lib
    set FILE_BOOST_FILESYSTEM=libboost_filesystem-vc143-mt-s-x64-1_80.lib
)

set FILE_SRC_BOOST_THREAD=%DIR_BOOST_LIB%%FILE_BOOST_THREAD%
set FILE_SRC_BOOST_SYSTEM=%DIR_BOOST_LIB%%FILE_BOOST_SYSTEM%
set FILE_SRC_BOOST_FILESYSTEM=%DIR_BOOST_LIB%%FILE_BOOST_FILESYSTEM%

set SCRIPT_DIR=%~dp0
set WORK_DIR=%SCRIPT_DIR%_sbom_tmp
if exist %WORK_DIR% rmdir /s /q %WORK_DIR%
mkdir %WORK_DIR%

rem --- CG_BIN__MIN
call :COPY_FILE %DIR_BIN%lpu230_config.exe
call :COPY_FILE %DIR_BIN%lpu230.exe
call :COPY_FILE %DIR_DLL%ng_DDL_hid.dll
call :COPY_FILE %DIR_DLL%tg_rom.dll

rem --- BOOT LIB
call :COPY_FILE %FILE_SRC_BOOST_THREAD%
call :COPY_FILE %FILE_SRC_BOOST_SYSTEM%
call :COPY_FILE %FILE_SRC_BOOST_FILESYSTEM%

echo [INFO] syft scan start...
syft.exe scan dir:%WORK_DIR% -o cyclonedx-json=%SCRIPT_DIR%lpu237-mapper-only-wix-sbom-cyclonedx.json
syft.exe scan dir:%WORK_DIR% -o spdx-json=%SCRIPT_DIR%lpu237-mapper-only-wix-sbom-spdx.json

if errorlevel 1 goto :FAIL

rmdir /s /q %WORK_DIR%
echo [INFO] Done: %SCRIPT_DIR%lp230-wix-sbom-cyclonedx.json
endlocal
goto :EOF

:FAIL
if exist %WORK_DIR% rmdir /s /q %WORK_DIR%
echo [ERROR] syft scan failed.
endlocal
exit /b 1

:COPY_FILE
if exist %1 (
    copy /Y %1 %WORK_DIR%\ > nul
) else (
    echo [WARN] not found: %~1
)
goto :EOF
```
