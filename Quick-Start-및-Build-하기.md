# Quick Start installation
소스를 다운로드 받아 전체를 컴파일하는 방법은 아래 Build하기를 참조하기 바라며,  
이미 컴파일된 바이너리 파일을 설치하는 방법이 Quick Start설치 방법이다.  
Pygame과 Numpy 라이브러리는 모든 ubuntu 버전에서 설치를 하고,  
설치하고자 하는 carla버전에 맞는 명령을 실행하면 된다.

<br>
<br>

### Install required modules Pygame and Numpy.
```sh 
 pip install --user pygame numpy
```

<br>
<br>

### To installation of CARLA 0.9.9 (only Linux)
```sh
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 92635A407F7A020C
sudo add-apt-repository "deb [arch=amd64 trusted=yes] http://dist.carla.org/carla-0.9.9/ all main"
sudo apt-get update
sudo apt-get install carla-simulator
cd /opt/carla-simulator/bin
./CarlaUE4.sh

<br>
<br>

### To install CARLA  0.9.8 instead
```sh
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 304F9BC29914A77D &&
sudo add-apt-repository "deb [arch=amd64 trusted=yes] http://dist.carla.org/carla-0.9.8/ all main"
sudo apt-get update
sudo apt-get install carla-simulator
cd /opt/carla-simulator/bin
./CarlaUE4.sh
```
<br>
<br>

### To install CARLA  0.9.7 instead
```sh
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys DB53A429E64554FC &&
sudo add-apt-repository "deb [arch=amd64 trusted=yes] http://dist.carla.org/carla-0.9.7/ all main"
sudo apt-get update
sudo apt-get install carla-simulator
cd /opt/carla-simulator/bin
./CarlaUE4.sh
```
<br>
<br>

### Option B) GitHub repository installation
```sh
#   Go to: https://github.com/carla-simulator/carla/blob/master/Docs/download.md
#   Download the desired package and additional assets. 
#   Extract the package. 
#   Extract the additional assets in `/Import`
#   Run CARLA (Linux)
./CarlaUE.sh
#   Run CARLA (Windows)
> CarlaUE4.exe
```

### Run a script to test CARLA
```sh
cd PythonAPI/examples
python3 spawn_npc.py
```


# Build 하기
버전 별로 빌드하는 방법이 다르기 때문에 아래 링크를 참조한다.  
[CARLA 빌드하는 방법](https://carla.readthedocs.io/en/latest/build_windows/)
  
<br>  

# TroubleShooting

## .exe 파일 실행시 "UNCOOKED content" 오류
빌드 이후 바이너리를 직접 실행한 경우 다음과 같은 에러 메시지가 뜰 때가 있다.

> “The global shader cache file ‘GlobalShaderCache-PC3D_SM5.bin’ is missing. You’re running a version of the application built to load COOKED content only, however no COOKED content was found. Consider cooking content for this build, or build and run the UNCOOKED version of the application instead.”

해결 방법: 파일 - Windows에 대한 콘텐츠 쿠킹을 수행하면 된다.
  
  
<br>

# Reference
[Tip] UE4 BUILD ERROR ‘GlobalShaderCache-PC3D_SM5.bin is missing’ 문제 해결법 [[link]](https://somworks.tistory.com/3)