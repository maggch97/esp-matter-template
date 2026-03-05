# ESP Matter Template

ESP-Matter 项目模板，用于快速创建基于 [ESP-IDF](https://github.com/espressif/esp-idf) + [ESP-Matter](https://github.com/espressif/esp-matter) 的 Matter 智能家居设备固件。

## 使用模板

1. 基于此模板创建新仓库（GitHub 上点 "Use this template"，或手动复制）
2. 修改 `CMakeLists.txt` 中的 `project(...)` 名称
3. 在 `main/app_main.cpp` 中创建你的 endpoint（参考 TODO 注释）
4. 按需修改 `sdkconfig.defaults`

## 项目结构

```
├── CMakeLists.txt              # 项目级 CMake 配置
├── idf.sh                      # 编译辅助脚本
├── sdkconfig.defaults          # Matter 必需的默认配置
├── partitions.csv              # OTA 分区表
└── main/
    ├── CMakeLists.txt          # 组件级 CMake 配置
    ├── idf_component.yml       # 组件依赖（esp_matter, button）
    ├── app_main.cpp            # 主程序入口
    └── app_priv.h              # 私有头文件及工具宏
```

## 前置要求

- macOS / Linux
- [ESP-IDF v5.4.1](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/get-started/)
- Homebrew（macOS）: `brew install cmake ninja dfu-util ccache`

## 编译

```bash
# 设置目标芯片
./idf.sh set-target esp32s3

# 编译
./idf.sh build

# 擦除 flash + 烧录 + 监视器
./idf.sh erase-flash
./idf.sh flash monitor
```

> 修改 `sdkconfig.defaults` 后需要重新生成配置：
> ```bash
> rm sdkconfig
> ./idf.sh set-target esp32s3
> ```

## 模板内置配置

`sdkconfig.defaults` 已包含 Matter 运行所需的关键配置：

- BLE (NimBLE) 配网
- HKDF mbedTLS 支持
- 自定义 OTA 分区表
- IPv6 地址数量（支持多 fabric）
- FreeRTOS 定时器栈加大（支持 ScheduleLambda）
- Chip Shell 调试控制台

## 默认配对信息

- 配对码: **20202021**
- Discriminator: **3840**

## 许可证

Public Domain (CC0)
