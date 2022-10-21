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

### 3. 打印标签

```
- (void)printWithNTPrinter:(NTPrinter * _Nonnull)printer templateName:(NSString * _Nonnull)name templateData:(NSDictionary * _Nonnull)data completion:(void (^ _Nonnull)(NTError * _Nullable))completion;
```

| 参数      | 描述 | 
| :---        |    :---   | 
| printer | 打印机实例      | 
| name | 模板名称        | 
| data | 打印数据 *内容待定     | 


**示例**
```
NTPrinter *printer = [[NTPrinter alloc] initWithHost:@"192.168.123.100" port:9100 mode:PrinterModel_GPC80180];   
NSDictionary *data = [NSDictionary dictionaryWithObject:@"name" forKey:@"zs"];  //目前只是样例后续会补充
[printerManager printWithNTPrinter: printer templateName: @"template_1" templateData:data completion:^(NTError *error) {
    if (error) {
       NSLog(@"发送打印机指令失败: %@(%ld)", error.message, error.type);
    } else {
       NSLog(@"发送打印机指令成功");
    }
}];    
```