# 3번째. 지도와 내비게이션

World와 Actor들에 대해 설명하였으니 이제 지도를 이해하고, Actor들이 어떻게 경로를 탐색할 것인가를 이해하는 시간이다.

* 지도
  * 지도 변경
  * 차선들(Lanes)
  * 교차로(Juntions)
  * 경유지(Waypoints)  

* CARLA navigation  
* CARLA maps  

지도(The map)
지도는 도시의 3D 모델과 그 도로의 정의를 모두 포함한다. 모든 지도는 도로 레이아웃에 주석이 달린 OpenDrive 파일을 기반으로 한다. 오픈드라이브 표준 1.4가 도로, 차선, 교차로 등을 정의하는 방법은 매우 중요하다. 그것은 API의 가능성과 결정 이면의 추론을 결정한다.

Python API는 이러한 도로들을 항해하기 위해 높은 수준의 쿼리 시스템을 만든다. 더 넓은 도구 세트를 제공하기 위해 끊임없이 진화하고 있다.
https://github.com/venture21/carla/wiki/Home/_history
  
  
## Changing the map

지도를 바꾸려면 "World"도 바뀌어야 한다. 언리얼 에디터 그 자체 외에 모든 것이 처음부터 재부팅되고 다시 생성될 것이다. 그렇게 하는 데는 두 가지 방법이 있다.

* `reload_world()` :  동일한 맵으로 세계의 새로운 인스턴스를 만든다.
* `load_world()` :  현재의 지도를 바꾸고 새로운 세계를 창조한다.

```python
world = client.load_world('Town01')
```
클라이언트는 사용 가능한 지도 목록을 얻을 수 있다. 각 지도에는 현재 로드된 도시의 이름과 일치하는 이름 속성이 있다 (예). 타운01.

```python
print(client.get_available_maps())
```
  
## Lanes
오픈드라이브 표준 1.4에서 정의한 차선형은 CARLA에서 API로 정의되었다.  
LaneType은 enum값으로 정의되었다.  

차선을 둘러싼 차선 표시는 carla.LaneMarking을 통해 접근할 수 있다. 이것들은 일련의 변수로 정의된다.

OpenDRIVE란?
오픈드라이브는 도로망의 논리를 설명하기 위한 개방형 포맷 사양이다. 그 목적은 서로 다른 주행 시뮬레이터 간의 데이터 교환을 용이하게 하기 위해 논리 도로 설명을 표준화하는 것이다.

`carla.LaneMarkingType` : OpenDrive 표준에 따른 열거값이다.  
`carla.LaneMarkingColor` : 표시 색상을 결정하기 위한 열거값이다.  
`width` : 표시 두께에 대한 폭  
`carla.LaneChange` : 변경을 수행할 수 있는 상태 권한으로 변경  

```python
# Get the lane type where the waypoint is. 
lane_type = waypoint.lane_type

# Get the type of lane marking on the left. 
left_lanemarking_type = waypoint.left_lane_marking.type()

# Get available lane changes for this waypoint.
lane_change = waypoint.lane_change
```