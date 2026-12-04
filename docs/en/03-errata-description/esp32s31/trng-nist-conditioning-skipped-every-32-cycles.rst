[RNG-891] NIST Conditioning Phase Is Skipped Every 32 RNG Clock Cycles
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. only:: esp32s31

   .. tags::

      v0.0

Description
^^^^^^^^^^^

Once every 32 RNG clock cycles, the NIST path skips the conditioning phase and outputs the raw noise-source data. NIST random numbers are still generated.

NIST SP 800-90B defines the conditioning component as optional, so NIST random numbers generated without conditioning can still be used. CRC random numbers are not affected by this issue.

Workarounds
^^^^^^^^^^^

No workaround is required.

Solution
^^^^^^^^

To be fixed in the :bdg-warning:`next chip revision`.
