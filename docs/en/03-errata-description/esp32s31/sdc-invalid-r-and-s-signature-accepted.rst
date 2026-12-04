[SDC-892] SDC Incorrectly Accepts ECDSA Signatures with Invalid ``r`` and ``s`` Values
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. only:: esp32s31

   .. tags::

      v0.0

Description
^^^^^^^^^^^

When the Secure Debug Controller (SDC) verifies a certificate that contains the authorized public key and a recomputed ``cert_hash``/CRC, it incorrectly accepts an ECDSA signature with invalid ``r`` and ``s`` values ``{r = 0 or n, s = 0 or n}``.

As a result, SDC authentication can be bypassed using only the authorized public key in the certificate plaintext and an invalid ECDSA signature. The corresponding private key is not needed.

This issue has the same root cause as :doc:`/03-errata-description/shared/ecdsa-invalid-r-and-s-signature-accepted`.

Workarounds
^^^^^^^^^^^

If SDC is not used, burn the eFuse field ``EFUSE_SDC_ENA`` to ``2'b11`` to permanently disable SDC.

Solution
^^^^^^^^

To be fixed in the :bdg-warning:`next chip revision`.
