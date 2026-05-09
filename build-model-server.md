# build-model-server

为当前深度学习模型仓库构建 HTTP 推理服务。

## 执行步骤

### 第一步：理解现有代码

阅读以下文件，重点理解：
1. **入口脚本**（`main.py` 或类似文件）：找到推理入口函数（如 `test_custom`、`inference`、`predict`）
2. **模型定义**（`model.py` 或 `models/`）：找到顶层模型类名和 `forward` 输入/输出格式
3. **数据集类**（`data.py` 或 `dataset.py`）：找到推理时使用的 Dataset 类（通常是 `Custom_Dataset` 或类似），理解它读取数据的目录结构
4. **配置文件**（`.cfg`、`.yaml`、`.json` 等）：找到 `custom_path`（输入路径）和 `save_dir`（输出路径）对应的字段名
5. **训练/推理类**（`train.py`、`trainer.py` 等）：找到推理循环，理解 `model(input)` 的返回值结构（如 `result["output"]`）

### 第二步：编写 `server.py`

按以下架构编写，**不修改任何已有代码**：

```
架构：
  启动时：load_model() → 模型常驻内存，只加载一次
  请求时：
    1. 接收上传的帧/图像文件
    2. 保存到 tempfile.mkdtemp() 临时目录
    3. copy.copy(config)，仅覆盖输入/输出路径字段
    4. 构建已有 Dataset 类 + DataLoader（直接复用，不重写）
    5. with _infer_lock: 推理循环（复用已有推理逻辑）
    6. 收集输出文件，打包 ZIP 返回
    7. finally: 清理临时目录
```

**必须包含的接口：**
- `GET /health`：返回服务状态、model_loaded、device、关键配置参数
- `POST /infer`（或与任务相关的名称，如 `/superres`、`/detect`、`/segment`）：
  - 接受 `List[UploadFile]`（multipart/form-data）
  - 返回 ZIP（多输出）或单张图像（单输出）
  - 至少校验：文件为空、文件无法解码、帧数不足

**必须包含的机制：**
- `threading.Lock()` 推理锁，防止并发 OOM
- `sys.executable` 替代硬编码 `python`（如有子命令调用）
- `try/finally` 保证临时文件清理
- `copy.copy(config)` 按请求覆盖路径，不污染全局 config

**启动方式：**
```bash
python server.py --config_path <config> --host 0.0.0.0 --port 8000 --device auto
```

### 第三步：编写 `test_server.py`

**测试策略**：mock 模型层，真实走通文件 I/O 和 Dataset 路径。

需要实现：
- `FakeModel`：可调用对象，`__call__` 接收与真实模型相同形状的输入，返回正确形状的随机张量
- `FakeConfig`：包含 Dataset 类和推理循环所需的全部字段（`num_seq`、`nThreads`、`scale` 等）
- 在 `setUpClass` 中直接设置 `app_state["model"] = FakeModel()`，跳过真实权重加载

**必须覆盖的测试用例：**

| 分类 | 用例 |
|------|------|
| /health | 返回 200、model_loaded=True/False、关键字段存在 |
| 正常推理 | 200 响应、ZIP content-type、输出文件数量正确、PNG 可解码、尺寸符合 scale 倍数 |
| 边界 | 最少有效帧数、帧数不足返回 400 |
| 异常 | 空文件 400、非图像数据 400、部分帧无效 400、无 model 返回 503 |
| 副作用 | 请求后临时目录已清理 |

运行方式：`python test_server.py`，所有用例须通过后再结束。

### 第四步：补全 `requirements.txt`

在已有依赖基础上追加：
```
fastapi>=0.100.0
uvicorn[standard]>=0.22.0
python-multipart>=0.0.6
httpx>=0.24.0
```

### 第五步：验证

运行 `python test_server.py`，确认全部通过后输出测试摘要。

---

## 注意事项

- **不修改** `main.py`、`model.py`、`data.py` 等已有文件
- 推理逻辑直接复用已有 Dataset 类和推理循环，不重写
- 如果模型输出是单张图像（非序列），直接返回 PNG；如果是多张，返回 ZIP
- 如果项目没有 `Custom_Dataset`，找到最接近的推理用 Dataset 类
- 如果配置系统不是 configparser，用 `copy.copy` 或等价方式覆盖路径字段
- `nThreads=0` 用于测试中的 DataLoader，避免多进程带来的不稳定
