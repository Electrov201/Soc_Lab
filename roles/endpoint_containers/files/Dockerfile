# Wazuh Agent Docker Image
FROM ubuntu:22.04

ENV DEBIAN_FRONTEND=noninteractive
ENV WAZUH_MANAGER=127.0.0.1

RUN apt-get update && apt-get install -y \
    curl \
    gnupg \
    apt-transport-https \
    && rm -rf /var/lib/apt/lists/*

# Install Wazuh Agent
RUN curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | gpg --dearmor -o /usr/share/keyrings/wazuh.gpg \
    && echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" > /etc/apt/sources.list.d/wazuh.list \
    && apt-get update \
    && apt-get install -y wazuh-agent \
    && rm -rf /var/lib/apt/lists/*

# Configure agent to connect to manager
RUN sed -i "s/MANAGER_IP/\${WAZUH_MANAGER}/g" /var/ossec/etc/ossec.conf || true

# Start Wazuh agent
CMD ["/var/ossec/bin/wazuh-control", "start"]
