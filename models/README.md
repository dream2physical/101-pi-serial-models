# models/ — 基座权重软链目录

本目录存放指向 ModelScope 缓存（`~/.cache/modelscope/models/`）的**软链**，
训练/评测脚本（`scripts/`）通过 `models/<名称>` 加载基座权重。

- 软链目标为缓存内的 `snapshots/master/`（直接含 `model.safetensors`、`config.json`）
- 软链为绝对路径、仅本机有效，不入 git；换机器后按下方命令重建
- 仓库只跟踪本 README 作为索引

## 索引

| 软链名 | ModelScope 仓库 | 用途 | 引用脚本 |
|---|---|---|---|
| `pi0_base` | `lerobot/pi0_base` | π₀ 通用基座（14GB F32） | 22_train_pi0.sh、23_train_pi0_full.sh |
| `pi0_libero_base` | `lerobot/pi0_libero_base` | π₀ LIBERO 预训练版 | 预留 |
| `pi05_base` | `lerobot/pi05_base` | π₀.₅ 通用基座（链路验证用） | 24_train_pi05_libero.sh（BASE_MODEL=pi05_base） |
| `pi05_libero_base` | `lerobot/pi05_libero_base` | π₀.₅ LIBERO 预训练基座（benchmark 路线默认） | 24_train_pi05_libero.sh（默认） |

> ACT 权重（act_aloha_cube 等）为本地训练产物，位于 `outputs/`，不进本目录。
> 官方预训练 ACT（`act_aloha_sim_transfer_cube_human`，约 200MB）由
> `PRETRAINED=true bash scripts/11_download_act_assets.sh` 下载为**真实目录**落在本目录，
> 供 `31_eval_act.sh` 直接评估对比，不入 git。

## 重建软链

```bash
mkdir -p models
ln -sfn ~/.cache/modelscope/models/lerobot--pi0_base/snapshots/master          models/pi0_base
ln -sfn ~/.cache/modelscope/models/lerobot--pi0_libero_base/snapshots/master   models/pi0_libero_base
ln -sfn ~/.cache/modelscope/models/lerobot--pi05_base/snapshots/master         models/pi05_base
ln -sfn ~/.cache/modelscope/models/lerobot--pi05_libero_base/snapshots/master  models/pi05_libero_base
```

## 下载模型（如缓存不存在）

国内环境优先用 ModelScope（需 `pip install modelscope`）：

```python
from modelscope import snapshot_download

for repo in ["lerobot/pi0_base", "lerobot/pi0_libero_base",
             "lerobot/pi05_base", "lerobot/pi05_libero_base"]:
    snapshot_download(repo)
```

默认缓存到 `~/.cache/modelscope/models/`，之后执行上面的重建命令即可。
