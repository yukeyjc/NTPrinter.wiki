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

### 2. 实例化NTPrinter

```
- (nonnull instancetype)initWithHost:(NSString * _Nonnull)host port:(uint16_t)port mode:(enum PrinterModel)mode 
```

| 参数      | 描述 | 
| :---        |    :---   | 
| host      | IP地址      | 
| port   | 端口        | 
| mode   | 打印机型号       | 

**示例**

```
NTPrinter *printer = [[NTPrinter alloc] initWithHost:@"192.168.123.100" port:9100 mode:PrinterModel_GPC80180];   
```

### 3. 建立打印机连接

```
- (BOOL)connectPrinter:(NTPrinter * _Nonnull)printer completion:(void (^ _Nonnull)(NTError * _Nullable))completion;
```

| 参数      | 描述 | 
| :---        |    :---   | 
| printer      | 打印机对象       | 
| completion   | 连接回调       | 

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


### 4. 断开打印机连接

```
- (void)disconnectPrinter;
```

### 5. 打印机连接状态

```
- (BOOL)isPrinterConnected
```

### 6. 实例化NTTemplateData模版数据

```
- (nonnull instancetype)initWithName:(NSString * _Nonnull)name data:(NSDictionary * _Nonnull)data 
```

| 参数      | 描述 | 
| :---        |    :---   | 
| name      | 模版名称     | 
| data   | 打印数据        | 

**示例**

```
NTTemplateData *templateData = [[NTTemplateData alloc] initWithName:@"template_01" data:data];   
```


### 7. 打印标签

```
- (BOOL)printWithTemplateData:(NTPrinter * _Nonnull)data completion:(void (^ _Nonnull)(NTError * _Nullable))completion;
```

**示例**
```
NTTemplateData *templateData = [[NTTemplateData alloc] initWithName:@"template_01" data:data]; 
[printerManager printWithTemplateData: templateData completion:^(NTError *error) {
    if (error) {
       NSLog(@"发送打印机指令失败: %@(%ld)", error.message, error.type);
    } else {
       NSLog(@"发送打印机指令成功");
    }
}];    
```