~~~ python
import argparse
import logging

from version084.benchmark_tools import run_driving_benchmark
from version084.driving_benchmarks import CoRL2017, CARLA100
from version084.benchmark_tools.experiment_suites.basic_experiment_suite import BasicExperimentSuite
from version084.benchmark_tools.agent import ForwardAgent

if __name__ == '__main__':

    argparser = argparse.ArgumentParser(description=__doc__)
    argparser.add_argument(
        '-v', '--verbose',
        action='store_true',
        dest='verbose',
        help='print some extra status information')
    argparser.add_argument(
        '-db', '--debug',
        action='store_true',
        dest='debug',
        help='print debug information')
    argparser.add_argument(
        '--host',
        metavar='H',
        #default='localhost',
        default='127.0.0.1',
        help='IP of the host server (default: localhost)')
    argparser.add_argument(
        '-p', '--port',
        metavar='P',
        default=2000,
        type=int,
        help='TCP port to listen to (default: 2000)')
    argparser.add_argument(
        '-c', '--city-name',
        metavar='C',
        default='Town01',
        help='The town that is going to be used on benchmark'
             + '(needs to match active town in server, options: Town01 or Town02)')
    argparser.add_argument(
        '-n', '--log_name',
        metavar='T',
        default='test',
        help='The name of the log file to be created by the benchmark'
    )
    argparser.add_argument(
        '--corl-2017',
        action='store_true',
        help='If you want to benchmark the corl-2017 instead of the Basic one'
    )
    argparser.add_argument(
        '--carla100',
        action='store_true',
        help='If you want to use the carla100 benchmark instead of the Basic one'
    )
    argparser.add_argument(
        '--continue-experiment',
        action='store_true',
        help='If you want to continue the experiment with the same name'
    )

    args = argparser.parse_args()
    print(args)
~~~
<br>

위에서 args값을 출력해 보면 Namespace에 아래와 같은 내용이 추가된 것을 확인할 수 있다.  

**기본값**
~~~ 
Namespace(carla100=False, city_name='Town01', continue_experiment=False, corl_2017=False, debug=False, host='localhost', log_name='test', port=2000, verbose=False)
~~~  

<br>  

물론 프로그램 실행시 아래와 같은 옵션을 추가해 주면 내용이 변경 된다.  

~~~
 ./benchmarks_084.py --city-name Town02  
~~~
  

~~~
Namespace(carla100=False, city_name='Town02', continue_experiment=False, corl_2017=False, debug=False, host='localhost', log_name='test', port=2000, verbose=False)
~~~

<br>
<br>

~~~ python
    if args.debug:
        log_level = logging.DEBUG
    elif args.verbose:
        log_level = logging.INFO
    else:
        log_level = logging.WARNING

    logging.basicConfig(format='%(levelname)s: %(message)s', level=log_level)
    logging.info('listening to server %s:%s', args.host, args.port)

    # throttle=0.9로 설정하고 steer=0으로 설정한다. 정면방향 0.9 속도로 움직인다.
    agent = ForwardAgent()
~~~
<br>
ForwardAgent의 코드는 다음과 같다.

~~~ python
class ForwardAgent(Agent):
    """
    Simple derivation of Agent Class,
    A trivial agent agent that goes straight
    """
    def run_step(self, measurements, sensor_data, directions, target):
        control = VehicleControl()
        control.throttle = 0.9

        return control
~~~


**Measurements**: the entire state of the world received by the client from the CARLA Simulator. These measurements contains agent position, orientation, dynamic objects information, etc.  
**Sensor Data**: The measured data from defined sensors, such as Lidars or RGB cameras.  
**Directions**: Information from the high level planner. Currently the planner sends a high level command from the follwoing set: STRAIGHT, RIGHT, LEFT, NOTHING.  
**Target Position**: The position and orientation of the target.  


<br>

~~~ python
# 벤치마크에 사용할 평가 기준 corl_2017과 carla100중에 하나를 설정한다.
if args.corl_2017:
    experiment_suite = CoRL2017(args.city_name)
elif args.carla100:
    experiment_suite = CARLA100(args.city_name)
else:
    print (' WARNING: running the basic driving benchmark, to run for CoRL 2017'
           ' experiment suites, you should run'
           ' python driving_benchmark_example.py --corl-2017')

    # city_name을 확인하고 town에 관련된 파라메터를 설정한다. 
    experiment_suite = BasicExperimentSuite(args.city_name)
print('start run_driving_benchmark')
~~~

~~~ python
# Now actually run the driving_benchmark
run_driving_benchmark(agent, experiment_suite, args.city_name,
                      args.log_name, args.continue_experiment,
                      args.host, args.port)
~~~

run_driving_benchmark 메소드는 아래와 같은 기본값으로 설정되어 있다.  

~~~ python
def run_driving_benchmark(agent, experiment_suite, city_name='Town01', log_name='Test',
        continue_experiment=False, host='127.0.0.1', port=2000):
~~~


