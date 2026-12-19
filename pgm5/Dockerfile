
# Use Jenkins LTS image
FROM jenkins/jenkins:lts

# Switch to root
USER root

# Install Docker
RUN apt-get update && apt-get install -y docker.io

# Switch back to Jenkins user
USER jenkins

