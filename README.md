# tela sm_75 (Tesla T4) build

GitHub Actions 上用免费 CPU runner 编译 **sfumato-ai/tela** 的 Turing `sm_75` 版本。
编译不需要 GPU（只用 nvcc 生成 cubin），所以完全不占 Colab 的 GPU 额度。

- 引擎源码固定到 `86971e1`（issue #365 在真 T4 上验证过的 commit，不跟 HEAD 漂）
- 容器 `nvidia/cuda:13.0.0-devel-ubuntu24.04`
- `-DCMAKE_CUDA_ARCHITECTURES=75`，只编 `tela-cli`
- 产物：`tela-dist-sm75-cu13.0-<sha7>.tar.gz`（内含 `dist/bin/tela`）

## 用

```bash
# 1) 触发构建（或 push 一个 v* tag 自动发 Release）
gh workflow run build-tela-sm75

# 2) 拿产物（Release 资产，Colab 端 curl 直下，不需要 token）
curl -L -o tela.tar.gz https://github.com/<owner>/tela-sm75-build/releases/download/<tag>/tela-dist-sm75-cu13.0-86971e1.tar.gz
tar xzf tela.tar.gz && ./dist/bin/tela doctor
```

在 T4 上跑时记得 `--spark off --vram-budget 12gb`（sm_75 的 Spark reblock 内核共享内存不够）。
