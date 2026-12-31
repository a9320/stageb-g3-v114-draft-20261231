# CHUNKS_MANIFEST · givegpt.rar · base64 分块（11 块）

**目标文件**：`givegpt.rar`，62280 字节，SHA-256 `a11e85ebd12833ec3aae4da443ab02cd86964b95604d1a640cb6913862b8a3fb`。
**拼法**：按 part01 → part11 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 83040 个字符的 base64 串；`base64.b64decode(...)` 后应为 62280 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `39abdf17efc6a3da276619c00ac613c21258392e556d44b371a4ad3580f107c7` | 6000 | `6af99fadef90ec6d284f6c3687fcbedb58b7a5c80feb0c1a472a977dac91870c` |
| `part02.txt` | 8000 | `70a4d1f17cbb0fa12f84fae1f3643aa7eead20cbce58163f91f1977b699ab14d` | 6000 | `19f5c42e37aaf750e7eb939d69713e11cc697abd9266976787ddf86d468496a6` |
| `part03.txt` | 8000 | `c8a1e0e9557f4cca7a59ef0eeef574a8e7395a0d3ab89632b1df77e24b48d280` | 6000 | `545056bceca0720a2613c14c459b88f24200b634ed9476b5b83949439f658afe` |
| `part04.txt` | 8000 | `c541efcd8c68536b7ceacca864f7d8023d1d7453aa34327507f54a92bea2df92` | 6000 | `0025720e3d93f97115253eff653462fd2a6b104d8f182d368a7c4dcddc3caf34` |
| `part05.txt` | 8000 | `f09d8d9e25cab70ba4ea928e0da4b0d7a5591390f56b18293699ba929623afc6` | 6000 | `2b3e8c2f324afec4a004adce6cda0705c91b55e7d143f490de73aceac6328e3a` |
| `part06.txt` | 8000 | `97a937ae18d23c0268c6f2eac6c50186d06bf1c83ab6607ca30f595058f86a4b` | 6000 | `b324a889df654f34015cc727980e13d5dbef5ce7c3f5d520eaeae57fd5c3231a` |
| `part07.txt` | 8000 | `91c382bf27413979b758ff84cd052e8e60ca44db47e28051e1449c0710501565` | 6000 | `b03a59b97c01eb53f54990667ebb045cadcc6e42378250d10651506551f6b2b0` |
| `part08.txt` | 8000 | `81eecf2f2ca40821eff12e8790981b7a12e8cee9acb91fbda0a5053affd5f122` | 6000 | `ce53174e224fc959f541957d52fd988ee1c67c266d5a9488338e2c89e2cadfbb` |
| `part09.txt` | 8000 | `3a6458e6215374a22c1c0487eccf55b17c26845fb56cbfdd7443508171e7bd3a` | 6000 | `d9efb113c596162633883a97fb1ff8035467ed22da6e1cea89fed8909f717fc8` |
| `part10.txt` | 8000 | `7211c016146e94e9f3fa4826b798083ead1a10a1751b7400bdd5d56b60583588` | 6000 | `0d6d7a4a9e53ded9188b00b86dd5a90a3e6b1fd757da4b528b04f7a46ffd422d` |
| `part11.txt` | 3040 | `7fb00f0f3a17c30478315ab31e1cf6e5febf21b7f66b6ade0b199e99fd726921` | 2280 | `2d1f577c2831f96c05d3a10629843c574a6db85d28bff5c6920e58ea756154b6` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "39abdf17efc6a3da276619c00ac613c21258392e556d44b371a4ad3580f107c7", "decoded_bytes": 6000, "decoded_sha256": "6af99fadef90ec6d284f6c3687fcbedb58b7a5c80feb0c1a472a977dac91870c"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "70a4d1f17cbb0fa12f84fae1f3643aa7eead20cbce58163f91f1977b699ab14d", "decoded_bytes": 6000, "decoded_sha256": "19f5c42e37aaf750e7eb939d69713e11cc697abd9266976787ddf86d468496a6"}, {"part": "part03.txt", "chars": 8000, "text_sha256": "c8a1e0e9557f4cca7a59ef0eeef574a8e7395a0d3ab89632b1df77e24b48d280", "decoded_bytes": 6000, "decoded_sha256": "545056bceca0720a2613c14c459b88f24200b634ed9476b5b83949439f658afe"}, {"part": "part04.txt", "chars": 8000, "text_sha256": "c541efcd8c68536b7ceacca864f7d8023d1d7453aa34327507f54a92bea2df92", "decoded_bytes": 6000, "decoded_sha256": "0025720e3d93f97115253eff653462fd2a6b104d8f182d368a7c4dcddc3caf34"}, {"part": "part05.txt", "chars": 8000, "text_sha256": "f09d8d9e25cab70ba4ea928e0da4b0d7a5591390f56b18293699ba929623afc6", "decoded_bytes": 6000, "decoded_sha256": "2b3e8c2f324afec4a004adce6cda0705c91b55e7d143f490de73aceac6328e3a"}, {"part": "part06.txt", "chars": 8000, "text_sha256": "97a937ae18d23c0268c6f2eac6c50186d06bf1c83ab6607ca30f595058f86a4b", "decoded_bytes": 6000, "decoded_sha256": "b324a889df654f34015cc727980e13d5dbef5ce7c3f5d520eaeae57fd5c3231a"}, {"part": "part07.txt", "chars": 8000, "text_sha256": "91c382bf27413979b758ff84cd052e8e60ca44db47e28051e1449c0710501565", "decoded_bytes": 6000, "decoded_sha256": "b03a59b97c01eb53f54990667ebb045cadcc6e42378250d10651506551f6b2b0"}, {"part": "part08.txt", "chars": 8000, "text_sha256": "81eecf2f2ca40821eff12e8790981b7a12e8cee9acb91fbda0a5053affd5f122", "decoded_bytes": 6000, "decoded_sha256": "ce53174e224fc959f541957d52fd988ee1c67c266d5a9488338e2c89e2cadfbb"}, {"part": "part09.txt", "chars": 8000, "text_sha256": "3a6458e6215374a22c1c0487eccf55b17c26845fb56cbfdd7443508171e7bd3a", "decoded_bytes": 6000, "decoded_sha256": "d9efb113c596162633883a97fb1ff8035467ed22da6e1cea89fed8909f717fc8"}, {"part": "part10.txt", "chars": 8000, "text_sha256": "7211c016146e94e9f3fa4826b798083ead1a10a1751b7400bdd5d56b60583588", "decoded_bytes": 6000, "decoded_sha256": "0d6d7a4a9e53ded9188b00b86dd5a90a3e6b1fd757da4b528b04f7a46ffd422d"}, {"part": "part11.txt", "chars": 3040, "text_sha256": "7fb00f0f3a17c30478315ab31e1cf6e5febf21b7f66b6ade0b199e99fd726921", "decoded_bytes": 2280, "decoded_sha256": "2d1f577c2831f96c05d3a10629843c574a6db85d28bff5c6920e58ea756154b6"}]
```

