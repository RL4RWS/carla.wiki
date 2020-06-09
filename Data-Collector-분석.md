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
    ![Main Structure 1](http://www.plantuml.com/plantuml/png/ROzH2eCm38RVFKKV5Pm7y6487aH2BQuiRIIc6xlzD5Cgmpxr_qc-ZtIB04iAM9ZrMK9qLfhvOsvtOz6xgA4r0PvkiC080qnhMm9FI_EWHMgZtvbOAeM05Vy2SNbVQqq7Eed7CvXYNBsUOjblZbvdQ_FZlubn73P1RSG7H-dVjEEqP2U9uwwxRl9YFlZg_fpQ8vJL2LbqBeufu1S0)
    
    * collect.py::collect() : 데이터 수집 프로세스(1/1)
    ![Collecttion Structure 1](http://www.plantuml.com/plantuml/png/fL0nJWGn3Ept5LT20G-WG2TTGOVuGMGbrcrqYRDol21-puPWoGHqMrmNptZ6apbM0POrfycNbD3Bu_9vU7W-cEb9Xxlx2Rp4Tn0q_2W4Jk3EaB5hJsr-sSPVQhiqCShAPC1_iiGQ2pa_exyW_pWhVEhe46-Gc3iZT-thZ1N5uH9h2TiNXjKb0P7cUUk3YM5uFTwHyIILMDNcjRsjIsUjIIfqZhA6I91SOsyst51MhwjzV5UcVRWPQjVyQIQ0WFlWA9eYmmLTGrkV2yXi0WtRUrOGWiieq8ZzmsrRynhL4IciENq1)

    * collect.py::collect() : 데이터 수집 프로세스(2/2)
    ![Collecttion Structure 2](http://www.plantuml.com/plantuml/png/fLJDSjmW3BxxAJXwfrlFz9ffEdaJHZ5V7AOWF22QzktBsekNU1lt49z0wFkHm7fAGb6oTzqOdCCem_n7VVsXcjr3tVIdZaQnlqZGd7SkX5cD51tfYJm6ctJCp9Qd_gI8ZS9iKp3GdBtwhZpzjZvxVOtkTPq5Lzbr7K566n9gzRUyBa9oPEL1AKVu4ardbS0fn0LrLvZtn4Q_b6XuGrobOcQT17F_8Srv68PMVqVJE1a3ImpkN1SEiN2JuAZ5naOKxi19FQe9ec-1_dG4t8iCUJOaw6_uKnTcsIx11PwiP6EPdEPWqzxM9LRRiYNNt3YKmkSiMBVjZLJShWzL16nKyV49BoI8d_QXNzuveJYbmU0vJvqgtplrvasNm4ExZM23M5Ghr_q5sMG3w_4LuyzQWI29tivQptj0Qz-c5MDWZjv118slMgn7o5AuZqhP_wr8aCPESzpug8aTkTiDWWtCqhescl8u8gKbVc2vcGlFYEhBe_gsGE0I_e5zYrPgAmqS17M6zASLn-PYut-oInKxw5Qw8I6zATrJxH8A7HbJoRI7q7LIBKLKHn_Fk0Gs-lf2-zrBFVplhQS91PbPbiujMfTHt3sLLVRkBm0)

    * 1차 분석 결과
      * 일단은 RequestNewEpisode 부분에서 crash가 일어나기 때문에 해당 부분을 Python API를 이용하여 개선
      * Python API에 해당하는 부분이 없는 것으로 보임
      * planner 및 데이터 저장부를 제외한 나머지 부분은 예제 코드를 참조하여 새로 작성하는 것이 나을 것으로 생각됨

    * 다음 작업
      * RequestNewEpisode 부분 PythonAPI를 이용하여 재 작성
      * 나머지 Part 분석 수행
    
