# Docker Images
* **Xavier(JP5):** NOPE
* **Orin(JP6):** TODO

## Old Images
<details><summary><a href="https://hub.docker.com/repository/docker/corupta/lmdeploy/tags/0.8.1-r35.6.1-cp312-cu122-20.04/">corupta/tensorrt_llm:0.21.0-r36.4-cp312-cu128-24.04</a></summary>

```
git clone https://github.com/corupta/jetson-containers-jp5.git && cd jetson-containers-jp5 && git checkout 8ca4c27
LSB_RELEASE=24.04 CUDA_VERSION=12.8 PYTHON_VERSION=3.12 PYTORCH_VERSION=2.7 NUMPY_VERSION=1 TENSORRT_VERSION=10.7 jetson-containers build tensorrt_llm:0.21.0
```
</details>

## Notes
* 0.21.0 corresponds to 0.21.0rc1 commit [NVIDIA/TensorRT-LLM#9c012d5](https://github.com/NVIDIA/TensorRT-LLM/commit/9c012d5)
* I spent almost 50 hours trying to make newer versions of TensorRT work to get this one running on Xavier, but no, we can only use TensorRT 8.6 on it; libnvinfer is not open source, and we can't patch it easily. There remains a slight chance that I can patch the whole TensorRT-LLM to make it run on Xavier, but no promises.
* Orin version is almost ready. Pypi is down at the moment, I'll continue when it is up.


# Jetson Orin Series Example
<details><summary>TODO</summary>

```
:)
```
</details>


# Roadmap
<!-- Completed: ✅, In Progress: 🔄, Failed/Canceled ❌ -->
<details><summary>❌ Build tensorrt-llm:0.21.0 for Xavier</summary>
It might not be a good idea :/
</details>
<details><summary>✅ Build tensorrt-llm:0.21.0 for Orin</summary>
Even building it for Orin required me to do several patches. I successfully built it once and had some runtime issues. I'm currently fixing those issues to reach a stable version, yet pypi went down while doing so. I'll continue when it is up.
</details>
<details><summary>🔄 Re-build tensorrt-llm:0.21.0 for Orin</summary>
We need to include flash-attention too if we want to run Qwen2-VL for example. `FlashAttention2 has been toggled on, but it cannot be used due to the following error: the package flash_attn seems to be not installed. Please refer to the documentation of https://huggingface.co/docs/transformers/perf_infer_gpu_one#flashattention-2 to install Flash Attention 2.` Also, tensorrt backend currently does not support Qwen3, we can only run it with pytorch backend, when a new version of tensorrt-llm is ready, we should build it.
</details>

