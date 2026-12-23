### 课程统一平台接入

- 方法 ID：taintedpixels
- 方法配置：[taintedpixels.json](public/methods/taintedpixels.json)
- HTTP 适配器：[taintedpixels_api.py](adapters/taintedpixels_api.py)
- 本地接口：http://127.0.0.1:8010/process
- 样例输入：[input.mp4](public/samples/taintedpixels/input.mp4)
- 样例输出：[output.mp4](public/samples/taintedpixels/output.mp4)

在已配置算法依赖的 Python 环境中，
将 TP_SOURCE_ROOT 设置为算法源码目录，
将 TP_WORK_ROOT 设置为工作目录。

启动适配器：

```bash
python -m uvicorn adapters.taintedpixels_api:app --host 127.0.0.1 --port 8010
```

另开终端启动前端：

```bash
npm install
npm run dev
```

已完成本地视频处理与结果导出验证。
npm test 六项测试全部通过，npm run build 成功。
当前课程平台适配器仅支持本地访问，尚未部署公网接口。
样例为 MuseTalk 生成视频的保护处理演示，
不代表已证明下游检测效果的稳定提升。