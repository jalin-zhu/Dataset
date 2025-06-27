# Circuit Dataset

本数据集旨在为电子电路仿真、识别、教学等场景提供结构化的电路与元器件数据。数据集采用分层目录结构，涵盖了常见的经典电路、电子元器件及其符号等信息。

## 目录结构

- `circuit_dataset/`
  - `classic_circuitry/` 经典电路（如 DC-DC、运算放大器等）
  - `electronic_component/` 电子元器件（有源、无源等）
  - `symbol/` 元器件电路符号（SVG 格式）

### 示例

#### 1. 经典电路
- `classic_circuitry/DC-DC/buck.json`：降压型 DC-DC 转换器的结构化描述，包括引脚、拓扑、特性参数及模型方程。

#### 2. 电子元器件
- `electronic_component/active_components/display/LED/`：LED 相关元件（点阵、数码管等）的 JSON 描述。
- `electronic_component/passive_components/capacitors/`：各类电容器的结构化数据。

#### 3. 电路符号
- `symbol/resistors/resistor.svg`：电阻器符号。
- `symbol/source/voltage_source.svg`：电压源符号。

## 数据格式说明

- **电路/元件描述**：采用 JSON 格式，包含名称、类型、引脚、拓扑结构、特性参数、模型方程等。
- **符号**：采用 SVG 矢量图格式，便于可视化与编辑。

## 适用场景
- 电路仿真与建模
- 电路识别与自动化设计
- 教学与可视化

## 贡献与许可

如需贡献新电路或元器件数据，请遵循现有目录与数据格式规范。具体贡献方式与许可协议请联系项目维护者。
