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

### 2. 打印标签

```
- (void)printTemplateWithIp:(NSString * _Nonnull)ip port:(NSInteger)port mode:(enum NTPrinterTemplateMode)mode userDatas:(NSArray<NSDictionary<NSString *, id> *> * _Nonnull)userDatas completion:(void (^ _Nonnull)(NTError * _Nullable))completion;
```

| 参数      | 描述 | 
| :---        |    :---   | 
| ip |  打印机IP | 
| port | 打印机端口   | 
| mode | 模板类型  NTPrinterTemplateMode   | 
| userDatas| 打印数据  | 


**示例**
```
    [[NTPrinter shared] printTemplateWithIp:@"192.168.3.222" port:9100 mode:NTPrinterTemplateModeGPC08180_T2 userDatas:@[data] completion:^(NTError * _Nullable  error) {
        if (error == nil) {
            NSLog(@"打印指令成功");
        }else {
            NSLog(error.message);
        }
    }];
```

**NTPrinterTemplateMode说明**
```
typedef SWIFT_ENUM(NSInteger, NTPrinterTemplateMode, closed) {
  NTPrinterTemplateModeGPC08180_T1 = 1,  //日结
  NTPrinterTemplateModeGPC08180_T2 = 2,  //小票
  NTPrinterTemplateModeGKP888_T1 = 3,    //面单
};
```