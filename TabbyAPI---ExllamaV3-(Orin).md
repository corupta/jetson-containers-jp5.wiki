# Docker Images
* **Xavier(JP5):** NOT SURE.
<details><summary><b>Orin(JP6): WIP</b> <a href="https://hub.docker.com/layers/corupta/tabbyapi/0.0.1-r36.4.4-cp312-cu128-24.04/images/sha256-whatevershais">corupta/tabbyapi:0.0.1-r36.4.4-cp312-cu128-24.04</a></summary>

```
git clone https://github.com/corupta/jetson-containers-jp5.git && cd jetson-containers-jp5 && git checkout <todo-write-commit-hash>
LSB_RELEASE=24.04 L4T_VERSION=36.4.4 CUDA_VERSION=12.8 PYTHON_VERSION=3.12 jetson-containers build tabbyapi:0.0.1
```
Note that tabbyapi latest commit hash was `41511f56c65ff0d5d7d7fca2adc07a0b0a7a508a` the build script pulls the latest from main.
</details>

## Old Images
<details><summary> <a href="https://hub.docker.com/layers/corupta/exllama/0.0.23-r36.4.4-cp312-cu128-24.04/images/sha256-whatevershais">corupta/exllama:0.0.23-r36.4.4-cp312-cu128-24.04</a></summary>

```
git clone https://github.com/corupta/jetson-containers-jp5.git && cd jetson-containers-jp5 && git checkout <todo-write-commit-hash>
LSB_RELEASE=24.04 L4T_VERSION=36.4.4 CUDA_VERSION=12.8 PYTHON_VERSION=3.12 jetson-containers build exllama:0.0.23
```
Note that exllama latest commit hash was `1744361cc2132b720e5dddd99a11e9efcc028f3c` the build script pulls the latest from main.
</details>

## Notes
* Building exllamav3 and tabby at the moment.


# Jetson Orin Series Example
todo ...
try deepseek and nanbeige.

# Roadmap
<!-- Completed: ✅, In Progress: 🔄, Failed/Canceled ❌, Unsure ❓ -->
<details><summary>❓ Build exllama:0.0.23 for Xavier</summary>
It might work just fine to be honest, but let's test on Orin first..
</details>
<details><summary>❓ Build tabbyapi:0.0.1 for Xavier</summary>
It might work just fine to be honest, but let's test on Orin first..
</details>
<details><summary>🔄 Build exllama:0.0.23 for Orin</summary>
Building at the moment.
</details>
<details><summary>🔄 Build tabbyapi:0.0.1 for Orin</summary>
Building at the moment.
</details>