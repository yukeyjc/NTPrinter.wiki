# NTPrinter SDK API说明

### 1. 注册SDK

```
/// SDK注册
- (void)registerWithAppID:(NSString * _Nonnull)appID appSecret:(NSString * _Nonnull)appSecret completion:(void (^ _Nonnull)(NTError * _Nullable))completion;

```

| 参数      | 描述 | 
| :---        |    :---   | 
| appID      | 分配的AppID       | 
| appSecret   | 分配的密钥        | 
| completion   | 注册回调       | 

**示例**
```
    [printer registerWithAppID:@"UnderArmour" appSecret:@"e5v42yzolq" completion:^(NTError *error) {
        if (error) {
            NSLog(@"注册失败: %@(%ld)", error.message, error.type);
        } else {
            NSLog(@"注册成功");
        }
    }];

```