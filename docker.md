```
$ sudo apt-get update && \
	sudo apt-get install -y apt-transport-https ca-certificates curl software-properties-common && \
	curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add - && \
	sudo apt-key fingerprint 0EBFCD88 && \
	sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" && \
	sudo apt-get update && \
	sudo apt-get install -y docker-ce && \
	sudo usermod -aG docker ubuntu && \
	newgrp docker && \
	sudo curl -L "https://github.com/docker/compose/releases/download/2.27.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose && \
	sudo chmod +x /usr/local/bin/docker-compose && \
	sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose
```

```
$ docker -v # Docker 버전 확인
$ docker compose version # Docker Compose 버전 확인
```


### elastic Container Registry
내 개인 컴퓨터와 원격 컴퓨터(ec2) 모두 다운해줘야 된다.
[맥]
```
$ brew install awscli
$ aws --version # 잘 출력된다면 정상 설치된 상태
```
[윈도우(Windows)]
```
$ aws --version # 잘 출력된다면 정상 설치된 상태
```

원격 컴퓨터
```
$ sudo apt install amazon-ecr-credential-helper
cd ~
mkdir .docker
cd .docker
vi config.json

```
그다음 파일에 아래 형태로 작성
들여쓰기 주의 복붙말고 직접 입력
```
{
   "credsStore": "ecr-login"
}
```

### elastic Container Registry 사용자 권한 추가하기 registryFullAccesstion
사용자가 없다면 새로 생성한다. 


생성뒤 intellij 로와서 Dockerfile 을 생성한다.
```
FROM eclipse-temurin:17-jdk-alpine
COPY ./build/libs/*SNAPSHOT.jar project.jar
ENTRYPOINT ["java", "-jar", "project.jar"]
```