# 基于单片机的直流伺服电机驱动电路设计

![效果图](preview.png)

## 1. 一句话与环境

基于 STM32F103C8 的直流电机 H 桥驱动仿真系统，通过四个按键控制正转、反转、停止与能耗制动，OLED 显示运行状态与方向。

- 主控：STM32F103C8，STM32F10x 标准外设库，编译宏 `USE_STDPERIPH_DRIVER`
- Keil：Armcc V5.06 update 7 (build 960)（由 `project.uvprojx` 的 `pCCUsed` 核对）；μVision 版本待确认
- Proteus：Proteus 8.17（`1 Proteus/260415 H桥.pdsprj` 内 `PROJECT.XML` 的 `RELEASE="817"`）；低于该版本的软件可能无法打开工程

## 2. 快速复现

1. 解压 `2 Code/DCMotor.zip`，用 Keil 打开其中的 `project.uvprojx`（Target 为 Target 1，器件 STM32F103C8）。
2. 点击 Build 编译，在工程目录 `Objects/` 下生成 `Objects/DCMotor.hex`（输出名由 `project.uvprojx` 的 `OutputName` 核对）。原始素材未提供已编译的 hex 或 axf，需自行编译。
3. 用 Proteus 打开 `1 Proteus/260415 H桥.pdsprj`，双击图中的 STM32F103C8，把 `Objects/DCMotor.hex` 设为 Program File，点击运行开始仿真。
4. 按 PB0~PB3 四个按键切换运行状态，OLED 显示当前状态与方向。

## 3. 功能一览

- **四态 H 桥控制**：正转、反转、停止、能耗制动，由 PA0、PA1、PA2、PA3 四路 GPIO 电平组合驱动分立三极管桥臂。
- **按键输入**：PB0 对应正转，PB1 对应反转，PB2 对应停止，PB3 对应能耗制动；上拉输入、低电平有效，20ms 延时消抖并等待松手。
- **OLED 显示**：第 1 行固定显示 `Motor Control`，第 2 行 `Status:` 显示 Running / Stopped / Braking，第 3 行 `Dir:` 显示 Forward / Backward / None / Brake；按键触发后局部刷新，不清屏。
- 未使用 PWM 调速、ADC 采集、测速反馈或串口通信。

## 4. 硬件与引脚 / 关键参数

引脚以 `DCMotor.zip` 内源码定义为准，仿真原理图 `1 Proteus/260415 H桥.pdsprj` 包含 `CM3_STM32F103C8.MDF`、`OLED12864I2C`、`BUTTON`、`1N4148`、NPN/PNP 三极管与直流电机模型。

| 模块 | 器件 / 模型 | STM32F103C8 引脚 | 关键参数 |
| --- | --- | --- | --- |
| OLED 显示 | OLED12864I2C（SSD1306，软件 I2C） | PB7=SCL，PB6=SDA | 开漏输出，128×64，显示状态与方向 |
| 按键输入 | 4 路上拉按键 | PB0、PB1、PB2、PB3 | 上拉输入，低电平有效，20ms 消抖 |
| H 桥驱动 | 分立 NPN/PNP 桥臂 + 1N4148 续流二极管 | PA0（左下桥臂 Q1/Q2）、PA1（左上桥臂 Q6/Q7）、PA3（右下桥臂）、PA2（右上桥臂） | 推挽输出控制三极管基极，四态 GPIO 组合 |
| 电机 | 仿真直流电机 | H 桥输出驱动 | 正转、反转、停止、能耗制动 |

## 5. 核心逻辑

`User/main.c` 初始化 OLED、按键与电机后显示固定标题和初始状态，主循环轮询 `Key_GetNum()`；按键返回 1~4 时调用 `Motor_Forward()`、`Motor_Backward()`、`Motor_Stop()` 或 `Motor_Brake()`，并局部更新 OLED 第 2、3 行。

按 `Hardware/Motor.c` 实际输出：

- 正转：PA1=1、PA3=1、PA0=0、PA2=0
- 反转：PA0=1、PA2=1、PA1=1、PA3=0
- 停止：PA0、PA1、PA2、PA3 全为 0
- 能耗制动：PA0=1、PA3=1、PA1=0、PA2=0

## 6. 目录结构与局限

```text
# 上传包/
├── 1 Proteus/
│   └── 260415 H桥.pdsprj
├── 2 Code/
│   └── DCMotor.zip
├── README.md
├── LICENSE.md
└── .gitignore
```

局限与说明：

- 原始素材的 `Objects/` 为空，未提供最终版 hex 或 axf，需按第 2 段自行编译后导入仿真。
- `User/main.c` 中按键 2、3 的注释与实际动作不一致：`case 2`（PB1）实际调用 `Motor_Backward()`，`case 3`（PB2）实际调用 `Motor_Stop()`；以代码实际调用为准。
- `Hardware/Motor.c` 的 `Motor_Backward()` 将 `MOTOR_PIN_B`（PA1）置高，与同行注释「左上低电平，Q6截止」矛盾，且正转时 PA1 同样为高；如反转异常需对照电路图核对该桥臂逻辑。
- `Hardware/Motor.h` 将 PA2 注释为预留 PWM 调速，代码中实际按普通推挽 GPIO 使用；源码无定时器 PWM、ADC 采样与位置或速度闭环，项目为 H 桥开关驱动仿真，非伺服闭环控制。
- 本包为 Proteus 纯仿真工程，未包含独立原理图、PCB 与 BOM 清单。
- 图片 `preview.png` 由使用者自行放入 `# 上传包/` 根目录。

仓库：[GitHub](https://github.com/Dapanji-MCU/261230-STM32F103C8-DC-Motor-HBridge-Proteus) ｜ [Gitee](https://gitee.com/dapanji-mcu/261230-stm32-f103-c8-dc-motor-hbridge-proteus)
