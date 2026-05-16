# 寄存器管理模块

一个轻量级的C语言寄存器管理模块，支持多种位宽寄存器的读写和位操作。

## 特性

- 支持8位、16位、32位寄存器
- 自动位宽裁剪
- 写入前判重优化
- 完整的错误处理机制
- 支持位操作（置1、清零、翻转）

## 寄存器定义

| 寄存器ID        | 名称    | 位宽  | 默认值        |
| :----------- | :---- | :-- | :--------- |
| `REG_CTRL`   | 控制寄存器 | 8位  | 0x00       |
| `REG_STATUS` | 状态寄存器 | 16位 | 0x0000     |
| `REG_DATA`   | 数据寄存器 | 32位 | 0x00000000 |

## API 接口

### 初始化

```c
void Reg_Init(void);
```

初始化所有寄存器为默认值。

### 读取寄存器

```c
uint32_t Reg_Read(RegID_t reg_id);
```

读取指定寄存器的值。

### 写入寄存器

```c
uint8_t Reg_SetValue(RegID_t reg_id, uint32_t write_val);
```

写入指定寄存器，返回状态码。

### 位操作

```c
uint8_t reg_set1(RegID_t reg_id, uint8_t bit_pos);   // 指定位置1
uint8_t reg_set0(RegID_t reg_id, uint8_t bit_pos);   // 指定位清零
uint8_t Reg_ReadBit(RegID_t reg_id, uint8_t bit_pos); // 读取指定位
uint8_t Reg_Toggle(RegID_t reg_id, uint8_t bit_pos); // 指定位翻转
uint8_t Reg_ToggleBit(RegID_t reg_id, uint8_t bit_pos); // 指定位翻转
```

## 返回状态码

| 状态码 | 宏定义                  | 说明     |
| :-- | :------------------- | :----- |
| 0   | `REG_SUCCESS`        | 操作成功   |
| 1   | `REG_ERR_INIT`       | 初始化错误  |
| 2   | `REG_ERR_ID`         | ID错误   |
| 3   | `REG_NO_CHANGE`      | 数值无变化  |
| 4   | `REG_ERR_PARAM`      | 参数错误   |
| 5   | `REG_ERR_NOT_INIT`   | 模块未初始化 |
| 6   | `REG_ERR_INVALID_ID` | 无效ID   |

## 使用示例

```c
#include "reg.h"

int main(void)
{
    // 初始化寄存器
    Reg_Init();
    
    // 写入数据
    Reg_SetValue(REG_CTRL, 0x1F);
    Reg_SetValue(REG_DATA, 0x12345678);
    
    // 读取数据
    uint32_t ctrl_val = Reg_Read(REG_CTRL);
    uint32_t data_val = Reg_Read(REG_DATA);
    
    // 位操作
    reg_set1(REG_CTRL, 7);   // 将第7位置1
    reg_set0(REG_CTRL, 0);   // 将第0位清零
    uint8_t bit = Reg_ReadBit(REG_CTRL, 3);  // 读取第3位
    
    return 0;
}
```

## 文件结构

```
reg/
├── reg.h       # 头文件，包含类型定义和API声明
├── reg.c       # 实现文件
└── README.md   # 说明文档
```

## 编译

该模块可直接集成到任何C语言项目中，只需包含头文件即可使用。
