# 목적
  * 강화학습 적용을 위해 CARLA 논문에 있는 Driving Benchmark(CoRL, CARLA100)를 적용할 필요가 있다.
  * 하지만 해당 Benchmark는 CARLA 버전 0.8.x 를 기반으로 구현되어 있기 때문에, 이를 0.9.x API에 맞추어 수정이 필요하다.
  * Driving Benchmark 소스 코드는 Data Collector에 의존성이 있어서 Data Collector를 일단 0.9.x API에 맞추어 수정해야 한다.

# TODO
  * data collector 소스 코드 분석
  * 0.9.x API 분석
  * CARLA 0.9.x 용 data collector 구현
  * 최종 목표: origin branch에 pull request 및 merge

# Source Code 분석 
  * 소프트웨어 정적 구조
    * TODO: Source File Structure(tree 명령을 이용하여 print 후 진행)
     ```
       carla
       carla_game
       dataset_configurations
       docs
       modules
       tools
       collect.py
       multi_gpu_collection.py
       requirements.yml
     ```
    * TODO: Software Architecture (sphinx나 doxygen을 이용하여 Class Diagram으로 표현)
  * 소프트웨어 동적 구조
    * TODO: 소프트웨어 기능 별 Sequence Diagram