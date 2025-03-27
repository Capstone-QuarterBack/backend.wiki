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

```
name: Deploy To EC2

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Github Repository 파일 불러오기
        uses: actions/checkout@v4

      - name: JDK 17버전 설치
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17

      - name: application.yml 파일 만들기
        run: echo "${{ secrets.APPLICATION_PROPERTIES }}" > ./src/main/resources/application.yml

      - name: 테스트 및 빌드하기
        run: |
          chmod +x ./gradlew
          ./gradlew clean build

      - name: AWS Resource에 접근할 수 있게 AWS credentials 설정
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-region: ap-northeast-2
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}

      - name: ECR에 로그인하기
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Docker 이미지 생성
        run: docker build -t instagram-server2 .

      - name: Docker 이미지에 Tag 붙이기
        run: docker tag instagram-server2 ${{ steps.login-ecr.outputs.registry }}/instagram-server2:latest

      - name: ECR에 Docker 이미지 Push하기
        run: docker push ${{ steps.login-ecr.outputs.registry }}/instagram-server2:latest

      - name: SSH로 EC2에 접속하기
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USERNAME }}
          key: ${{ secrets.EC2_PRIVATE_KEY }}
          script_stop: true
          script: |
            docker stop instagram-server2 || true
            docker rm instagram-server2 || true
            docker pull ${{ steps.login-ecr.outputs.registry }}/instagram-server2:latest
            docker run -d --name instagram-server2 -p 8080:8080 ${{ steps.login-ecr.outputs.registry }}/instagram-server2:latest
```

