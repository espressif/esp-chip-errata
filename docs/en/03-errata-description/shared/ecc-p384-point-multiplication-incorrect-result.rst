[ECC-893] P-384 Point Multiplication Returns an Incorrect Result for Some Points
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. only:: esp32p4

   .. tags::

      v1.3, v3.0, v3.1, v3.2

.. only:: esp32s31

   .. tags::

      v0.0

Description
^^^^^^^^^^^

In P-384 mode, the ECC accelerator returns an incorrect result under certain corner conditions, but the operation still reports success. In that case, P-384 ECDH derives the wrong shared secret, so key agreement fails. P-384 ECDSA that uses this point multiplication also fails. No private-key leakage has been identified.

Workarounds
^^^^^^^^^^^

There is no workaround for this issue.

Solution
^^^^^^^^

To be fixed in the :bdg-warning:`next chip revision`.
