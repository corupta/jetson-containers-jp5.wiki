# Docker Images
<details><summary><b>Xavier(JP5): </b> <a href="https://hub.docker.com/layers/corupta/lmdeploy/0.8.1-r35.6.1-cp312-cu122-20.04/images/sha256-c3a5c03d01bd66f1fc7b4ac5c6ae3a202da634384825812b4532c5b7fc64bdc2">corupta/lmdeploy:0.8.1-r35.6.1-cp312-cu122-20.04</a></summary>

```
git clone https://github.com/corupta/jetson-containers-jp5.git && cd jetson-containers-jp5 && git checkout 93e29f
CUDA_VERSION=12.2 PYTHON_VERSION=3.12 PYTORCH_VERSION=2.7 NUMPY_VERSION=1 CUDNN_VERSION=9.10 jetson-containers build lmdeploy:0.8.1
```

</details><details><summary><b>Orin(JP6): </b><a href="https://hub.docker.com/layers/corupta/lmdeploy/0.8.1-r36.4-cp312-cu128-24.04/images/sha256-9f90a126e1992d87375f595ae60f17b7ed9e0f9b7cf19a2c94afada9eac88873">corupta/lmdeploy:0.8.1-r36.4-cp312-cu128-24.04</a></summary>

```
git clone https://github.com/corupta/jetson-containers-jp5.git && cd jetson-containers-jp5 && git checkout b985f3
LSB_RELEASE=24.04 CUDA_VERSION=12.8 PYTHON_VERSION=3.12 PYTORCH_VERSION=2.7 NUMPY_VERSION=1 jetson-containers build lmdeploy:0.8.1
```
</details>

## Old Images

## Notes
* 0.8.1 corresponds to 0.8.0 commit [InternLM/lmdeploy#19f6d68](https://github.com/InternLM/lmdeploy/commit/19f6d68)
* Both pytorch and turbomind backends should work, but I might've undertested pytorch backend.
* When experimenting if you get `[TM][ERROR] CUDA runtime error: out of memory /opt/lmdeploy/src/turbomind/core/allocator.cc:49` error, if the error includes `weights` try a smaller model, otherwise lower `cache-max-entry-count` or `quant-policy`.

# Jetson Xavier Series Example
<details><summary>Docker Compose</summary>

```
services:
  llm-server:
    stdin_open: true
    tty: true
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities:
                - gpu
    ports:
      - 9000:9000
    environment:
      - DOCKER_PULL=always
      - HUGGING_FACE_HUB_TOKEN=${HUGGINGFACE_TOKEN}
      - HF_HUB_CACHE=/root/.cache/huggingface
    pull_policy: always
    volumes:
      - /mnt/nvme/cache:/root/.cache
    image: corupta/lmdeploy:0.8.1-r35.6.1-cp312-cu122-20.04
    command: lmdeploy serve api_server Intel/DeepSeek-R1-0528-Qwen3-8B-int4-AutoRound-awq-inc
      --reasoning-parser deepseek-r1
      --backend turbomind
      --cache-max-entry-count 0.5
      --quant-policy 8
      --model-format awq
      --server-port 9000
```
</details>
<details><summary>Deepseek R1 0528 Distilled Qwen3 (int4 awq) Example</summary>

https://github.com/user-attachments/assets/e2515eda-365a-4d66-a54f-bc0b5aee1a64
</details>

# Jetson Orin Series Example
<details><summary>Docker Compose</summary>

```
services:
  llm-server:
    stdin_open: true
    tty: true
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities:
                - gpu
    ports:
      - 9000:9000
    environment:
      - DOCKER_PULL=always
      - HUGGING_FACE_HUB_TOKEN=${HUGGINGFACE_TOKEN}
      - HF_HUB_CACHE=/root/.cache/huggingface
    pull_policy: always
    volumes:
      - /mnt/nvme/cache:/root/.cache
    image: corupta/lmdeploy:0.8.1-r36.4-cp312-cu128-24.04
    command: lmdeploy serve api_server Intel/DeepSeek-R1-0528-Qwen3-8B-int4-AutoRound-awq-inc
      --reasoning-parser deepseek-r1
      --backend turbomind
      --cache-max-entry-count 0.3
      --quant-policy 8
      --model-format awq
      --server-port 9000
```
</details>


# Roadmap
<!-- Completed: ✅, In Progress: 🔄, Failed/Canceled ❌ -->
<details><summary>✅ Build lmdeploy, tag it as 0.8.1</summary>
Build succeeded for both Orin and Xavier :)
</details>
<details><summary>🔄 Rebuild lmdeploy, tag it as 0.8.2</summary>

~~It seems the turbomind engine has new commits enabling rope-yarn support. It enables extending the Qwen3 context size correctly (in par with the official docs) to 128k.~~ 0.8.1 already has it, doesn't seem to use attn-factor tho. Let's rebuild when some significant updates are done.
</details>

