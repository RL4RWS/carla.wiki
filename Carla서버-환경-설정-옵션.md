# Carla 서버 실행시 
./carlaUE4.sh파일을 실행하게 되는게 함께 사용할 수 있는 옵션이 몇 가지 있다.

### 1. 그래픽 rendering
   서버를 실행하면서 창이 하나 생성되는데 그 창으로 실행되는 맵을 들여다 볼 수 있다. 
   그러나 서버로 화면을 들여다 볼 필요가 없을 경우 rendering을 하지 않게 설정할 수 있다.  

```sh
$ ./carlaUE4.sh --no-rendering
```
### 2. Vulkan VS OPENGL
   Vulkan은 Unreal Engine과 Carla에서 사용하는 기본 그래픽 API이다. 
   더 많은 메모리를 소모하지만 성능이 더 빠르고 프레임률이 더 좋다. 
   그러나, 특히 Linux에서는 상당히 실험적이며, 몇 가지 문제가 발생할 수 있다.
   OpenGL로 변경할 수 있는 옵션이 있다. 

```sh
$ cd carla && ./CarlaUE4.sh -opengl
```

# Command-line options
Carla서버를 실행하고 별도의 파이썬 파일을 실행해서 서버의 실행 조건을 변경할 수 있다.
PythonAPI/util폴더를 보면 config.py파일이 있다. 이 파일을 사용하여 아래와 같이 변경할 수 있다. 

```sh
$ ./config.py --no-rendering       # 서버 화면을 출력하지 않는다.
$ ./config.py --map Town01         # Change map Town01
$ ./config.py --weather ClearNoon  # Change weather
```


 
