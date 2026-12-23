---
title: 拆解 LEAN CLI（三）原生进程与 Docker 的分岔口
date: 2026-12-23T04:04:00Z
---

回测能在本机前台跑起来，追加一个 `--detach`，却收到要求显式指定镜像的错误。为了理解这个行为，先看回测命令做决定的顺序。它先选执行方式。只有进入 Docker 路径，才轮到项目和用户配置里的镜像名发挥作用。

## 第一次选择发生在查找镜像之前

`NativeRunner.resolve` 读出 `lean-root`。如果用户显式给了 `--image`，或者没有设置根目录，它返回 `None`。调用方随后执行 `container.manage_docker_image`。其余情况走原生分支，这时 `--detach`、`--update` 和非空的 `--extra-docker-config` 都会触发参数错误。[NativeRunner.resolve](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/components/native_runner.py#L13)

[![回测显式指定镜像或未设置 lean-root 时进入 Docker，其余情况走原生执行，原生分支拒绝 Docker 专属选项。](/lean-cli/runners.svg)](/lean-cli/runners.svg)

举个容易误判的例子。用户配置里同时写着 `lean-root` 和 `engine-image`，项目自己也有 `engine-image`。执行 `lean backtest Harbor`，两个镜像名都派不上用场。加上 `--image lean-local:dev` 后，命令行镜像又取得最高优先级。项目镜像能生效的一种情况，是用户没有设置 `lean-root`，也省略了 `--image`。

进入 Docker 路径后，回测按命令行、项目、用户、内置默认的顺序取第一个可用的镜像。研究命令对应的键是 `research-image`。[镜像选择](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/container.py#L100) · [默认值](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/constants.py)

## 用同一个输入跑两遍

从第一篇建好的工作区开始。主机已构建原生运行时。要执行第二次回测，还需要 Docker 服务以及本机构建的两张镜像。在这个布局下，`lean build` 调用的是引擎仓库的 `Local/build.sh --images`。[构建命令](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/commands/build.py#L95)

```bash
lean backtest Harbor --output Harbor/backtests/native \
  --parameter weight 0.50 --parameter label twins

lean build
lean backtest Harbor --image lean-local:dev \
  --output Harbor/backtests/docker \
  --parameter weight 0.50 --parameter label twins

grep FIRST Harbor/backtests/{native,docker}/log.txt
```

先对照两条 `FIRST` 的行情时间、收盘价和参数，再去看成交。若第一根线已经不同，先核查数据和策略输入。若它们一致，才有意义追问组合状态、交易费用或运行时版本是否有差异。两个输出目录会各自分配 ID，直接比较整份结果 JSON 会引入许多无关的变化。

## 一份字典如何变成主机进程

原生执行分三段。第一段由构造函数校验 `Launcher/bin/Release/QuantConnect.Lean.Launcher.dll` 和 `Local/.venv/bin/python`。这两条路径都相对于 `lean-root`。填错根目录会立即报错，命令停在创建执行器这一步。

第二段是 `_prepare`。以示例工作区的绝对路径 `/lab/work` 为例，准备好之后，引擎看到的关键字段如下。

```json
{
  "algorithm-location": "/lab/work/Harbor/main.py",
  "data-folder": "/lab/work/data",
  "object-store-root": "/lab/work/storage",
  "results-destination-folder": "/lab/work/Harbor/backtests/native"
}
```

`composer-dll-directory` 另指向引擎的 Release 目录，供组件加载使用。CLI 将项目源文件复制到输出的 `code/`，同时把运行入口设为原项目的 `main.py`。在进程启动前后编辑源文件，有可能让快照和实际加载内容发生偏差。[准备路径和源码](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/components/native_runner.py#L63)

第三段由 `run` 负责。CLI 将完整配置写进本次专用的临时目录，设置子进程环境，再以前台方式调用 `dotnet`。下面用 shell 变量表示进程收到的路径。

```bash
dotnet "$launcher" --config "$workdir/config.json"
```

`_env` 从 `PATH` 查找 `dotnet`，从引擎解释器的真实路径推导 `lib/libpython3.12.so`，再把引擎二进制目录和虚拟环境的 `site-packages` 放进 `PYTHONPATH`。它还设了 `PYTHONNOUSERSITE=1`。如果策略只能在自己的交互式 Python 里导入某个包，先用 `../Lean/Local/.venv/bin/python` 再试一次。Linux 的共享库路径也解释了为什么要核对运行平台。[环境变量](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/components/native_runner.py#L31)

`subprocess.run` 使用 `check=True`。进程异常退出会把错误交还给 CLI。退出上下文时删除临时目录，输出目录里的元数据和结果保留下来。这种安排让两次回测可以各自持有一份完整配置。数据、库和对象存储依然共享。

## 同一组路径放进容器

Docker 侧由 `LeanRunner.run_lean` 组织参数，`DockerManager.run_image` 同 Docker 服务交互。两者之间传递的 `run_options` 包含卷、挂载、命令、端口以及是否后台运行。读这段源码时可以把每个路径都写成「主机目录 → 容器视角」。[组装参数](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/components/docker/lean_runner.py#L63) · [DockerManager](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/components/docker/docker_manager.py)

```text
work/Harbor/                   →  /LeanCLI/
work/data/                     →  /Lean/Data/
work/storage/                  →  /Storage/
work/Harbor/backtests/docker/  →  /Results/
```

以 Python 回测为例，初步合成时的 `/LeanCLI/main.py` 现在可以直接使用。临时引擎配置被挂到启动目录里的 `config.json`，最后一条命令是 `exec dotnet QuantConnect.Lean.Launcher.dll`。结果写进 `/Results`，主机在选定的输出目录看到它。[挂载关系](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/components/docker/lean_runner.py#L335)

`--detach` 让命令在容器启动后返回。此时 CLI 把 `delete_temporary_directories_when_done` 设为假，保留容器仍在挂载的文件。终端刚刚确认的是启动成功。要确认实验完成，可以等进程退出，再查结果和日志。

## 选了 Docker，谁编译 C#

配套的 `lean-local:dev` 只带 .NET 运行时。用下面这个最小项目，就能把编译与执行的位置分开观察。

```bash
lean project-create HarborCs --language csharp
lean backtest HarborCs --release --image lean-local:dev
ls HarborCs/bin/Release/*.dll
```

`LeanRunner` 识别到本地镜像和 `.cs` 入口，会再次调用 `NativeRunner.resolve(container, None)` 取得主机编译能力。`compile_csharp` 找到项目文件，运行 `dotnet build`，经 `CustomAfterMicrosoftCommonTargets` 引入 `Local/Algorithm.targets`，再检查预期 DLL 是否存在。容器从 `/LeanCLI/bin/Release/` 读取这个产物。省略 `--release`，策略改用 Debug 构建，引擎本身的构建目录保持原样。[C# 分支](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/components/docker/lean_runner.py#L229)

还有一个独立的判断。`DockerImage.local_runtime` 根据仓库名识别 `lean-local` 和 `lean-local-research`。缺少对应镜像，或者对它使用 `--update`，都会提示在本机构建。需要更新就重新执行 `lean build`。若要使用 CLI 的调试集成，还要选择包含相应调试服务的镜像。[镜像模型](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/lean/models/docker.py) · [原生与镜像分支的测试](https://github.com/Praying/lean-cli/blob/365405997a2ceb08a71382265beba6a85a9f78e9/tests/commands/test_native_runtime.py)

[系列与示例](/posts/lean-cli-01-workspace/) · [下一篇，行情、共享库与对象存储](/posts/lean-cli-04-data/)
