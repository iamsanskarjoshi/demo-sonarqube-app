FROM jenkins/jenkins:lts-jdk11

USER root

# Install docker CLI so Jenkins can run docker commands when /var/run/docker.sock is mounted
RUN apt-get update \
  && apt-get install -y --no-install-recommends ca-certificates curl gnupg2 lsb-release apt-transport-https software-properties-common git \
  && apt-get install -y --no-install-recommends docker.io \
  && rm -rf /var/lib/apt/lists/*

# Add jenkins user to docker group
RUN usermod -aG docker jenkins || true

USER jenkins

# Keep default entrypoint
