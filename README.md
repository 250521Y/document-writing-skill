# 文档编写规范Skill
用于中文及中英混排文档的起草与修订。删除空泛免责声明、自我辩护、机械让步和模糊限定，保留事实、证据与必要边界，统一空行和中英文间距。

## 核心规范
1. 删除不增加信息的免责声明、自我辩护和立场表态。
2. 让步、例外和反面意见只在影响结论、适用范围或理解时保留。
3. 减少模糊限定；有不确定性时，说明具体内容及已知原因。
4. 直接解释事物、机制与依据，减少回应虚构质疑的对比句。
5. 按证据处理不同观点，去掉机械平衡和空泛结尾。
6. 保留证据支持的限制条件，不把推测写成事实。
7. 逐句检查信息价值，删除仅用于避免批评的句子。
8. 清理多余空行和中英文间距，保留格式与语义所需的空白。

完整指令见[SKILL.md](skills/document-writing-standards/SKILL.md)。默认只输出完成后的正文；用户要求对照或审校说明时，按要求交付。

## 安装到Codex
将仓库中的`skills/document-writing-standards`目录复制到`$CODEX_HOME/skills/`。未设置`CODEX_HOME`时，使用`~/.codex/skills/`。

Windows下，默认目标位置为`%USERPROFILE%\.codex\skills\document-writing-standards`。目录中应直接包含`SKILL.md`和`agents/openai.yaml`，不要把整个仓库作为该skill目录复制进去。

安装后，在新的Codex对话中调用`$document-writing-standards`。该skill也允许在相关文档写作任务中自动选用。

## 使用示例
```text
请使用$document-writing-standards修订下面的项目说明，保留所有数据、来源和适用条件，只输出修改后的正文：
……原文……
```

```text
请使用$document-writing-standards，根据下面的材料起草一份产品说明，面向首次使用者：
……材料……
```

### 修订前
```text
当然，这并不意味着我们否认旧流程的价值。新流程在某种意义上可能具有一定程度的效率优势。


在 30 个内部任务的同环境对照测试中，API 的平均响应时间从 500 ms 降至 320 ms。不过，仍需理性看待，不能一概而论。该测试未覆盖高并发场景。
```

### 修订后
```text
在30个内部任务的同环境对照测试中，API的平均响应时间从500 ms降至320 ms。该测试未覆盖高并发场景。
```

示例中的数字为演示材料。更多需要保留不确定性、风险、引用和格式的情形见[修订案例](examples/revisions.md)。

## 文件说明
- `skills/document-writing-standards/SKILL.md`：写作与修订指令。
- `skills/document-writing-standards/agents/openai.yaml`：Codex显示信息与默认提示语。
- `examples/revisions.md`：修改前后对照及边界案例。
- `LICENSE`：MIT开源许可证。

## 参与改进
欢迎通过Issue或Pull Request提交真实写作案例。说明原文、期望修改和需要保留的信息，提交前移除私人信息与未经许可公开的内容。

## 许可证
本项目采用[MIT许可证](LICENSE)。
