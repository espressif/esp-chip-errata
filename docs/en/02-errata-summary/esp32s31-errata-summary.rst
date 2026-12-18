.. flat-table:: Errata summary
   :header-rows: 2
   :widths: 3 3 6 1

   * - :rspan:`1` Category
     - :rspan:`1` Errata No.
     - :rspan:`1` Descriptions
     - Affected Revisions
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

| :sup:`1` ECDSA_DS: ECDSA Digital Signature Peripheral.
| :sup:`2` SDC: Secure Debug Controller.
| :sup:`3` RNG: Random Number Generator.
