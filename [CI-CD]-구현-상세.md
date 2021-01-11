기존에 CI는 generic webhook trigger로 github Merge가 일어나면 발생되도록 설정되어있었다. 

Build는 jenkins에서 제공하는 Execute shell로 설정되어있었다. 

실행할 명령은 아래와 같다. 

```shell
echo '============== CI Start ================='

sudo ./gradlew build -x test

echo '============== CI Complete ==============='
```

해당 젠킨스에 대한 설치, 설정 히스토리를 모르는 상태여도 console output을 보면 도움이된다. 

위의 CI명령은 /var/lib/jenkins/workspace/Eussya에서 실행되고, 
저 경로가 api git이 clone되어있는 프로젝트다.
 
해당 프로젝트가 빌드되면, 경로상에 jar가 생성되고, merge로 인해 최신 버전 코드로 작성된 jar는 실행되고있는 jar를 대신해야한다. 

jenkins에서는 빌드 후 조치 기능을 제공하는데, 여기서 Execute scripts로 빌드스크립트를 실행시키는 방법으로 진행하기로 했다(이유는 그냥 내가 해봤던거여서..)

build스크립트를 만들고 해당 빌드스크립트를 실행하도록 했다.



```
echo 'CD start...'
  
PROJECT_REPOSITORY=/home/eussya
TARGET_JAR=/var/lib/jenkins/workspace/Eussya/build/libs/*.jar

sudo cp $TARGET_JAR $PROJECT_REPOSITORY

echo 'Running Application Check'

RUNNING_JAR_PID=$(pgrep -f eussya-eussya-api.*.jar)

echo "running pid: $RUNNING_JAR_PID"

if [ -z $RUNNING_JAR_PID ]
then
        echo 'any process is not running'
else
        echo "kill -15 $RUNNING_JAR_PID"
        sudo kill -15 $RUNNING_JAR_PID
    sleep 3
fi

echo "Deploy New Application"


JAR_NAME=$(ls -tr $PROJECT_REPOSITORY/ | grep jar | tail -n 1)

echo "JAR Name: $JAR_NAME"

nohup java -jar -DJASYPT_PASSWORD=sprouttsecret $PROJECT_REPOSITORY/$JAR_NAME 2>&1 &
```

- 기존 jar를 종료시키는 부분
- DJASYPT_PASSWORD 설정부분
- background로 실행시키기 위한 마지막 명령줄

등을 보면될것같고, 혹시 빌드스크립트가 잘못되었거나, 더 나은 방향이 있으면 수정 환영합니다