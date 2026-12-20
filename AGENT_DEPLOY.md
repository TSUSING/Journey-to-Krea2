# Agent 快速部署 ComfyUI 并生成测试图指令

如果用户要求快速部署 ComfyUI 并生成一张测试图，请严格按以下步骤执行，目标是最终产出一张真实可用的成图，而不仅仅是给用户发教程或链接：

## 1. 检测本机性能与已有环境（只做只读检测，禁止直接安装或下载）
- 运行命令检测：操作系统、GPU 型号与显存（如 `nvidia-smi`）、系统内存（RAM）、目标磁盘剩余空间、Python/Git 版本，以及网络能否直连 Hugging Face。
- 同时检查本机是否已有现成的 ComfyUI 目录（避免重复安装）。

## 2. 根据性能分流（未获确认前，不要开始任何下载或安装）
- **【情况 A：无法本地部署】** 无 NVIDIA 独显、纯核显、显存 `< 6GB`，或可用磁盘 `< 20GB`：
  - 明确告知用户本机硬件不适合本地跑开源生图模型，不要用 CPU 硬扛。
  - 按预算和使用习惯推荐远程算力：
    - 免费体验：Google Colab（免费 T4，配合 Google Drive 存模型）、Kaggle（每周约 30 小时 T4）、百度飞桨 AI Studio、腾讯 Cloud Studio。
    - 付费租卡：AutoDL（国内 4090/A100 方便）、RunPod、Vast.ai。
    - 不想折腾环境：RunningHub、LiblibAI、RunComfy、ThinkDiffusion（或直接用 NovelAI）。
  - 如果用户提供了云端环境（如 Colab 或 SSH 服务器），先向用户确认以下第 3 项清单后再执行后续步骤。

- **【情况 B：可以本地部署】** 有 NVIDIA 独显（`≥ 6GB`）且空间充足，按实测显存与内存选择最适配的模型组合（禁止不看硬件直接下满血 BF16）：
  - **6GB – 8GB 显存**（且内存 `≤ 16GB` 或旧架构不支持原生 FP4）：
    - 优先推荐轻量化二次元底模 **Anima**（出图稳、速度快）。
    - 若用户指定要试 **Krea 2**，先说明速度会偏慢，再选 `krea2_turbo_nvfp4`（或 GGUF 低量化版）+ `qwen3vl_4b_fp8_scaled` + `qwen_image_vae.safetensors`。
  - **8GB – 16GB 显存**（如 RTX 5060 8G / 3060 12G / 4070 / 4060 Ti 16G / T4，内存充足）：
    - 推荐 **Krea 2** 轻量组合：`krea2_turbo_nvfp4.safetensors` + `qwen3vl_4b_fp8_scaled.safetensors` + `qwen_image_vae.safetensors`（也可以按用户喜好选 **Anima** 或量化版 **MOSS-Image**）。
  - **20GB – 24GB 显存**（如 RTX 3090 / 4090 / Colab L4）：
    - 推荐 **Krea 2** 主力组合：`krea2_turbo_fp8_scaled.safetensors` + `qwen3vl_4b_bf16.safetensors`（或 `fp8_scaled`）+ `qwen_image_vae.safetensors`。
  - **32GB+ 显存**（如 RTX 5090 / L40S / A100）：
    - 推荐满血 **Krea 2**：`krea2_turbo_bf16.safetensors` + `qwen3vl_4b_bf16.safetensors` + `qwen_image_vae.safetensors`。

## 3. 动手前必须先询问用户确认以下三项
在正式执行安装、下载或生图之前，向用户清晰汇报检测结果并逐项征求同意：
- **是否安装 ComfyUI**：说明是复用已有目录还是新建安装（含安装路径及 Python/PyTorch 环境大约占用 3–5 GB）。
- **是否下载适配底模（明确标注每个文件的实际/预估大小与总下载体积）**：先查询仓库文件大小或给出准确预估（例如：Krea 2 满血 BF16 + Qwen3-VL 4B BF16 + VAE 总计约 35 GB；FP8 组合约 20–25 GB；NVFP4 + FP8 组合约 12–16 GB；Anima 轻量组合约 5–8 GB），并说明目标磁盘剩余空间是否充足。
- **是否顺带跑一张测试图（明确给出预计耗时）**：根据当前网速与显卡档位告知大致耗时（安装与下载视网速而定，单张测试图生成时间约：4090/L4/A100 约 10–30 秒，8GB–16GB 量化卡约 30–120 秒）。

等待用户明确回复同意后再继续执行；若用户只勾选其中部分步骤（例如只装 ComfyUI 不下模型，或只下模型不跑图），严格按用户选择执行。

## 4. 搭建 ComfyUI 环境（优先命令行可控安装）
- 若已有支持原生 Krea 2 节点的 ComfyUI 则直接复用；否则在用户指定目录克隆官方 ComfyUI 仓库（GitHub: `comfyanonymous/ComfyUI`），创建独立 Python 虚拟环境，安装匹配本机 CUDA 版本的 PyTorch 与 `requirements.txt`（不要停留在让用户手动点图形安装包的阶段）。
- 若在远程 Colab / 云服务器部署，将 `models/` 与 `output/` 软链到 Google Drive 或持久数据盘。

## 5. 下载适配模型并校验完整性
- 按标准目录落盘：
  - 底模 → `models/diffusion_models/`（一体化底模放 `models/checkpoints/`）
  - 文本编码器 → `models/text_encoders/`
  - VAE → `models/vae/`
- 下载源优先 Hugging Face（如 `Comfy-Org/Krea-2`、`Comfy-Org/Qwen3-VL`、`circlestone-labs/Anima`）；若超时或连不上，自动切换 ModelScope 魔搭镜像（`modelscope.cn` 上的 `Comfy-Org/Krea-2`、`Comfy-Org/Qwen3-VL`），支持断点续传。
- 必须校验：下载后检查每个 `.safetensors` 文件大小（需 `> 100MB` 且文件头非 HTML），防止误下网页空壳文件导致加载崩溃。

## 6. 后台启动 ComfyUI 并通过 API 自检
- 在后台启动 `python main.py --listen 127.0.0.1 --port 8188`，将日志输出到 `comfyui.log`（8GB–16GB 显存视情况可加 `--reserve-vram 1.5` 防爆显存）。
- 轮询本机 `127.0.0.1:8188` 的 `/system_stats` 确认服务启动成功，再请求 `/object_info/UNETLoader`、`/object_info/CLIPLoader`、`/object_info/VAELoader`，核实已下载的模型文件名均已被 ComfyUI 正确识别（若跑 Krea 2，确认 `CLIPLoader` 支持 `type="krea2"`）。

## 7. 自动生成工作流并真正跑出第一张测试图（若用户已同意）
- 组装一份纯原生（零第三方插件）的 API 格式工作流 JSON，直接调用本机 `127.0.0.1:8188` 的 `POST /prompt` 提交生图任务：
  - 若部署 **Krea 2 Turbo**：
    - 节点链路：`UNETLoader` + `CLIPLoader(type="krea2")` + `VAELoader(qwen_image_vae)` → 正向 `CLIPTextEncode`（写一段清晰的自然语言英文测试提示词，如夕阳雨中撑透明伞的猫耳少女） + 负向 `ConditioningZeroOut` → `EmptySD3LatentImage`（`1024×1024`，32 的倍数）→ `KSampler(steps=10, cfg=1.0, sampler_name="euler", scheduler="simple", denoise=1.0)` → `VAEDecodeTiled`（防小显存 OOM）→ `SaveImage`。
  - 若部署 **Anima** 或 **MOSS-Image**：按对应模型的官方原生节点、采样步数和 CFG 组装 API 工作流。
- 持续轮询 `GET /history/{prompt_id}` 直到出图完成。
- 自动排障：如果出现 OOM、节点参数错误或依赖缺失，主动读取 `comfyui.log` 或 `execution_error` 修复（如显存不足则先降分辨率至 `768×768`、确保使用 `VAEDecodeTiled` 或换低一档量化模型），重新提交直到成功出图。
- 同时将对应的 UI 工作流保存到 `user/default/workflows/`，方便用户之后在网页里继续改。

## 8. 验收成图并交付
- 确认 `output/` 目录下已生成完整的非空 PNG 图片，将成图直接展示给用户（或给出本地路径）。
- 附上可点击的 ComfyUI WebUI 地址（本地为 `127.0.0.1:8188`，云端提供代理或公网链接），并提醒用户：网页打开后可按 `R` 刷新模型列表，在左侧 Workflows 里就能看到刚跑通的工作流；如果是付费云端 GPU，用完记得停机释放。
