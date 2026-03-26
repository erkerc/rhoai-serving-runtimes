FROM vllm/vllm-openai:v0.17.1

# Create cache directories and grant the root group (which OpenShift uses) read/write access
RUN mkdir -p /.cache/huggingface /.config/vllm /workspace && \
    chmod -R g+rwx /.cache /.config /workspace

# Switch to a non-root user
USER 1001
