# Image for running the OpenAI Agents SDK adapter under --isolation docker:
#   docker build -t boundarycheck-openai-agents -f adapters/openai-agents-python/Dockerfile .
#   boundarycheck run --adapter openai-agents-python --isolation docker \
#     --image boundarycheck-openai-agents --isolation-binary <linux boundarycheck> \
#     -- python3 adapters/openai-agents-python/agent.py
# Dependencies come only from the hash-locked requirements.
FROM python:3.13-slim-trixie@sha256:168d3a5d10f2152f8e8d77b6843ac82c22a846cfefeef7afdf9aa630404e82a7
COPY adapters/openai-agents-python/requirements.lock /tmp/requirements.lock
RUN python -m pip install --no-cache-dir --require-hashes --no-deps -r /tmp/requirements.lock \
 && python -m pip check \
 && rm /tmp/requirements.lock
