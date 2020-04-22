Python 튜토리얼 프로그램으로 된  Carla 자율주행 3부에 오신 것을 환영한다. 이 튜토리얼에서는 Carla API에 대한 지식을 가지고 이 문제를 강화 학습 문제로 전환하려고 한다.

OpenAI가 는 강화 학습 환경과 솔루션을 위한 오픈소스를 개방한 이후, 우리는 강화 학습 환경에 접근하는 표준화된 방법을 고안했다.

여기서 여러분의 환경에는 관찰, 보상, 완료, extra_info와 같은 단계적 방법이 있을 것이며, 어떤 종류의 완성된 플래그를 기반으로 환경을 다시 시작하는 재설정 방법이 있을 것이다.

좋다, 우리가 할 일은 이것을 나타낼 코드를 만들 것이다. 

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


다음으로 환경의 클래스를 만들게 되는데, 이를 CarEnv라고 부를 겁니다. 모델, 에이전트 및 환경을 위해 스크립트 맨 위에 상수를 두는 것이 편리할 것이다. 그래서 내가 가장 먼저 할 일은 우리의 첫 번째 상수를 만드는 것이다. SHOW PRESIVIEW:

```python
SHOW_PREVIEW = False
```

이제 환경 클래스에 대한 몇 가지 초기 값을 설정해 봅시다.

```python
class CarEnv:
    SHOW_CAM = SHOW_PREVIEW
    STEER_AMT = 1.0

    im_width = IMG_WIDTH
    im_height = IMG_HEIGHT
    actor_list = []

    front_camera = None
    collision_hist = []
```

나는 이것들이 꽤 자기 설명적인 것이라고 생각하지만, SHOW_CAM은 우리가 미리보기를 할 것인가 말 것인가이다. 디버깅을 위해  보는 것은 유용할 수 있지만, 이 모든 것은 자원 집약적일 수 있기 때문에 항상 보여줄 필요는 없다. 

STEER_AMT는 우리가 조향에 얼마나 적용하고 싶은가 하는 것이다. 순간적으로지금은 풀 턴이다. 나중에 우리는 좀 덜 강하게 조종하는 것이 더 낫다는 것을 알게 될 지도 모른다. 어쩌면 누적된 무언가를 하는 대신에...  일단은 Full-steer!