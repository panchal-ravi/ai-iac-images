FROM panchalravi/agent-sandbox:base

ARG COPILOT_VERSION=0.0.380

RUN npm install -g @github/copilot@${COPILOT_VERSION} && \
    npm cache clean --force
