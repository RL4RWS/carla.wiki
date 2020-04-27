# Build 하기
버전 별로 빌드하는 방법이 다르기 때문에 아래 링크를 참조한다.

[CARLA 빌드하는 방법](https://carla.readthedocs.io/en/latest/build_windows/)

# TroubleShooting

## .exe 파일 실행시 "UNCOOKED content" 오류
빌드 이후 바이너리를 직접 실행한 경우 다음과 같은 에러 메시지가 뜰 때가 있다.

> “The global shader cache file ‘GlobalShaderCache-PC3D_SM5.bin’ is missing. You’re running a version of the application built to load COOKED content only, however no COOKED content was found. Consider cooking content for this build, or build and run the UNCOOKED version of the application instead.”

해결 방법: 파일 - Windows에 대한 콘텐츠 쿠킹을 수행하면 된다.

# Reference
[Tip] UE4 BUILD ERROR ‘GlobalShaderCache-PC3D_SM5.bin is missing’ 문제 해결법 [[link]](https://somworks.tistory.com/3)