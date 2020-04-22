# Controlling the Car and getting sensor data - Self-driving cars with Carla and Python part 2

이번 절에서는  CARLA의 Python API를 소개하고자 한다.

시작하자면 CARLA에는 여러 종류의 물체가 있다. 첫째, 당신은 당연히 "world"을 가지고 있다. 이것은 시뮬레이션 환경 전체를 가리킨다. 그리고, 이 시뮬레이션 환경에는 Actor들이 있다. Actor들은 당신의 차, 당신의 차에 달린 센서, 보행자 등과 같은 것들이다. 그리고 Blueprint가 있다. Blueprint는 actor들의 속성이다.

이 정보로 실제 코드를 작성해 보자. 우선, 그냥 차를 생성해서 앞으로 몰고 가자. 그리고 우리는 일반 RGB 카메라에서 자동차 후드에 놓을 정보를 보고자 한다.

코드의 처음 몇 줄, 예시 디렉토리에 있는 다른 스크립트 중 하나에서 복사하여 붙여넣고, 예시 디렉토리에 이 코드를 쓰려고 한다.

```python
import glob  
import os  
import sys  
  
try:  
    sys.path.append(glob.glob('../carla/dist/carla-*%d.%d-%s.egg' % (  
        sys.version_info.major,  
        sys.version_info.minor,  
        'win-amd64' if os.name == 'nt' else 'linux-x86_64'))[0])  
except IndexError:  
    pass  
  
import carla
```

위의 코드는 시도/예외 비트를 제외하고 꽤 간단하다. 이 모든 것은 carla egg 파일을 찾는 것이다. 이것이 우리가 carla 패키지 자체에 사용하는 것이다. 실제로 carla를 import하기 위해서는, 우리는 그것을 찾아야 한다. 그리고 그것이 우리가 단지 examples 디렉토리에 우리의 파일을 집어 넣는 이유이기도 하다. 또한 필요한 carla 파일을 Python의 사이트 패키지로 이동하여 이 방법으로도 가져올 수 있다.

다음으로, 우리는 몇 가지를 더 import 할 것이다:

```python
import random  
import time  
import numpy as np  
import cv2 
```

필요하다면 아래 패키지도 설치해준다.
> pip install opencv-python  
> pip install numpy  

당장 챙겨야 할 첫 번째 일은 Actor의 리스트를 정리하는 것이다. 클라이언트와 서버를 모두 가지고 있음을 기억하십시오. 우리가 서버에서 클라이언트를 실행하기 시작하면, 우리는 서버에 Actor를 만든다. 우리가 그냥 나가버리면, 청소도 하지 않고, 우리 Actor들은 여전히 서버에 있을 것이다.
```python
actor_list = []
try:

finally:

    print('destroying actors')
    for actor in actor_list:
        actor.destroy()
    print('done.')
```

여기, 우리는 try/finally으로 코드의 주요 부분을 캡슐화 할 것이다. 우리는 우리의 모든 논리와 actor의 창조물을 try에 입력하고,  finally 구문에서 그것을 청소할 것이다.

다음으로, 우리는 CARLA에 3가지 주요 "Things"을 가지고 있다는 것을 기억하라: World, Blueprint, 그리고 Actors. 시작하기 위해서, 우리는 우리의 서버에 접속해서 World를 얻은 다음 blueprint에 접근할 것이다.
```python
actor_list = []
try:
    client = carla.Client('localhost', 2000)
    client.set_timeout(2.0)

    world = client.get_world()

    blueprint_library = world.get_blueprint_library()
```

```python
# blueprint : vehicle.tesla.model3
bp = blueprint_library.filter('model3')[0]
```

이것은 우리에게 테슬라 모델 3의 기본 blueprint을 제공할 것이다. 설계도를 잡았으니 이 차량을 생성 시킬 수 있을 텐데, 어디서? Carla는 200개의 생성 포인트(spawn point)를 가지고 있어서 무작위로 그 중 하나를 고를 수 있다.

```python
spawn_point = random.choice(world.get_map().get_spawn_points())
```

이제 우리는 그 차를 생성할 수 있다. 

```python
vehicle = world.spawn_actor(bp, spawn_point)
```

또한 다음과 같은 방법으로 차량을 제어할 수 있다.

```python
vehicle.apply_control(carla.VehicleControl(throttle=1.0, steer=0.0))
```

마지막으로 이 차량을 관리하기 위한 Actor 목록에 추가하는 것을 잊지 마십시오.

```python
actor_list.append(vehicle)
```

우린 차가 있고 이걸로 달릴 수 있어 5초간 실행한 후 종료하자.

```python
time.sleep(5)
```

```python

import glob
import os
import sys
try:
    sys.path.append(glob.glob('../carla/dist/carla-*%d.%d-%s.egg' % (
        sys.version_info.major,
        sys.version_info.minor,
        'win-amd64' if os.name == 'nt' else 'linux-x86_64'))[0])
except IndexError:
    pass
import carla

import random
import time
import numpy as np
import cv2

im_width = 640
im_height = 480


def process_img(image):
    i = np.array(image.raw_data)
    i2 = i.reshape((im_height, im_width, 4))
    i3 = i2[:, :, :3]
    cv2.imshow("", i3)
    cv2.waitKey(1)
    return i3/255.0


actor_list = []
try:
    client = carla.Client('localhost', 2000)
    client.set_timeout(2.0)

    world = client.get_world()

    blueprint_library = world.get_blueprint_library()

    bp = blueprint_library.filter('model3')[0]
    print(bp)

    spawn_point = random.choice(world.get_map().get_spawn_points())

    vehicle = world.spawn_actor(bp, spawn_point)
    vehicle.apply_control(carla.VehicleControl(throttle=1.0, steer=0.0))
    actor_list.append(vehicle)

    # sleep for 5 seconds, then finish:
    time.sleep(5)

finally:

    print('destroying actors')
    for actor in actor_list:
        actor.destroy()
    print('done.')
```
