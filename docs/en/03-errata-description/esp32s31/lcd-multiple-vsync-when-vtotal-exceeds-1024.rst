[LCD-879] Multiple VSYNC Pulses When the Vertical Total Exceeds 1024 Lines
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. only:: esp32s31

   .. tags::

      v0.0

Description
^^^^^^^^^^^

When the vertical total of an LCD frame is greater than 1024 lines (``LCD_CAM_LCD_VT_HEIGHT`` is greater than 1023), the 10-bit counter that generates VSYNC wraps around to 0. The LCD controller then generates more than one VSYNC pulse in that frame, so the frame cannot be displayed correctly.

Workarounds
^^^^^^^^^^^

In continuous RGB refresh mode, generate VSYNC with Parallel IO (PARLIO) TX. PARLIO TX outputs one bit on each falling edge of HSYNC and produces one VSYNC pulse per frame from the vertical total, the VSYNC pulse width, and the polarity. Set up PARLIO TX as follows:

1. Connect the PARLIO TX output GPIO to the display panel VSYNC input.
2. Use the LCD controller's active-low HSYNC signal as the PARLIO TX external clock. Keep HSYNC toggling during vertical blanking.
3. Start the PARLIO TX DMA loop before starting the RGB scan.

Wiring and a working implementation are in the `RGB VSYNC with PARLIO example <https://github.com/espressif/esp-iot-solution/tree/master/examples/display/lcd/rgb_parlio_vsync>`__ in ESP-IoT-Solution. The example requires ESP-IDF v6.1 or later.

Solution
^^^^^^^^

To be fixed in the :bdg-warning:`next chip revision`.
