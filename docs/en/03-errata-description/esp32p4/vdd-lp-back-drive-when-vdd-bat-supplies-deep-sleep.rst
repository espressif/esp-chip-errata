[ANALOG-898] Back-Drive Voltage on VDD_LP When VDD_BAT Supplies Deep-sleep
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. only:: esp32p4

   .. tags::

      v3.0, v3.1, v3.2

Description
^^^^^^^^^^^

On chip revisions v3.0, v3.1, and v3.2, when VDD_BAT supplies the chip in Deep-sleep and VDD_LP is not powered, a back-drive voltage of about 2.5 V appears on VDD_LP. If VDD_LP shares its supply with other devices on the PCB, this voltage drives those devices and causes leakage current.

Workaround
^^^^^^^^^^

When using VDD_BAT, do not remove power from VDD_LP. Alternatively, do not connect VDD_LP to other power supplies, so there is no leakage path.

Solution
^^^^^^^^

.. only:: esp32p4

   To be fixed in the :bdg-warning:`next chip revision`.
