# 04. JVM 메모리(OOM) 재현

## 목표
온프레미스 Tomcat에서 하던 JVM 메모리 장애 분석(힙 OOM, GC 로그, 힙 덤프)을 쿠버네티스에서 재현하고, 컨테이너 환경에서 달라지는 점을 확인한다.
이에 JSP는 실무 코드가 아니라, 메모리 누수를 재현해보려고 만든 학습용 코드다. 

## 테스트 환경 준비
- `leak-configmap.yaml`: 호출할 때마다 10MB를 목록에 쌓고 지우지 않는 JSP
- `tomcat-oom.yaml`: 힙 최대 128MB, GC 로그와 OOM 시 힙 덤프를 `/dumps`에 저장하도록 JVM 옵션을 준 Tomcat

`kubectl apply -f leak-configmap.yaml`  
`kubectl apply -f tomcat-oom.yaml`  
`kubectl get pods` 
![oom pod](/docs/images/57.oom-pod.png) 

- `tomcat-oom` 파드가 `Running`이 됐다.

## JVM 옵션 확인 
`kubectl logs deploy/tomcat-oom | grep "Command line argument" | grep -E "Xms|Xmx|Xlog|HeapDump"`  
![java opts](/docs/images/58.oom-java-opts.png)  

- Tomcat 시작 로그에 `-Xmx128m` 등 JVM 옵션이 찍혔다.

## JSP 호출
`kubectl port-forward deployment/tomcat-oom 8084:8080`  
`curl -s http://localhost:8084/leak.jsp`  
![first call](/docs/images/59.oom-first-call.png) 

- `allocated 10 MB`가 나왔다.

## 확인한 점
- 온프레미스에서는  `setenv.sh` 등으로 주던 JVM 옵션을 쿠버네티스에서는 Deployment의 환경변수(`JAVA_OPTS`)로 넘겼고, Tomcat 시작 로그의 `Command line argument`로 확인됐다.
- Tomcat 이미지에는 `curl`이 없어서 파드 안에서 호출하는 명령이 실패했다. 그레서 `port-forward`로 내 컴퓨터에서 호출했다.
- ConfigMap으로 JSP 파일만 넣어도 별도 빌드 없이 Tomcat이 처리했다.


## OOM 재현

`leak.jsp`를 반복 호출해서 힙(128MB)을 넘겼다.

### OOM 전 상태
`kubectl get pods`
`kubectl exec deploy/tomcat-oom -- ls -la /dumps`
![before](/docs/images/60.oom-before.png)

### OOM 발생
`for i in $(seq 1 20); do curl -s -o /dev/null -w "%{http_code} " http://localhost:8084/leak.jsp; done; echo`
![trigger](/docs/images/61.oom-trigger.png)

### 파드 상태와 덤프 파일
`kubectl get pods` 
`kubectl exec deploy/tomcat-oom --ls -la /dumps`
![pod dumps](/docs/images/62.oom-pod-dumps.png)

### OOM 에러 로그
`kubectl logs deploy/tomcat-oom | grep -E "OutOfMemoryError|Dumping heap|Heap dump file" | head -5` 
![error log](/docs/images/63.oom-error-log.png) 

### GC 로그
`kubectl exec deploy/tomcat-oom -- tail -15 /dumps/gc.log` 
![gc log](/docs/images/64.oom-gc-log.png)

### 확인한 점
- 힙 OOM이 났는데도 파드는 `1/1 Running`, `RESTARTS 0`이었다. OOM이 난 요청은 500으로 실패했지만 JVM 프로세스는 종료되지 않아서, 쿠버네티스는 이상을 감지하지 못했다. 헬스체크(probe)가 없으면 이런 파드가 서비스에 계속 남는다.
- 힙 덤프(약 124MB)와 GC 로그는 `/dumps`(emptyDir)에 남았다. 온프레미스에서는 `HeapDumpPath`가 서버 디스크였지만, 여기서는 파드 볼륨이라 파드가 삭제되면 같이 사라진다.
- GC 로그에서 `Pause Full ... 119M->119M`이 반복됐다. Full GC를 해도 힙이 줄지 않으니 객체가 해제되지 않는 누수 패턴이다.


## 컨테이너 메모리 limit 초과 (OOMKilled)

JVM 힙 최대(`-Xmx512m`)를 컨테이너 limit(256Mi)보다 크게 잡고, 같은 JSP로 메모리를 채웠다. 설정은 `tomcat-oom-limit.yaml`.

### 배포 상태
`kubectl get pods` 
![limit before](/docs/images/65.limit-before.png) 

컨테이너가 인식한 메모리 limit
`kubectl exec deploy/tomcat-limit -- cat /sys/fs/cgroup/memory.max` 
![cgroup](/docs/images/66.limit-cgroup.png) 

### 메모리 채우기
`for i in $(seq 1 40); do curl -s -m 5 -o /dev/null -w "%{http_code} " http://localhost:8085/leak.jsp; done; echo`
![trigger](/docs/images/67.limit-trigger.png) 

### 컨테이너 종료 확인
`kubectl get pods`  
`kubectl describe pod -l app=tomcat-limit | grep -A6 "Last State"`  
![oomkilled](/docs/images/68.limit-oomkilled.png) 

### 재시작 후 /dumps
`kubectl exec deploy/tomcat-limit -- ls -la /dumps` 
![dumps](/docs/images/69.limit-dumps.png) 

### 확인한 점
- 힙 한도(`-Xmx128m`)를 넘은 OOM은 `OutOfMemoryError`가 나고 파드는 `Running`, `RESTARTS 0`으로 남았다. 컨테이너 limit(256Mi)을 넘은 OOM은 `OOMKilled`(137)로 컨테이너가 종료되고 `RESTARTS`가 1로 올라갔다. 앞의 경우는 쿠버네티스가 감지하지 못했고, 뒤의 경우는 자동으로 재시작됐다.
- `-Xmx`(512m)를 컨테이너 limit(256Mi)보다 크게 잡았더니 JVM이 `OutOfMemoryError`를 내기 전에 컨테이너가 죽었다. 그래서 힙 덤프도 남지 않았다. 힙 외 영역(메타스페이스, 스레드 스택 등)도 컨테이너 메모리를 쓰기 때문에, `-Xmx`는 limit보다 충분히 작게 잡아야 한다.
- 컨테이너가 재시작된 뒤에도 `/dumps`(emptyDir)에는 이전 컨테이너의 GC 로그(`gc.log.0`)가 남아 있었다. emptyDir은 컨테이너 재시작에는 유지되고, 파드가 삭제될 때 사라진다.

