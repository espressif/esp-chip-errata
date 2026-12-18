[ECDSA_DS-900] ECDSA Verification Rejects Valid Signatures When ``R.x`` Is Greater Than or Equal to ``n``
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. only:: esp32p4

   .. tags::

      v1.3, v3.0, v3.1, v3.2

.. only:: esp32s31

   .. tags::

      v0.0

Description
^^^^^^^^^^^

ECDSA verification compares ``R.x`` with ``r`` without reducing ``R.x`` modulo the curve order ``n``. When ``R.x`` is greater than or equal to ``n`` and ``r`` equals ``R.x`` modulo ``n``, a valid signature is rejected. An invalid signature is not accepted. The private key is not leaked.

Workarounds
^^^^^^^^^^^

There is no workaround for this issue.

Solution
^^^^^^^^

To be fixed in the :bdg-warning:`next chip revision`.
