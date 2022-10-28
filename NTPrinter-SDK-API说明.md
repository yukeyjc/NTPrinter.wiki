### 1. 注册SDK

```
/// 初始化SDK
- (void)initWithAppIDWithAppID:(NSString * _Nonnull)appID appSecret:(NSString * _Nonnull)appSecret completion:(void (^ _Nonnull)(NTError * _Nullable))completion;

```

| 参数      | 描述 | 
| :---        |    :---   | 
| appID      | 分配的AppID       | 
| appSecret   | 分配的密钥        | 
| completion   | 注册回调       | 

**示例**
```
    [[NTPrinter shared] initWithAppIDWithAppID:@"UnderArmour" appSecret:@"e5v42yzolq" completion:^(NTError * _Nullable error) {
        if (error == nil) {
            NSLog(@"初始化SDK成功");
        }
    }];  
```

### 2. 连接打印机

```
- (void)connectNTPrinterWithIp:(NSString * _Nonnull)ip port:(int32_t)port completion:(void (^ _Nonnull)(enum NTPrinterConnectState))completion;
```

| 参数      | 描述 | 
| :---        |    :---   | 
| ip      | IP地址      | 
| port   | 端口        | 
| completion   | 连接状态回调       | 

**示例**

```
[[NTPrinter shared] connectNTPrinterWithIp:@"192.168.3.222" port:9100 completion:^(enum NTPrinterConnectState state) {
        self.ntState = state;
        switch (state) {
            case NTPrinterConnectStateNotFound:
                self.printerState.text = @"打印机连接状态: NTPrinterConnectStateNotFound";
                break;
            case NTPrinterConnectStateDisconnect:
                self.printerState.text = @"打印机连接状态: NTPrinterConnectStateDisconnect";
                break;
            case NTPrinterConnectStateConnecting:
                self.printerState.text = @"打印机连接状态: NTPrinterConnectStateConnecting";
                break;
            case NTPrinterConnectStateConnected:
                self.printerState.text = @"打印机连接状态: NTPrinterConnectStateConnected";
                break;
            case NTPrinterConnectStateTimeOut:
                self.printerState.text = @"打印机连接状态: NTPrinterConnectStateTimeOut";
                break;
            case NTPrinterConnectStateFailt:
                self.printerState.text = @"打印机连接状态: NTPrinterConnectStateFailt";
                break;
            default:
                break;
        }
    }];
```

### 3. 打印标签

```
- (void)printTemplateWithName:(NSString * _Nonnull)name templateData:(NSDictionary<NSString *, id> * _Nonnull)templateData completion:(void (^ _Nonnull)(NTError * _Nullable))completion;
```

| 参数      | 描述 | 
| :---        |    :---   | 
| name | 模板名称        | 
| templateData | 打印数据   | 
| completion   | 打印回调       | 


**示例**
```
    [[NTPrinter shared] printTemplateWithName:@"GPC08180_T1"  templateData:data completion:^(NTError * _Nullable  error) {
        if (error == nil) {
            NSLog(@"发送打印指令成功");
        }
    }]; 
```