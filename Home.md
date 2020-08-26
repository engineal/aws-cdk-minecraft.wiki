## Minecraft CDK constructs

This library provides CDK constructs that can be used to fully automate a Minecraft server running on ECS.

This library supports both Java and Bedrock servers, using docker images from the following projects:
* Java: https://github.com/itzg/docker-minecraft-server
* Bedrock: https://hub.docker.com/r/itzg/minecraft-bedrock-server

### Features:
* Cost savings by automatically suspending the Minecraft server task when no one is playing
* Automatic backups with configurable retention policies
* Automated modpack installation (for Java Minecraft servers)
* Centralized monitoring using AWS Cloudwatch logs and metrics
