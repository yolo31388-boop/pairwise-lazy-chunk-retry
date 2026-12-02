# pairwise-lazy-chunk-retry

## 领域

应用开发

## 主题

路由分块失败重试

## 说明

失败按版本探测、重试按缓存旁路、请求按并发合并。

## 目录

- `fullstack/__init__.py`
- `fullstack/chunkretry.py`：15 个待实现函数，当前全部抛出 `NotImplementedError`
- `tests/test_chunkretry.py`：15 个参数化用例
- `conftest.py`：把仓库根目录加入 `sys.path`

## 运行

```bash
python -m pytest -q
```

初始状态：15 个用例全部失败。
