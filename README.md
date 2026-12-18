# Buck24_12

基于 LMR51420XDDCR 的同步降压电源，设计目标为 24 V 输入、12 V / 1 A 输出。原理图版本为 Rev A，PCB 为双层板，板厚 1.6 mm。

## 打开工程

下载或克隆完整仓库，在 KiCad 中打开 [Buck24_12.kicad_pro](Buck24_12.kicad_pro)。工程通过 `${KIPRJMOD}` 引用本地元件库，请保留以下文件的相对位置。

| 文件 | 用途 |
| --- | --- |
| [Buck24_12.kicad_sch](Buck24_12.kicad_sch) | 电源原理图 |
| [Buck24_12.kicad_pcb](Buck24_12.kicad_pcb) | PCB 布局与布线 |
| [Buck.kicad_sym](Buck.kicad_sym) 和 [sym-lib-table](sym-lib-table) | 原理图符号库及索引 |
| [Buck.pretty](Buck.pretty/) 和 [fp-lib-table](fp-lib-table) | PCB 封装库及索引 |

## 接口

| 接口 | 用途 | 1 脚 | 2 脚 |
| --- | --- | --- | --- |
| J1 | 输入 | VIN24 | GND |
| J2 | 输出 | OUT12 | GND |

电压、电流为工程标注的设计目标。仓库未附实测记录。
