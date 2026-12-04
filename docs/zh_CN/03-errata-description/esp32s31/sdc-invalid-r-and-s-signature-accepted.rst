[SDC-892] SDC 异常接受包含无效 ``r`` 和 ``s`` 值的 ECDSA 签名
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. only:: esp32s31

   .. tags::

      v0.0

描述
^^^^

当安全调试控制器 (SDC) 校验证书时，如果证书包含已授权公钥和重新计算后的 ``cert_hash``/CRC，且 ECDSA 签名包含无效 ``r`` 和 ``s`` 值 ``{r = 0 或 n，s = 0 或 n}``，SDC 会错误接受该签名。

因此，仅使用证书明文中的已授权公钥和无效 ECDSA 签名即可绕过 SDC 认证，无需持有与该公钥对应的私钥。

该问题与 :doc:`/03-errata-description/shared/ecdsa-invalid-r-and-s-signature-accepted` 根因相同。

变通方法
^^^^^^^^

如果不使用 SDC，请将 eFuse 字段 ``EFUSE_SDC_ENA`` 烧写为 ``2'b11``，以永久禁用 SDC。

解决方案
^^^^^^^^

预计将在 :bdg-warning:`下个芯片版本` 中修复。
