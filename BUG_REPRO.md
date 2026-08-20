# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

一台设备连续上报两个不同固件包的安装结果，设备编号和回调事件号恰好相同，第二份回报被误判为重复而丢弃。请修复回调去重身份，让固件包也参与唯一性判断。处理范围限于必要业务实现，现存回调测试文件不要改；不能跳过第二包场景，也不能弱化两次记录均被接收的校验。

## 含 Bug 版本

- 仓库：vance1028/firmwareguard-03
- 仓库地址：https://github.com/vance1028/firmwareguard-03.git
- parent SHA：27a2c8213386a45eb7ddd31c495f7b80b01dfcc3

## 复现步骤

```bash
git clone -- https://github.com/vance1028/firmwareguard-03.git bug-repro
cd bug-repro
git checkout --detach 27a2c8213386a45eb7ddd31c495f7b80b01dfcc3
go test ./internal/service -run ^TestCallbackIdentityIncludesArtifact$ -count=1
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/service -run ^TestCallbackIdentityIncludesArtifact$ -count=1
--- FAIL: TestCallbackIdentityIncludesArtifact (0.00s)
    firmware_control_contract_test.go:61: second artifact callback new=false err=<nil>
FAIL
FAIL	firmware-rollout-control/internal/service	0.002s
FAIL

```

stderr：

```text
(empty)
```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/service -run ^TestCallbackIdentityIncludesArtifact$ -count=1
--- FAIL: TestCallbackIdentityIncludesArtifact (0.00s)
    firmware_control_contract_test.go:61: second artifact callback new=false err=<nil>
FAIL
FAIL	firmware-rollout-control/internal/service	0.137s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

题面记录的触发条件必须得到其明确要求的业务结果，原异常不再出现：一台设备连续上报两个不同固件包的安装结果，设备编号和回调事件号恰好相同，第二份回报被误判为重复而丢弃。请修复回调去重身份，让固件包也参与唯一性判断。处理范围限于必要业务实现，现存回调测试文件不要改；不能跳过第二包场景，也不能弱化两次记录均被接收的校验，并且这一结果要由 TestCallbackIdentityIncludesArtifact 的原始断言直接证明。该命令在固定 main 上应为 red，在被测模型结果的独立 post_fix 会话中应为 green；相关生产路径继续可用，现有测试内容保持原样。
