## Editing Reinforcement Learning Environment Self driving cars with Carla and Python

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


다음으로 환경의 클래스를 만들게 되는데, 이를 카엔브라고 부를 겁니다. 모델, 에이전트 및 환경을 위해 스크립트 맨 위에 상수를 두는 것이 편리할 것이다. 그래서 내가 가장 먼저 할 일은 우리의 첫 번째 상수를 만드는 것이다. SHOW PRESIVIEW: