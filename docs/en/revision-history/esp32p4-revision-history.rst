.. list-table:: Revision History
   :header-rows: 1
   :widths: 2 1 7

   * - Date
     - Version
     - Release Notes
   * - 2026-12-22
     - v1.7
     -  - :doc:`/03-errata-description/index`
            - Added Section :doc:`/03-errata-description/shared/ecc-p384-point-multiplication-incorrect-result`
            - Added Section :doc:`/03-errata-description/shared/ecdsa-verification-rejects-valid-signature-when-rx-ge-n`
   * - 2026-12-11
     - v1.6
     -  - :doc:`/03-errata-description/index`
            - Added Section :doc:`/03-errata-description/esp32p4/vdd-lp-back-drive-when-vdd-bat-supplies-deep-sleep`
            - Added Section :doc:`/03-errata-description/shared/rmt-false-memory-empty-or-full-status`
   * - 2026-11-17
     - v1.5
     -  - :doc:`/03-errata-description/index`
            - Added Section :doc:`/03-errata-description/esp32p4/gdma-axi-read-permission-registers-do-not-control-individual-peripherals`
   * - 2026-10-12
     - v1.4
     -  - :doc:`/01-chip-identification/index`
            - Added manufacturing code X ``J`` XX for chip revision v3.2 in Table "Chip Revision Identification by Chip Marking"
   * - 2026-07-10
     - v1.3
     -  - :doc:`/02-errata-summary/index`
            - Improved formatting
        - :doc:`/03-errata-description/index`
            - Added Section :doc:`/03-errata-description/shared/ecdsa-invalid-r-and-s-signature-accepted`
            - Added Section :doc:`/03-errata-description/shared/ecdsa-invalid-s-signature-accepted`
   * - 2026-04-20
     - v1.2
     -  - :doc:`/01-chip-identification/index`
            - Added information about chip revisions v3.2
        - :doc:`/03-errata-description/index`
            - In Section :doc:`/03-errata-description/esp32p4/secure-download-mode-flash-power-on-failure`, updated solution to "fixed in chip revision v3.2"
            - Added Section :doc:`/03-errata-description/esp32p4/device-hang-when-flash-power-on-sequence-runs-twice-with-rom-download-xpd-on-efuse`

.. list-table::
   :header-rows: 1
   :widths: 2 1 7

   * - Date
     - Version
     - Release Notes
   * - 2026-02-12
     - v1.1
     -  - :doc:`/01-chip-identification/index`
            - Added information about chip revisions v3.0 and v3.1
        - :doc:`/03-errata-description/index`
            - Added Section :doc:`/03-errata-description/esp32p4/load-access-fault-during-power-on-or-deepsleep-wakeup`
            - Added Section :doc:`/03-errata-description/esp32p4/unaligned-dma-read-operations-may-return-old-data-when-accessing-overlapping-addresses`
            - Added Section :doc:`/03-errata-description/esp32p4/data-errors-caused-by-asynchronous-timing-issues-in-the-mspi-address-overlap-detection-function`
            - Added Section :doc:`/03-errata-description/esp32p4/secure-boot-buffer-address-error-in-rom`
            - Added Section :doc:`/03-errata-description/esp32p4/output-regulators-cannot-generate-a-reliable-supply-when-peripheral-power-domain-is-off`
            - Added Section :doc:`/03-errata-description/esp32p4/mem-to-mem-channel0-permission-conflict-due-to-shared-transaction-ID`
            - Added Section :doc:`/03-errata-description/esp32p4/unauthorized-ahb-access-may-block-subsequent-psram-or-flash-transactions`
            - Added Section :doc:`/03-errata-description/esp32p4/secure-download-mode-flash-power-on-failure`
   * - 2025-07-08
     - v1.0
     - First release
