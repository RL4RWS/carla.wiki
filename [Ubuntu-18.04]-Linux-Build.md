## Requirements
<br>

### System specifics
  
- Ubuntu 18.04.(Carla 0.9.9부터)  
  Ubuntu 16.04는 기본 컴파일러로 빌드되지 않는다.  
- 20GB 디스크 공간이 필요하다. (Unreal Engine은 별도로 72GB 공간이 추가로 필요하다.)  
- 적당한 GPU, 최소 4GB이상의 GPU가 필요하다. 딥러닝을 위한 GPU 강추  
- Two TCP ports and good internet connection. 2000 and 2001 by default.  
  Be sure neither the firewall nor any other application block these.  
  
<br>
  
### Dependencies
```sh
$ sudo apt-get update  
$ sudo apt-get install wget software-properties-common  
$ sudo add-apt-repository ppa:ubuntu-toolchain-r/test  
$ wget -O - https://apt.llvm.org/llvm-snapshot.gpg.key|sudo apt-key add  
$ sudo apt-add-repository "deb http://apt.llvm.org/xenial/ llvm-toolchain-xenial-8 main"  
$ sudo apt-get update  
```