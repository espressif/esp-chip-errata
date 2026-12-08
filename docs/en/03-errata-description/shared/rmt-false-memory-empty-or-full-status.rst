[RMT-897] False Memory Empty or Full Status When the RMT Clock Is Asynchronous to the APB Clock
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. only:: esp32s3

   .. tags::

      v0.0, v0.1, v0.2

.. only:: esp32p4

   .. tags::

      v0.0, v1.0, v1.3, v3.0, v3.1, v3.2

.. only:: esp32s31

   .. tags::

      v0.0

.. only:: esp32c5

   .. tags::

      v0.0, v0.1, v1.0, v1.2

.. only:: esp32c3

   .. tags::

      v0.0, v0.1, v0.2, v0.3, v0.4, v1.1

.. only:: esp32c2

   .. tags::

      v0.0, v1.0, v1.1, v1.2, v2.0

Description
^^^^^^^^^^^

The RMT module tracks the memory status of each channel in the APB clock domain: empty for a TX channel and full for an RX channel. It passes this status to the RMT clock domain. When the RMT clock source is asynchronous to the APB clock, the status may be momentarily misreported for one RMT clock cycle. The misreport may happen as the memory address advances during transmission or reception. The probability is very low. The module does not raise an error interrupt, so software cannot detect the failure.

Workarounds
^^^^^^^^^^^

Use one of the following workarounds.

**Option A: Enable wrap mode**

Set RMT_MEM_TX_WRAP_EN_CHn or RMT_MEM_RX_WRAP_EN_CHm to 1.

- TX: Include an end-marker in the transmitted data, inside the memory block. The end-marker is a pulse code whose period field is 0. For data longer than the memory block, set RMT_TX_LIM_CHn and use the TX threshold interrupt to write new data into the RAM region that the transmitter has already read.
- RX: After wrap RX mode is enabled, the hardware no longer stops reception or reports an error when the memory is full. Data beyond the memory block overwrites the start of the block. Set RMT_RX_LIM_CHm to the size of the memory block, and use the RX threshold interrupt to detect the overflow.

.. only:: esp32s31 or esp32p4 or esp32s3

   **Option B: Remain in normal TX mode or normal RX mode and use only the configurations below**

   .. flat-table::
      :header-rows: 1
      :widths: 2 2 2

      * - Channel
        - RMT_MEM_SIZE
        - RAM Word Address
      * - TX channel 3
        - 1
        - 0x90–0xBF
      * - RX channel 6
        - 2
        - 0x120–0x17F
      * - RX channel 7
        - 1
        - 0x150–0x17F

.. only:: esp32c5 or esp32c3 or esp32c2

   **Option B: Enable wrap mode for TX, and use normal RX mode with the following configurations**

   .. flat-table::
      :header-rows: 1
      :widths: 2 2 2

      * - Channel
        - RMT_MEM_SIZE
        - RAM Word Address
      * - RX channel 3
        - 1
        - 0x90–0xBF

The address range is the word address in RMT RAM.

Solution
^^^^^^^^

:bdg-warning:`No fix` scheduled.
