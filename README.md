# Taylor.v1.0 for Xteink X4 Classic

The source is a single patch against [CrossPoint Reader a7821a2](https://github.com/crosspoint-reader/crosspoint-reader/tree/a7821a29aa61677a0a768dd84dfc60a0404b74ff). The earlier three-item prototype is superseded. Do not install its binary. The requested Taylor.v1.0.bin is an X4 Classic application image. The build passed automated checks before export. Physical reader testing remains separate.

## Validation

GitHub Actions runs native C++17 tests, simulated device interaction, storage fault tests, sanitizers and a patch audit before compiling for ESP32-S3. The build receipt reports measured RAM and flash usage, image size, the chip check and SHA-256. The verification artifact contains the build log and receipt. The one-time firmware upload requires the exact tested patch and passing checks.

To inspect the sources, start in the repository root on a build host with Git, Python 3 and g++ installed.

```sh
git clone --no-checkout https://github.com/crosspoint-reader/crosspoint-reader.git upstream
git -C upstream checkout --detach a7821a29aa61677a0a768dd84dfc60a0404b74ff
git -C upstream apply --check --whitespace=error ../custom-x4c.patch
git -C upstream apply ../custom-x4c.patch
cd upstream
g++ -std=c++17 -Wall -Wextra -Wshadow -Wsign-compare -Werror -fconstexpr-ops-limit=80000000 tests/taylor.cpp -o /tmp/taylor-test
/tmp/taylor-test
python3 tests/screens.py
python3 tools/release.py --version v1.0 --index --base . --patch ../custom-x4c.patch
```

See USER_MANUAL.md in the patched tree for controls. The SD artwork, private library and user data are excluded. The original work is distributed under the [upstream license](https://github.com/crosspoint-reader/crosspoint-reader/blob/a7821a29aa61677a0a768dd84dfc60a0404b74ff/LICENSE).
