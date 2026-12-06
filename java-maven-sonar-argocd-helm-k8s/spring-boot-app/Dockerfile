
# Stage 1: Get the updated Docker CLI
FROM docker:29-cli AS dockercli

# Stage 2: Keep your existing Maven + Java agent image
FROM abhishekf5/maven-abhishek-docker-agent:v1

USER root

# Copy the updated Docker CLI into the existing agent
COPY --from=dockercli /usr/local/bin/docker /usr/local/bin/docker

# Verify the Docker CLI
RUN /usr/local/bin/docker --version

# Keep root as the agent user
USER root
