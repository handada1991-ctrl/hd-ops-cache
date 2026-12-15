# tela prebuilt for Tesla T4 (sm_75)

**tela** 是 [sfumato-ai/tela](https://github.com/sfumato-ai/tela) 的 C++/CUDA 推理引擎（MiniMax-H3 视频/音频）。上游官方只发 `sm_86/89/120` 的二进制；本仓库在 GitHub Actions 的免费 CPU runner 上编译 **Turing `sm_75`** 版本，供 **Colab / Kaggle 免费 T4** 直接下载使用。

- 引擎源码钉死 [sfumato-ai/tela@`86971e1`](https://github.com/sfumato-ai/tela/tree/86971e180abe7de497b12c3e2086f2e1e2c603c0)（[issue #365](https://github.com/sfumato-ai/tela/issues/365) 在真 T4 上验证过的 commit）
- 容器 `nvidia/cuda:13.0.0-devel-ubuntu24.04`，`-DCMAKE_CUDA_ARCHITECTURES=75`
- 产物 `tela_dist/`：`bin/tela`（约 70 MB，含 56 个 sm_75 cubin）+ `lib/libtela.so` + `lib/libtela_w4a4.so` + presets + assets（act-scales、tokenizer）
- License 随上游：BUSL-1.1（年营收 < $1M 免费，含商用）

## 下载

```bash
curl -L -o tela.tar.gz \
  https://github.com/handada1991-ctrl/tela-sm75-build/releases/download/build-4/tela-dist-sm75-cu13.0-86971e1.tar.gz
tar xzf tela.tar.gz
./tela_dist/bin/tela doctor
```

> 资产名规则：`tela-dist-sm75-cu13.0-<上游commit短sha>.tar.gz`。找最新版看 [Releases](../../releases)。

## 在 Colab/Kaggle T4 上使用

```bash
export TELA_MODELS=/content/tela_models
./tela_dist/bin/tela render \
  --checkpoint minimax-h3-fl2va-int4.safetensors --quant dit=w4a8 \
  --quant text=w4a8 --quant vae-video-dec=int8 \
  --sampler piflow --steps 4 --shift 12/3 \
  --spark off --vram-budget 12gb \
  --lora none \
  --dwd-adapter pi_h3_1_5_4step_dwd_adapter_int8_convrot.safetensors \
  --first-frame start.png \
  --width 960 --height 544 --frames 124 \
  --cfg 1.0 --audio generate --seed 8813 \
  --prompt @prompt.txt -o out.mp4
```

**T4 硬约束**（issue #365 实证）：
- 必须 `--spark off`——Spark reblock 内核的共享内存需求超过 sm_75 上限，不加会在采样开始时 abort
- 建议 `--vram-budget 12gb`（T4 15 GB，留余量）

权重下载（int4 全套约 28 GB）见上游 `docs/cli.md`（`sfumato-ai/MiniMax-H3-INT4` + `Lakonik/pi-H3` 的 DWD adapters）。

## 重新编译

Push 到 `main` 即自动触发（约 20 分钟），或 `gh workflow run build-tela-sm75`。需要同 CUDA 大版本（cu13.x）的 Linux x86-64 环境才能运行产物。

## 致谢

- [sfumato](https://github.com/sfumato-ai) 的 tela 引擎与其上游贡献者
- [issue #365 作者](https://github.com/sfumato-ai/tela/issues/365) 提供的 T4 实测配方（build 命令与 `--spark off` 约束）
