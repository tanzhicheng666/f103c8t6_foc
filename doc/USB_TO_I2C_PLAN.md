# STM32F103 USB-I2C 工具：需求与实现规划

> 版本：v0.1（需求/设计阶段，不包含实现代码）
> 日期：2026-11-29
> 目标硬件：STM32F103C8T6 多功能板，I2C1 使用 **PB6(SCL) / PB7(SDA)**
> 现有基础：USB CDC、`bsp_usb`、`app_usbtouart`、`usbd_cdc_if` 已可用

---

## 1. 目标与范围

### 1.1 目标

做一个 **USB 转 I2C 主站工具**：

```text
PC 上位机
  └─ USB CDC (虚拟串口)
       └─ STM32F103
            └─ I2C1 (PB6=SCL, PB7=SDA)
                 └─ 目标 I2C 从设备（传感器/EEPROM/OLED/另一块 MCU）
```

PC 端通过 COM 口发送命令，STM32 执行 I2C 扫描、读、写、寄存器读写，
并把结果返回给 PC。

### 1.2 首版范围（v1）

- I2C 主机模式，7 位地址
- 100 kHz / 400 kHz 两档速率（F103 上限 400 kHz）
- 总线扫描
- 写数据、读数据
- 写读组合（重复起始条件，用于寄存器读）
- 寄存器写、寄存器读
- 总线恢复（9 个 SCL 脉冲 + STOP）
- 错误码返回：NACK、超时、总线错误、CRC 错误等
- PC 端上位机：Python CLI（先做），GUI 后续

### 1.3 v1 不做

- 10 位地址
- SMBus PEC
- 多主设备 / 仲裁
- I2C 从机模式
- USB 与 UART 透传**同时**工作（先按编译期模式二选一）
- 高速模式（F103 不支持）
- 电气隔离 / 5V 电平转换（硬件按需外接）

---

## 2. 现有基础与改动点

### 2.1 现有可复用部分

| 模块 | 作用 | 是否复用 |
| --- | --- | --- |
| `bsp_usb.c/h` | USB 底层、CDC/HID 初始化、软断开 | 复用，不改 |
| `usb/Class/CDC/usbd_cdc_if.c/h` | CDC 收发环形缓冲、反压、线码 | 复用，不改 |
| `app_usbtouart.c/h` | USB↔UART 透传 | 保留，切模式时不用 |
| `main.c` | 初始化和主循环调度 | 增加 I2C 模式分支 |
| `bsp_uart.c/h` | USART1 | I2C 模式不需要 |

### 2.2 必须新增/修改的工程配置

- `cmsis/device/stm32f1xx_hal_conf.h`
  - 打开 `HAL_I2C_MODULE_ENABLED`
- MDK `sdk` 组
  - 加入 `sdk/Src/stm32f1xx_hal_i2c.c`
- `cmsis/device/stm32f1xx_hal_msp.c`
  - 增加 `HAL_I2C_MspInit/DeInit`：I2C1 时钟、PB6/PB7 AF_OD
- 新的 BSP / APP 文件
  - `bsp/bsp_i2c.c/h`
  - `app/app_usbtoi2c.c/h`
- 描述符与应用模式
  - `usbd_conf.h` 增加 `USB_APP_MODE`（UART / I2C）
  - `usbd_desc.c` 按模式选择 PID / 产品字符串
- PC 上位机
  - `tools/i2c_tool/`（Python）

---

## 3. 硬件需求

### 3.1 引脚

| 信号 | 引脚 | 模式 | 说明 |
| --- | --- | --- | --- |
| I2C1_SCL | PB6 | AF 开漏 | 默认 I2C1 引脚，无需重映射 |
| I2C1_SDA | PB7 | AF 开漏 | 默认 I2C1 引脚 |

- PB6/PB7 当前未被按键/LED/UART 占用
- I2C 必须使用**开漏 + 外部上拉**
- 上拉电阻建议：
  - 100 kHz：4.7 kΩ
  - 400 kHz：2.2 ~ 4.7 kΩ（取决于总线电容和线长）
- 总线电压：
  - 默认按 3.3V 设计
  - PB6/PB7 是 FT 引脚，但 5V 总线仍建议确认电平/加转换
- 上电/接线前先断电，避免热插拔损坏从设备

### 3.2 测试设备（建议）

| 设备 | 地址 | 用途 |
| --- | --- | --- |
| AT24C02 EEPROM | 0x50 | 写/读/校验，最适合验证块传输 |
| MPU6050 | 0x68 | 寄存器读，验证重复起始 |
| SSD1306 OLED | 0x3C | 只写，验证写通路 |
| 另一块 STM32 | 自定义 | 可控的 I2C 从机，便于注入错误 |

首版建议至少准备一个 **AT24C02** 或 **MPU6050**。

### 3.3 速率

- F103 的 I2C 只支持 Standard / Fast Mode，最高 **400 kHz**
- 不支持 1 MHz Fast Mode Plus
- I2C1 挂在 APB1（36 MHz），HAL 会自动计算 CCR

---

## 4. 软件架构

### 4.1 分层

```text
PC 上位机 (Python)
  │  USB CDC 虚拟串口
  ▼
usbd_cdc_if.c            字节流 / 环形缓冲 / 反压
  ▼
app_usbtoi2c.c           协议解析 + 命令执行 + 响应
  ▼
bsp_i2c.c                I2C1 初始化、扫描、收发、总线恢复
  ▼
STM32 HAL I2C1
  ▼
PB6 / PB7
```

### 4.2 应用模式选择

USB 类（CDC/HID）和 USB 应用（UART/I2C）是两个维度：

```c
/* usbd_conf.h */
#define USB_USE_CDC        1
#define USB_USE_HID        0

/* USB 应用模式：CDC 下再细分 */
#define USB_APP_MODE_UART  0
#define USB_APP_MODE_I2C   1
#define USB_APP_MODE       USB_APP_MODE_I2C
```

- `USB_USE_CDC` 决定用 CDC 类
- `USB_APP_MODE` 决定 CDC 上跑 UART 透传还是 I2C 协议
- `main.c` 按 `USB_APP_MODE` 调用 `app_usbtouart_task()` 或 `app_usbtoi2c_task()`
- `usbd_desc.c` 按模式选择 PID / 产品字符串：

| 模式 | PID | 产品字符串 |
| --- | --- | --- |
| UART | `0x5740` | `F103 USB-UART` |
| I2C | `0x5742` | `F103 USB-I2C` |
| HID 鼠标 | `0x5741` | `F103 HID Mouse` |

这样上位机可以通过 VID/PID 自动识别当前固件，不会把 I2C 命令发给 UART 固件。

> 备选方案：一个固件运行时切换模式。首版不建议，先把 I2C 协议和上位机跑通；
> 以后可以加 `MODE` 命令或复合 CDC 接口。

### 4.3 任务边界

- USB ISR：只负责 CDC 收包/发包和环形缓冲，不解析协议、不操作 I2C
- 主循环 `app_usbtoi2c_task()`：
  - 从 CDC RX 环形缓冲取字节，喂给协议解析器
  - 解析出完整命令后，调用 `bsp_i2c` 执行
  - 组织响应，`CDC_Write` + `CDC_Flush`
- I2C 使用 HAL 阻塞 API + 超时（首版），单次事务时间有上界
- 同一时刻只处理一条命令；忙时返回 BUSY

---

## 5. 协议设计

### 5.1 为什么需要协议

I2C 不是透明的字节流，必须告诉 STM32：

- 从设备地址
- 是读还是写
- 写什么、读多少
- 是否重复起始
- 速率、超时

所以 CDC 上跑一个**带帧头、长度和 CRC 的二进制协议**，上位机负责组帧/解帧。

### 5.2 帧格式

请求和响应使用同一种帧：

| 偏移 | 长度 | 字段 | 说明 |
| --- | --- | --- | --- |
| 0 | 2 | SOF | 固定 `0x55 0xAA` |
| 2 | 1 | VER | 协议版本，v1 = `0x01` |
| 3 | 1 | CMD | 命令码 |
| 4 | 1 | SEQ | 序号，响应原样回显 |
| 5 | 1 | STATUS | 请求填 0；响应填错误码 |
| 6 | 1 | LEN | payload 长度，0 ~ 255 |
| 7 | N | PAYLOAD | 命令参数 / 返回数据 |
| 7+N | 2 | CRC16 | 小端，覆盖 VER..PAYLOAD |

- 多字节整数一律 **小端**
- 地址一律 **7 位**，最高位保留为 0
- 最大 payload 255 字节
- CRC16-CCITT-FALSE：poly `0x1021`，init `0xFFFF`，不反转，xorout 0
- 校验串 `"123456789"` 的 CRC 应为 `0x29B1`

### 5.3 命令表

| CMD | 名称 | 请求 payload | 响应 payload |
| --- | --- | --- | --- |
| `0x01` | PING | 无 | 无 |
| `0x02` | GET_INFO | 无 | proto_ver(1), fw_major(1), fw_minor(1), features(u16) |
| `0x03` | SET_SPEED | speed_hz(u32) | 无 |
| `0x04` | SCAN | 无 | 地址列表（每字节一个 7 位地址） |
| `0x10` | WRITE | addr(1), data(N) | 无 |
| `0x11` | READ | addr(1), len(1) | data(len) |
| `0x12` | WRITE_READ | addr(1), wr_len(1), wr_data, rd_len(1) | data(rd_len) |
| `0x13` | WRITE_REG | addr(1), reg(1), data(N) | 无 |
| `0x14` | READ_REG | addr(1), reg(1), len(1) | data(len) |
| `0x20` | RESET_BUS | 无 | 无 |
| `0x21` | SET_TIMEOUT | timeout_ms(u16) | 无 |
| `0x22` | GET_STATUS | 无 | 计数器（见 5.6） |

说明：

- `SCAN` 扫描 0x08 ~ 0x77，返回按地址升序排列
- `WRITE` 的 data 最大 254 字节（payload 255 减去 addr）
- `WRITE_READ` 用于“写寄存器后重复起始读”，`wr_len` 可以为 0
- `WRITE_REG` / `READ_REG` 是常用封装；底层等价于：
  - 写：[reg, data...] 一次 WRITE
  - 读：WRITE(reg) + 重复起始 READ(len)
- `SET_SPEED` 只接受 100000 / 400000，其他返回 UNSUPPORTED
- `RESET_BUS` 用于 SDA 被从设备拉死时恢复

### 5.4 状态码

| 值 | 名称 | 说明 |
| --- | --- | --- |
| `0x00` | OK | 成功 |
| `0x01` | CRC_ERROR | CRC 校验失败 |
| `0x02` | UNKNOWN_CMD | 未知命令 |
| `0x03` | BAD_LENGTH | 长度不合法 |
| `0x04` | BUSY | 上一条命令未完成 |
| `0x05` | NACK | 地址或数据 NACK |
| `0x06` | BUS_ERROR | BERR / 总线错误 |
| `0x07` | TIMEOUT | I2C 超时 |
| `0x08` | ARBITRATION_LOST | 仲裁丢失 |
| `0x09` | UNSUPPORTED | 参数不支持 |
| `0x0A` | INTERNAL | 内部错误 |

### 5.5 示例帧

```text
PING 请求:
  55 AA 01 01 01 00 00 D9 FA

SCAN 请求:
  55 AA 01 04 01 00 00 9C 46

SCAN 响应（发现 0x50、0x68）:
  55 AA 01 84 01 00 02 50 68 0E BC

READ_REG 请求（addr=0x50, reg=0x00, len=16）:
  55 AA 01 14 02 00 03 50 00 10 33 DC
```

### 5.6 GET_STATUS 返回

建议返回以下计数器（每个 u16 或 u32，小端，具体长度在实现时定死）：

- uptime_ms
- 收到的命令数
- CRC 错误数
- NACK 数
- 总线错误数
- 超时数
- 最后一次错误码

### 5.7 解析器要求

- CDC 是字节流，一帧可能被拆成多个 USB 包，也可能多帧粘在一起
- 解析器必须是状态机，不能假设“一次读到的就是一个完整帧”
- 失步时扫描 SOF 重新同步
- 帧长度、payload 长度、CRC 都要校验
- 最大帧长 = 9 + 255 = 264 字节
- CRC 错误时：
  - 如果能解析出 CMD/SEQ，回一个 `CRC_ERROR` 响应
  - 如果连 SOF 都找不到，静默丢弃
- 设备端一次只处理一条命令；忙时返回 `BUSY`

### 5.8 超时与重试

- I2C 超时默认 10 ms，可通过 `SET_TIMEOUT` 调整（1 ~ 1000 ms）
- 上位机等待响应默认 500 ms，可重试 2 次
- 重试必须使用新的 SEQ；设备端不缓存旧响应

---

## 6. BSP I2C 设计

### 6.1 建议 API

```c
void     bsp_i2c_init(uint32_t speed_hz);
int      bsp_i2c_set_speed(uint32_t speed_hz);
int      bsp_i2c_scan(uint8_t *addr_list, uint16_t max_count,
                      uint16_t *found_count);

int      bsp_i2c_write(uint8_t addr7, const uint8_t *data, uint16_t len,
                       uint32_t timeout_ms);
int      bsp_i2c_read(uint8_t addr7, uint8_t *data, uint16_t len,
                      uint32_t timeout_ms);
int      bsp_i2c_write_read(uint8_t addr7,
                            const uint8_t *wr, uint16_t wr_len,
                            uint8_t *rd, uint16_t rd_len,
                            uint32_t timeout_ms);

int      bsp_i2c_reset_bus(void);
uint32_t bsp_i2c_get_last_error(void);
```

返回统一为 0 成功，负值/枚举错误码。

### 6.2 实现要点

- `HAL_I2C_MspInit`：
  - 打开 `I2C1` 和 `GPIOB` 时钟
  - PB6/PB7 配为 `GPIO_MODE_AF_OD`
  - 外部上拉；内部上拉可开可不开
- `HAL_I2C_Init`：
  - `ClockSpeed = 100000 / 400000`
  - `DutyCycle = I2C_DUTYCYCLE_2`
  - `OwnAddress1 = 0`（主机模式）
  - `AddressingMode = I2C_ADDRESSINGMODE_7BIT`
  - `DualAddressMode = DISABLE`
  - `GeneralCallMode = DISABLE`
  - `NoStretchMode = DISABLE`（允许从机时钟拉伸）
- 扫描：
  - 用 `HAL_I2C_IsDeviceReady(&hi2c1, addr << 1, trials, timeout)`
  - 每个地址超时要短（1 ~ 2 ms），否则 112 个地址太慢
- 读写：
  - 写：`HAL_I2C_Master_Transmit`
  - 读：`HAL_I2C_Master_Receive`
  - 写读：`HAL_I2C_Master_Transmit` + `HAL_I2C_Master_Receive` 之间产生重复起始（HAL 的 `Mem_Read` 也会），或直接用 `HAL_I2C_Mem_Read`
- 错误映射：
  - `HAL_TIMEOUT` -> TIMEOUT
  - `HAL_ERROR` + `HAL_I2C_ERROR_AF` -> NACK
  - `HAL_I2C_ERROR_BERR` -> BUS_ERROR
  - `HAL_I2C_ERROR_ARLO` -> ARBITRATION_LOST
- 总线恢复：
  - 如果 `HAL_I2C_GetState` 卡在 BUSY：
    1. `HAL_I2C_DeInit`
    2. SCL 配为 GPIO 输出，SDA 输入
    3. 发 9 个 SCL 脉冲
    4. 产生 STOP
    5. 重新 `HAL_I2C_Init`
- F1 I2C 已知勘误：
  - 总线异常时可能锁死
  - 必须加超时和 `RESET_BUS`
  - 如果 HAL I2C 在实际板子上不稳定，备选方案是软件 I2C（bit-bang），
    但首版先用 HAL

### 6.3 中断 / DMA

- 首版使用阻塞 API，简单、可控
- 单次 I2C 事务通常几十微秒到几毫秒
- 超时上限 1000 ms，但实际命令不会等这么久
- 如果以后要做大块传输/后台采集，再考虑 IT/DMA

---

## 7. APP USB-I2C 设计

### 7.1 任务流程

```text
app_usbtoi2c_task():
  1. 从 CDC RX 环形缓冲读字节，喂协议解析器
  2. 如果解析出一帧：
       - 校验 VER / LEN / CRC
       - 取出 CMD / SEQ / payload
       - 调用对应 bsp_i2c_* 执行
       - 组织响应帧
       - CDC_Write(response)
  3. CDC_Flush()
```

### 7.2 缓冲与背压

- CDC RX 环形缓冲 512 字节，已有 pause/resume 反压
- 协议解析器自己的缓冲最大 264 字节
- CDC TX 环形缓冲 512 字节，最大响应 264 字节，能放下
- 响应发送时如果 `CDC_Write` 只入队一部分，剩余部分需要重试或分块；
  首版最大响应 264 < 512，正常不会满，但仍要处理返回值

### 7.3 并发与阻塞

- 同一时刻只执行一条 I2C 命令
- I2C 阻塞期间，USB ISR 仍可收包，CDC RX 继续缓冲
- 如果命令执行时间较长，上位机等待即可；设备端不响应新命令（或返回 BUSY）
- 不允许在 USB 中断里执行 I2C

### 7.4 模式切换

- 编译期：`USB_APP_MODE` 选择 UART 或 I2C
- `main.c` 只调用对应任务
- `usbd_desc.c` 按模式给出不同 PID/产品名
- 以后可加运行时 `MODE` 命令，但不在 v1

---

## 8. PC 上位机规划

### 8.1 技术选型

- 语言：**Python 3.10+**
- 串口：`pyserial`
- 首版：**命令行 CLI**，便于脚本化和测试
- 后续：GUI（Tkinter 或 PySide6）
- 跨平台：Windows / Linux / macOS

安装：

```bash
pip install pyserial
```

### 8.2 目录建议

```text
tools/i2c_tool/
├── i2c_tool/
│   ├── __init__.py
│   ├── protocol.py     帧编解码、CRC、SEQ
│   ├── transport.py    pyserial、端口自动识别、重试
│   ├── cli.py          命令行
│   └── gui.py          以后做
├── tests/
│   ├── test_protocol.py
│   └── test_crc.py
├── requirements.txt
└── README.md
```

### 8.3 功能需求

- 列出可用串口，并按 VID/PID `0483:5742` 自动识别 I2C 固件
- 支持指定串口
- 基本命令：
  - 扫描总线
  - 读指定地址/长度
  - 写指定地址/数据
  - 寄存器读、寄存器写
  - 设置速率
  - 总线恢复
  - 查询状态
- 输出：
  - 十六进制 + ASCII
  - 错误码翻译
  - 每条命令耗时
  - 可选日志文件
- 健壮性：
  - 帧解析、CRC、SEQ 匹配
  - 超时重试
  - 端口断开时给出明确错误

### 8.4 CLI 示例

```bash
python -m i2c_tool ports
python -m i2c_tool scan --port COM7
python -m i2c_tool speed 400000 --port COM7
python -m i2c_tool read --addr 0x50 --reg 0x00 --len 16 --port COM7
python -m i2c_tool write --addr 0x50 --reg 0x00 --data 01 02 03 --port COM7
python -m i2c_tool bus-reset --port COM7
```

### 8.5 GUI（第二阶段）

- 串口选择 + 连接/断开
- 总线扫描表格（地址、ACK/NACK）
- 地址/寄存器/长度/数据输入
- 十六进制显示
- 日志窗口
- 速率选择
- 一键总线恢复

推荐 Tkinter（无额外依赖）或 PySide6（更现代，但体积大）。

---

## 9. 配置、资源与文件清单

### 9.1 HAL 配置

- `HAL_I2C_MODULE_ENABLED`
- 保持 `HAL_PCD_MODULE_ENABLED`
- 不需要 DMA（首版）

### 9.2 MDK 工程

新增：

```text
sdk/Src/stm32f1xx_hal_i2c.c
bsp/bsp_i2c.c
app/app_usbtoi2c.c
```

### 9.3 资源估算

| 项目 | 估算 |
| --- | --- |
| I2C HAL + BSP | 几 KB Flash |
| 协议解析 + 命令处理 | 几 KB Flash |
| 解析缓冲 | 264 字节 |
| CDC 缓冲 | 已有 |
| PC 上位机 | 与 MCU 无关 |

F103C8 的 64 KB Flash 和 20 KB RAM 足够。

### 9.4 描述符

- I2C 模式 PID：`0x5742`
- 产品字符串：`F103 USB-I2C`
- 厂商字符串保持 `Tim`
- 序列号继续用 UID

---

## 10. 测试计划

### 10.1 硬件测试

- 空总线扫描：不应误报
- 接 AT24C02（0x50）：扫描能发现
- EEPROM 写一页、读回、逐字节校验
- 读 MPU6050（0x68）WHO_AM_I 寄存器
- 未接设备地址：返回 NACK，不崩溃
- SDA 被拉低：`RESET_BUS` 能恢复
- 100 kHz / 400 kHz 都验证
- 长线/多设备时观察波形和上拉

### 10.2 协议测试

- PING
- 未知命令
- 长度错误
- CRC 错误
- 半帧、粘包、错位后重新同步
- SEQ 回显
- BUSY 场景
- 最大 255 字节 payload

### 10.3 上位机测试

- 端口自动识别
- 端口不存在/被占用
- 超时重试
- 大量命令循环（1000 次以上）
- 断开/重连
- 日志和错误码显示

### 10.4 验收标准（v1）

- 扫描能发现已知设备
- 能读写 AT24C02 并校验通过
- 能读 MPU6050 寄存器
- NACK / 超时 / 总线错误都能正确返回，不重启、不卡死
- 1000 条命令压力测试通过
- 上位机能自动识别 I2C 固件（VID/PID）

---

## 11. 里程碑

### M1：需求与协议定稿（本文档）

- 确认硬件上拉、总线电压、测试设备
- 确认 PID/产品名、CLI/GUI 顺序
- 输出：本规划文档

### M2：BSP I2C

- 打开 HAL I2C，配置 PB6/PB7
- 实现扫描、写、读、写读
- 用逻辑分析仪/已知设备验证
- 验收：能扫描到 AT24C02/MPU6050

### M3：USB-I2C 协议 + 固件

- 协议解析器
- 命令处理
- 响应与错误码
- 验收：用串口助手/脚本手工发帧能收到正确响应

### M4：PC CLI

- 协议库 + 串口传输 + 命令行
- 验收：CLI 完成扫描、读写、寄存器读写、总线恢复

### M5：完善与 GUI（可选）

- GUI
- 压力测试、错误注入
- 文档更新

---

## 12. 风险与开放问题

### 12.1 风险

| 风险 | 影响 | 应对 |
| --- | --- | --- |
| 板上 PB6/PB7 没有上拉 | I2C 完全不通 | 先确认原理图，必要时加 4.7k |
| 总线电压不是 3.3V | 电平不匹配 | 确认从设备电压，必要时电平转换 |
| F1 I2C 勘误/锁死 | 偶发 BUSY | 超时 + 总线恢复；备选软件 I2C |
| 长线/大电容 | 400k 波形差 | 降低速率或减小上拉 |
| USB 模式混淆 | 上位机把 I2C 命令发给 UART 固件 | 不同 PID/产品名，自动识别 |
| 协议解析错误 | 卡死/错帧 | 状态机 + CRC + 重新同步 + 单元测试 |
| 阻塞 I2C 时间过长 | USB 响应慢 | 限制超时，命令串行化 |

### 12.2 开放问题（需要你确认）

1. **PB6/PB7 板上是否已有 4.7k 上拉？** 如果没有，需要外加。
2. **目标总线是 3.3V 还是 5V？** 决定上拉和电平转换。
3. **你手头有哪个 I2C 设备可以测试？** 推荐 AT24C02 或 MPU6050。
4. **上位机先做 CLI 还是直接 GUI？** 建议先 CLI，再 GUI。
5. **UART 透传和 I2C 工具是分开固件，还是一个固件运行时切换？**
   建议首版分开固件 + 不同 PID。
6. **是否需要 10 位地址 / SMBus PEC？** 建议 v1 不做。
7. **单次最大传输长度 255 字节够不够？** 不够就分块，或协议升级到 16 位长度。
8. **上位机只考虑 Windows，还是要跨平台？** Python 方案天然跨平台。

---

## 13. 附录

### 13.1 CRC16-CCITT-FALSE

- poly：`0x1021`
- init：`0xFFFF`
- refin/refout：false
- xorout：`0x0000`
- 测试串 `"123456789"` -> `0x29B1`

### 13.2 帧长度

```text
总长度 = 2(SOF) + 1(VER) + 1(CMD) + 1(SEQ) + 1(STATUS) + 1(LEN)
       + N(PAYLOAD) + 2(CRC)
       = 9 + N
```

### 13.3 快速参考

```text
SOF     55 AA
VER     01
CMD     bit7 = 1 表示响应
SEQ     请求递增，响应回显
STATUS  请求为 00
LEN     payload 长度
CRC16   小端
```

### 13.4 相关文档

- [USB CDC 移植与联调指南](USB_CDC_BRINGUP.md)
- [项目代码注释规范](README.md)
