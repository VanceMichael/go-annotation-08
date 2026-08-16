# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

烈度估算的结果明显偏高，震中附近直接顶到了 12 度，跟实际震感完全对不上。

```
$ ./quakectl intensity at --distance 0
{
  "event_id": "EQ-2026-0815-BANDA",
  "magnitude": 7.7,
  "depth_km": 62,
  "epicentral_distance_km": 0,
  "hypocentral_distance_km": 0,
  "intensity": 12
}
```

这次班达海事件震源深度 62 公里，属于中源，震中正上方的地震动不该达到最高烈度。而且我发现一个更奇怪的现象：同样的震中距，把震源深度从 10 公里改到 250 公里，算出来的烈度一点都不变，深度这个参数好像完全没参与计算。

按 README 的模型说明，烈度衰减用的是震源距而不是震中距，震源距要由震中距和震源深度共同决定。台站报表里的震源距也跟着不对，比震中距还小。

帮我修一下，让深度真正参与进来。已有测试跑一遍不要有回归。

## 含 Bug 版本

- 仓库：VanceMichael/go-annotation-08
- 仓库地址：https://github.com/VanceMichael/go-annotation-08.git
- parent SHA：6754aba9312d07d158c6286b1f9c12b09005e912

## 复现步骤

```bash
git clone -- https://github.com/VanceMichael/go-annotation-08.git bug-repro
cd bug-repro
git checkout --detach 6754aba9312d07d158c6286b1f9c12b09005e912
go test ./internal/seismic/ ./internal/report/ -run "TestHypocentralDistanceUsesDepth|TestHypocentralDistanceNeverBelowDepth|TestDeepEventEpicenterIntensityBounded|TestDepthReducesIntensityAtSameEpicentralDistance|TestStationsHypocentralNotBelowDepth" -count=1
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/seismic/ ./internal/report/ -run "TestHypocentralDistanceUsesDepth|TestHypocentralDistanceNeverBelowDepth|TestDeepEventEpicenterIntensityBounded|TestDepthReducesIntensityAtSameEpicentralDistance|TestStationsHypocentralNotBelowDepth" -count=1
--- FAIL: TestHypocentralDistanceUsesDepth (0.00s)
    intensity_test.go:42: HypocentralDistanceKM(0.0, 120.0) = 0.000000, 期望 120.000000
    intensity_test.go:42: HypocentralDistanceKM(30.0, 40.0) = 30.000000, 期望 50.000000
    intensity_test.go:42: HypocentralDistanceKM(90.0, 120.0) = 90.000000, 期望 150.000000
--- FAIL: TestHypocentralDistanceNeverBelowDepth (0.00s)
    intensity_test.go:53: 震中距 0.0 深度 5.0 时震源距 = 0.0000, 不应小于深度
--- FAIL: TestDeepEventEpicenterIntensityBounded (0.00s)
    intensity_test.go:68: 深源事件(M7.7, 深 120km)震中烈度 = 8.859, 期望低于 8.0
--- FAIL: TestDepthReducesIntensityAtSameEpicentralDistance (0.00s)
    intensity_test.go:87: 深度 35km 时烈度 = 7.2116, 应低于更浅时的 7.2116
FAIL
FAIL	quakeops/internal/seismic	0.030s
ok  	quakeops/internal/report	0.031s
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
$ go test ./internal/seismic/ ./internal/report/ -run "TestHypocentralDistanceUsesDepth|TestHypocentralDistanceNeverBelowDepth|TestDeepEventEpicenterIntensityBounded|TestDepthReducesIntensityAtSameEpicentralDistance|TestStationsHypocentralNotBelowDepth" -count=1
--- FAIL: TestHypocentralDistanceUsesDepth (0.00s)
    intensity_test.go:42: HypocentralDistanceKM(0.0, 120.0) = 0.000000, 期望 120.000000
    intensity_test.go:42: HypocentralDistanceKM(30.0, 40.0) = 30.000000, 期望 50.000000
    intensity_test.go:42: HypocentralDistanceKM(90.0, 120.0) = 90.000000, 期望 150.000000
--- FAIL: TestHypocentralDistanceNeverBelowDepth (0.00s)
    intensity_test.go:53: 震中距 0.0 深度 5.0 时震源距 = 0.0000, 不应小于深度
--- FAIL: TestDeepEventEpicenterIntensityBounded (0.00s)
    intensity_test.go:68: 深源事件(M7.7, 深 120km)震中烈度 = 8.859, 期望低于 8.0
--- FAIL: TestDepthReducesIntensityAtSameEpicentralDistance (0.00s)
    intensity_test.go:87: 深度 35km 时烈度 = 7.2116, 应低于更浅时的 7.2116
FAIL
FAIL	quakeops/internal/seismic	0.002s
ok  	quakeops/internal/report	0.002s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

定向测试与全量回归在 linux/amd64、linux/arm64 双架构下均通过。
震中正上方的震源距等于震源深度；任何情况下震源距不小于震源深度、也不小于震中距。
同一震中距下，震源越深烈度越低；浅源近场烈度高于同震中距的深源。
烈度圈半径与烈度估算保持互为反解；烈度仍裁剪在 [1, 12] 区间内。
