### 1. 注册SDK

```
/// 初始化SDK
- (void)initWithAppID:(NSString * _Nonnull)appID appSecret:(NSString * _Nonnull)appSecret completion:(void (^ _Nonnull)(NTError * _Nullable))completion;

```

| 参数      | 描述 | 
| :---        |    :---   | 
| appID      | 分配的AppID       | 
| appSecret   | 分配的密钥        | 
| completion   | 注册回调       | 

**示例**
```
[printerManager initWithAppID:@"test" appSecret:@"AX89123jksd#111" completion:^(NTError *error) {
    if (error) {
       NSLog(@"注册失败: %@(%ld)", error.message, error.type);
    } else {
       NSLog(@"注册成功");
    }
}];    
```

### 2. 建立打印机连接

```
- (BOOL)connectPrinter:(NTPrinter * _Nonnull)printer completion:(void (^ _Nonnull)(NTError * _Nullable))completion;
```

**示例**
```
NTPrinter *printer = [[NTPrinter alloc] initWithHost:@"192.168.123.100" port:9100 mode:PrinterModel_GPC80180];
[printerManager connectPrinter:printer completion:^(NTError *error) {
    if (error) {
       NSLog(@"连接打印机失败: %@(%ld)", error.message, error.type);
    } else {
       NSLog(@"连接打印机成功");
    }
}];    
```

### 3. 断开打印机连接

```
- (void)disconnectPrinter;
```

### 4. 打印机连接状态

```
- (BOOL)isPrinterConnected
```