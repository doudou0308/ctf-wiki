---
title: AES 行移位手算
tags: [aes, shiftrows, 行移位]
category: crypto
triggers: [AES ShiftRows, InvShiftRows, AES 行移位, 逆行移位, 状态矩阵]
created: 2026-11-29
updated: 2026-11-29
sources: [https://doi.org/10.6028/NIST.FIPS.197-upd1]
---

# AES 行移位手算

## 输入状态

把 `00` 到 `0f` 这 16 个字节按列填入 4 × 4 状态矩阵。第一列是 `00 01 02 03`，第二列是 `04 05 06 07`。下面只演示行移位这一步。

```text
00 04 08 0c
01 05 09 0d
02 06 0a 0e
03 07 0b 0f
```

## ShiftRows

从第 0 行开始编号。第 0 行不动，第 1、2、3 行分别循环左移 1、2、3 格。第 1 行左移时，`01` 从行首绕到行尾，得到 `05 09 0d 01`。

```text
00 04 08 0c
05 09 0d 01
0a 0e 02 06
0f 03 07 0b
```

按列读回得到 `00 05 0a 0f 04 09 0e 03 08 0d 02 07 0c 01 06 0b`。

## InvShiftRows 验算

第 0 行不动，第 1、2、3 行分别循环右移 1、2、3 格。例如，第 3 行 `0f 03 07 0b` 右移 3 格，恢复成 `03 07 0b 0f`。四行都做完以后，按列读回应得到原来的 `00` 到 `0f`。

## 参考

- [NIST FIPS 197，§3.4、§5.1.2 和 §5.3.1](https://doi.org/10.6028/NIST.FIPS.197-upd1)
- 相关阅读：[[crypto/skill-modern-ciphers]]
