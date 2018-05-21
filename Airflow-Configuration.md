

## MAC 환경변수
* 기본적으로 ``` $ env ``` 를 입력하면 현재 세션에 정의된 환경 변수들을 화면에 출력함
* $AIRFLOW_HOME는 기본적으로 '~/airflow' 로 셋팅됨
* 연습용으로 Home을 다른 곳에 셋팅하고 싶다면, pip install airflow 하기 전에 ``` export AIRFLOW_HOME=~/Development/airflow-workbook ``` 을 실행할 것
* ``` echo $AIRFLOW_HOME ```로 잘 셋팅되었는 지 확인하자.

## Airflow 셋팅
* ``` pip install airflow  ```
* ``` airflow  initdb ```를 하면 airflow.cfg, airflow.db, unittests.cfg 파일이 생성된다.

## Autoenv 셋팅
* .env 파일 생성 후 ``` source ~/.venv/airflow-workbook/bin/activate ``` 입력 (virtualenv 있는 디렉토리 입력)
* 지금 repository를 테스트용으로만 사용하려면 .env에 ``` export AIRFLOW_HOME=~/Development/airflow-workbook/ ```도 추가 (airflow test 디렉토리 입력)
* 테스트가 아닌 airflow를 사용하려면 AIRFLOW_HOME을 다시 셋팅해주어야 한다. ex) ``` export AIRFLOW_HOME=~/airflow ```

## Airflow 실행
<pre><code># 8080 기본 포트로 airflow 실행
airflow webserver -p 8080
airflow scheduler -p 8080

# daemon으로 실행
airflow webserver -D
airflow scheduler -D

# process 확인
ps -ef | grep airflow

# process 죽이기
* cat $AIRFLOW_HOME/airflow-webserver.pid | xargs kill
* cat $AIRFLOW_HOME/airflow-scheduler.pid | xargs kill</code></pre>

airflow 웹서버와 스케줄러를 실행시키면
airflow-webserver.pid와 airflow-scheduler.pid 가 생성된다.

