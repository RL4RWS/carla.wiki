# 목적

* 강화학습 적용을 위해 CARLA 논문에 있는 Driving Benchmark(CoRL, CARLA100)를 적용할 필요가 있다.
* 하지만 해당 Benchmark는 CARLA 버전 0.8.x 를 기반으로 구현되어 있기 때문에, 이를 0.9.x API에 맞추어 수정이 필요하다.
* Driving Benchmark 소스 코드는 Data Collector에 의존성이 있어서 Data Collector를 일단 0.9.x API에 맞추어 수정해야 한다.

# TODO

* 최종 목표: origin branch에 pull request 및 merge
  * data collector 소스 코드 분석
  * 0.9.x API 분석
  * CARLA 0.9.x 용 data collector 구현

# Source Code 분석 

* 소프트웨어 정적 구조
  * 소스파일 구조
     ```
    ├── carla
    │   ├── agent
    │   │   ├── agent.py
    │   │   ├── command_follower.py
    │   │   ├── forward_agent.py
    │   │   ├── human_agent.py
    │   │   ├── __init__.py
    │   │   ├── lane_follower.py
    │   │   └── modules
    │   │       ├── controllers.py
    │   │       ├── __init__.py
    │   │       ├── obstacle_avoidance.py
    │   │       ├── utils.py
    │   │       └── waypointer.py
    │   ├── carla_server_pb2.py
    │   ├── client.py
    │   ├── image_converter.py
    │   ├── __init__.py
    │   ├── planner
    │   │   ├── astar.py                            // A* algorithm
    │   │   ├── bezier.py                           // Bezier Curve
    │   │   ├── city_track.py
    │   │   ├── converter.py
    │   │   ├── graph.py
    │   │   ├── grid.py
    │   │   ├── __init__.py
    │   │   ├── map.py
    │   │   ├── planner.py
    │   ├── sensor.py
    │   ├── settings.py
    │   ├── tcp.py
    │   ├── transform.py
    │   └── util.py
    ├── carla_game
    │   ├── carla_game.py
    │   ├── __init__.py
    ├── collect.py                                  // Main File
    ├── dataset_configurations
    │   ├── coil_test_dataset_nocameras.py
    │   ├── coil_training_dataset.py
    │   ├── coil_training_dataset_singlecamera.py
    │   ├── __init__.py
    ├── modules
    │   ├── collision_checker.py
    │   ├── data_writer.py
    │   ├── __init__.py
    │   ├── noiser.py
    │   ├── screen_manager.py
    │   └── wheel.png
    ├── multi_gpu_collection.py
    └── tools
        ├── batch_rename.py
        ├── count_time.py
        ├── get_noise_episodes.py
        ├── post_process.py
        └── viewer.py
     ```

     CARLA 0.8.x 버전과 0.9.x버전은 API가 크게 변경되었다.
     여기서는 client.py 부분과 carla_server_pb2.py 부분을 변경하여야 한다.

    * TODO: Software Architecture (sphinx나 doxygen을 이용하여 Class Diagram으로 표현)
    
  * 소프트웨어 동적 구조
    * collect.py::main()  기본 Sequence 
    ```plantuml
    @startuml
    collect.py -> client.py : make_carla_agent(args.host, args.port)
    activate client.py
    client.py -> util.py : make_connection(CarlaClient, host, world_port, timeout)
    activate util.py
    return client
    return client
    activate collect.py
    collect.py -> collect.py : collect()
    return
    @enduml
    ```
    
    * collect.py::collect() : 데이터 수집 프로세스(1/1)
    ```plantuml
    @startuml
    collect.py -> collect.py : collect()
    activate collect.py
    collect.py -> carla_game.py : CarlaGame()
    activate carla_game.py
    return carla_game
    collect.py -> collision_checker.py : CollisionChecker()
    activate collision_checker.py
    return collision_checker
    collect.py -> collect.py : reset_episode()
    collect.py -> planner.py : Planner()
    activate planner.py
    return planner
    collect.py -> noiser.py : Noiser()
    activate noiser.py
    return longitudinal_noiser
    collect.py -> noiser.py : Noiser()
    activate noiser.py
    return lateral_noiser
    collect.py -> collect.py : check_episode_has_noise()
    collect.py -> data_writer.py : make_dataset_path()
    activate data_writer.py
    collect.py -> data_writer.py : add_metadata()
    collect.py -> data_writer.py : add_episode_metadata()
    @enduml
    ```
    * collect.py::collect() : 데이터 수집 프로세스(2/2)
    ```plantuml
    @startuml
    collect.py -> collect.py : collect()
    activate collect.py
    loop carla_game.is_running() and episode_num < maximum_episode
    collect.py -> client.py : client.read_data()
    activate client.py
    return measurements, sensor_data
    collect.py -> command_follower.py : run_step(measurements, sensor_data,...)
    activate command_follower.py
    return control, controller_state
    collect.py -> collect.py : directions = get_directions()
    collect.py -> collect.py : controller_state.update(directions)
    opt episode_longitudinal_noise
    collect.py -> noiser.py : longitudial_noiser.compute_noise()
    activate noiser.py
    return control_noise
    end opt
    opt episode_longitudinal_noise
    collect.py -> noiser.py : lateral_noiser.compute_noise()
    activate noiser.py
    return control_noise_f
    end opt
    opt args.debug
      collect.py -> carla_game.py: carla_game.render()
    end opt
    collect.py -> collision_checker.py : test_collision()
    activate collision_checker.py
    return is_collided
    collect.py -> collect.py : reach_timeout()
    collect.py -> carla_game.py: carla_game.is_reset()
    activate carla_game.py
    return is_reset
    alt episode_ended
      alt episode_success
        collect.py -> collect.py : episode_number += 1
      else
        collect.py -> writer.py : delete_episode()
      end alt
      collect.py -> collect.py : reset_episode()
      activate data_writer.py
      collect.py -> data_writer.py : add_episode_metadata()
    else
    end alt
    collect.py -> client.py : send_control(control_noise_f)
    collect.py -> collect.py : image_count += 1
    end loop
    @enduml
    ```

    일단은 RequestNewEpisode 부분에서 crash가 일어나기 때문에 해당 부분을 Python API를 이용하여 개선
    Python API에 해당하는 부분이 없는 것으로 보임
    planner 및 데이터 저장부를 제외한 나머지 부분은 예제 코드를 참조하여 새로 작성하는 것이 나을 것으로 생각됨
    
