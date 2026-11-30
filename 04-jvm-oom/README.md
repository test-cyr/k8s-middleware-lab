# 04. JVM 메모리(OOM) 재현

## 목표
Tomcat의 힙 메모리 부족(OutOfMemoryError)을 일부러 일으키고, 로그와 힙 덤프로 원인을 확인한다.
아래 JSP는 실무 코드가 아니라, 메모리 누수를 흉내 내려고 만든 학습용 코드다.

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
- Tomcat 이미지에는 `curl`이 없어서 파드 안에서 호출하는 명령이 실패했다. 그레서 `port-forward`로 내 컴퓨터에서 호출했다.
- ConfigMap으로 JSP 파일만 넣어도 별도 빌드 없이 Tomcat이 처리했다.
