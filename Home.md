# 一、app崩溃

https://developer.android.com/topic/performance/vitals/crash?hl=zh-cn

## 1、崩溃率指标

### （1）崩溃率

   在日活跃用户数中，遇到任何类型崩溃的用户所占的百分比。

### （2）用户感知的崩溃率

    在日活跃用户数中，在活跃使用应用期间遇到过至少 1 次崩溃（用户感知的崩溃）的用户所占的百分比。如果应用显示任何 activity 或执行任何[前台服务](https://developer.android.com/guide/components/foreground-services?hl=zh-cn)，即被视为处于活跃使用状态。

### （3）多次崩溃率

  在日活跃用户数中，遇到过至少 2 次崩溃的用户所占的百分比。


## 2、 Play 针对此指标定义了两个不良行为阈值：

### （1）整体不良行为阈值

  在所有设备型号上，至少有 1.09% 的每日活跃用户遇到用户感知的崩溃。

### （2）单一设备不良行为阈值

   在单个设备型号上，至少有 8% 的日活跃用户遇到用户感知的崩溃。

## 3、崩溃问题解决

### （1）OutOfMemoryError

     可以创建一个内存容量较低的模拟器用来测试

### （2）网络异常

       a、飞行模式

       b、AVD 管理器上的 Speed 和 Latency 设置，也可以启动带有 -netdelay 和 -netspeed 标志的模拟器，如以下命令行示例中所示：

       emulator -avd [your-avd-image] -netdelay 20000 -netspeed gsm

     （3）空指针

        使用 [@Nullable](https://developer.android.com/reference/androidx/annotation/Nullable?hl=zh-cn) 和 [@NonNull](https://developer.android.com/reference/androidx/annotation/NonNull?hl=zh-cn) 标注方法的参数

      

