https://developer.android.com/topic/performance/vitals/anr?hl=zh-cn

## 一、出现以下任何情况时，系统都会针对您的应用触发 ANR：

### 1、输入调度超时

如果您的应用在 5 秒内未响应输入事件（例如按键或屏幕触摸）。

### 2、执行服务

如果应用声明的服务无法在几秒内完成 Service.onCreate() 和 Service.onStartCommand()/Service.onBind() 执行。

### 3、未调用 Service.startForeground()

如果您的应用使用 Context.startForegroundService() 在前台启动新服务，但该服务在 5 秒内未调用 startForeground()。

### 4、intent 广播

如果 [BroadcastReceiver](https://developer.android.com/reference/android/content/BroadcastReceiver?hl=zh-cn) 在设定的一段时间内没有执行完毕。如果应用有任何前台 activity，此超时期限为 5 秒。

## 二、指标

### 1、ANR 发生率

遇到任何类型的 ANR 的日活跃用户数所占的百分比。

### 2、用户感知的 ANR 发生率

遇到过至少 1 次用户感知的 ANR 的日活跃用户数所占的百分比。目前，我们仅将 Input dispatching timed out 类型的 ANR 视为用户感知。

### 3、多次 ANR 发生率

遇到过至少 2 次 ANR 的日活跃用户数所占百分比。

## 三、阈值

### 1、整体不良行为阈值

在所有设备型号上，至少有 0.47% 的日活跃用户遇到用户感知的 ANR。

### 2、单一设备不良行为阈值

在单个设备型号上，至少有 8% 的日活跃用户遇到用户感知的 ANR。

## 四、诊断

诊断 ANR 时需要考虑以下几种常见模式：

### 1、应用在主线程上非常缓慢地执行涉及 I/O 的操作。

### 2、应用在主线程上进行长时间的计算。

### 3、主线程在对另一个进程进行同步 binder 调用，而后者需要很长时间才能返回。

### 4、主线程处于阻塞状态，为发生在另一个线程上的长操作等待同步的块。

### 5、主线程在进程中或通过 binder 调用与另一个线程之间发生死锁。主线程不只是在等待长操作执行完毕，而且处于死锁状态。如需了解详情，请参阅维基百科上的[死锁](https://en.wikipedia.org/wiki/Deadlock)。
