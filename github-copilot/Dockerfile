FROM panchalravi/agent-sandbox:base

ARG COPILOT_VERSION=0.0.399-0

RUN npm install -g @github/copilot@${COPILOT_VERSION} && \
    npm cache clean --force
