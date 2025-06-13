
# python命令行参数设置-store_true

```python
    parser.add_argument(
        "--pretty", action="store_true", help="格式化输出JSON（默认为压缩模式）"
    )
```

在 Python 的 `argparse` 模块中，`action="store_true"` 是指定命令行参数行为的一种方式。具体来说：

1. 当使用 `action="store_true"` 时，如果命令行中包含了这个参数，则其值会被设置为 `True`；如果命令行中没有包含这个参数，则其值默认为 `False`。
2. 这种参数不需要额外的值，只要参数名出现在命令行中就会被设置为 `True`。

比如在您的脚本中：

```python
parser.add_argument("--pretty", action="store_true", help="格式化输出JSON（默认为压缩模式）")
```

这意味着：

- 如果您运行命令时指定了 `--pretty` 选项：`python tools/dump/union.py --dump_dir ... --output ... --pretty`，则 `args.pretty` 的值为 `True`
- 如果运行命令时没有包含 `--pretty` 选项，则 `args.pretty` 的值为 `False`

==这种参数很适合用作开关(flag)==，不需要指定具体的值，只需要通过是否出现在命令行中来表示是否启用某个功能。
