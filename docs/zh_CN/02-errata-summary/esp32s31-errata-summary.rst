.. flat-table:: 勘误表
   :header-rows: 2
   :widths: 3 3 6 1

   * - :rspan:`1` 类别
     - :rspan:`1` 勘误编号
     - :rspan:`1` 描述
     - 影响版本
   * - v0.0
   * - ECC
     - ECC-893
     - :doc:`/03-errata-description/shared/ecc-p384-point-multiplication-incorrect-result`
     - Y
   * - :rspan:`1` ECDSA_DS\ :sup:`1`
     - ECDSA_DS-836
     - :doc:`/03-errata-description/shared/ecdsa-invalid-r-and-s-signature-accepted`
     - Y
   * - ECDSA_DS-900
     - :doc:`/03-errata-description/shared/ecdsa-verification-rejects-valid-signature-when-rx-ge-n`
     - Y
   * - SDC\ :sup:`2`
     - SDC-892
     - :doc:`/03-errata-description/esp32s31/sdc-invalid-r-and-s-signature-accepted`
     - Y
   * - RNG\ :sup:`3`
     - RNG-891
     - :doc:`/03-errata-description/esp32s31/trng-nist-conditioning-skipped-every-32-cycles`
     - Y
   * - LCD
     - LCD-879
     - :doc:`/03-errata-description/esp32s31/lcd-multiple-vsync-when-vtotal-exceeds-1024`
     - Y
   * - SPI
     - SPI-855
     - :doc:`/03-errata-description/esp32s31/vdd-spi-1v8-boot-unavailable`
     - Y
   * - RMT
     - RMT-897
     - :doc:`/03-errata-description/shared/rmt-false-memory-empty-or-full-status`
     - Y

| :sup:`1` ECDSA_DS: ECDSA 数字签名外设。
| :sup:`2` SDC: 安全调试控制器。
| :sup:`3` RNG: 随机数发生器。
