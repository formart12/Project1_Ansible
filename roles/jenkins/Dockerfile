# Jenkins 공식 이미지 사용
FROM jenkins/jenkins:lts

# Docker 설치를 위해 관리자 권한 사용
USER root

# Docker CLI 설치
RUN apt-get update && \
    apt-get install -y docker.io && \
    rm -rf /var/lib/apt/lists/*

# 기본 Jenkins 사용자로 복귀
USER jenkins