# ButtonControlledLED

野火小智 STM32F103C8T6 核心板按键控制 RGB 灯练习，CubeMX 生成（HAL 库 + Makefile）。

## 核心要点
- 板载三个单色灯（**低电平点亮**：亮 = `GPIO_PIN_RESET`，灭 = `GPIO_PIN_SET`）：
  - 红灯 `LED_R` → **PA1**，绿灯 `LED_G` → **PA2**，蓝灯 `LED_B` → **PA3**。
  - 注意：别套用霸道板教程（霸道板是 PB5/PB0/PB1，小智板不是）。
- 板载按键（外部已接 4.7K 下拉电阻，**按下为高电平**，Pull 设 `NOPULL`）：
  - `SW1`（KEY1 / WAKEUP）→ **PA0**；`SW2`（KEY2）→ **PC13**；`SW3` 为复位键 NRST。
- 当前代码逻辑（`Core/Src/main.c`，按键暂用 **PA9 上拉输入、按下低电平**，接 PA9 与 GND 之间）：
  - 开机三灯全灭；按一下启动 `红亮1s → 全灭1s → 绿亮1s → 全灭1s → 蓝亮1s → 全灭1s` 循环；再按一下立即全灭停止。
  - 用 `HAL_GetTick()` 非阻塞计时 + 30ms 消抖，不用 `HAL_Delay`，保证按键随时能停。
  ```c
  uint32_t now = HAL_GetTick();
  if (running && (now - step_tick >= 1000)) {
      step_tick = now;
      step = (step + 1) % 6;   // 0~5：红亮/灭、绿亮/灭、蓝亮/灭
      SetStepLED(step);        // SetStepLED(255) 表示三灯全灭
  }
  ```

## 编译与烧录
```bash
make -j4                                        # 生成 build/ButtonControlledLED.bin
st-flash write build/ButtonControlledLED.bin 0x08000000   # ST-Link 烧录
```
