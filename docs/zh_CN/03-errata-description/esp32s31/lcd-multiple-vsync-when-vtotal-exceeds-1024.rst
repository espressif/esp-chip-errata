[LCD-879] 垂直总行数超过 1024 时 LCD 在一帧内产生多个 VSYNC 脉冲
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. only:: esp32s31

   .. tags::

      v0.0

描述
^^^^

当 LCD 一帧的垂直总行数大于 1024 行（``LCD_CAM_LCD_VT_HEIGHT`` 大于 1023）时，产生 VSYNC 的 10 位计数器会回绕到 0。LCD 控制器因此在该帧内产生多个 VSYNC 脉冲，该帧无法正确显示。

变通方法
^^^^^^^^

在连续 RGB 刷新模式下，使用并行 IO (PARLIO) TX 产生 VSYNC。PARLIO TX 在 HSYNC 的每个下降沿输出 1 位，并根据垂直总行数、VSYNC 脉冲宽度和极性，每帧产生一个 VSYNC 脉冲。按以下步骤配置 PARLIO TX：

1. 将 PARLIO TX 的输出 GPIO 连接到显示屏的 VSYNC 输入。
2. 将 LCD 控制器的低电平有效 HSYNC 信号用作 PARLIO TX 的外部时钟。垂直消隐期间，HSYNC 仍需持续翻转。
3. 启动 RGB 扫描前，先启动 PARLIO TX 的 DMA 循环传输。

接线和实现见 ESP-IoT-Solution 中的 `RGB VSYNC with PARLIO 示例 <https://github.com/espressif/esp-iot-solution/tree/master/examples/display/lcd/rgb_parlio_vsync>`__。该示例需要 ESP-IDF v6.1 或更高版本。

解决方案
^^^^^^^^

预计将在 :bdg-warning:`下个芯片版本` 中修复。
