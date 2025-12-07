# EHNA 核心概念与技术白皮书

[[EHNA-Overview]] | [[Technical-Architecture]] | [[Research-Foundation]] | [[Empirical-Data]]

## 核心定义与工程实现

### EHNA 引擎 (EHNA Engine)
**中文名称**: 易叙引擎  
**英文简称**: EHNA  
**核心定义**: 边缘混合式空间叙事感知引擎，以 EHNA 智能体为核心，支持多模态、跨域兼容、空间计算的开源框架

**工程实现特征**:
- **标准化协议**: 采用Protocol Buffers定义模型间通信格式
- **模块化设计**: 支持EHNA Agent、TSAS、MNIL、SNMP独立部署与集成

### 边缘混合式叙事智能体 (EHNA Agent)
**定义**: 运行于边缘设备的 AI 核心，结合预烘焙文本约束与 AI 动态生成，具备叙事、逻辑判定、多模态感知能力

**技术实现细节**:
```python
class EHNAAgent:
    def __init__(self, narrative_model, logic_model, baking_weight=0.6):
        self.narrative_model = narrative_model  # 叙事模型实例
        self.logic_model = logic_model          # 逻辑模型实例
        self.baking_weight = baking_weight      # 烘焙权重（可调0.3-0.8）
        
    def generate_narrative(self, scene_context, baking_constraints):
        # 融合预烘焙约束与动态生成
        constraint_score = self._calculate_constraint_match(baking_constraints)
        adaptation_score = self._calculate_scene_adaptation(scene_context)
        
        final_weight = self.baking_weight * constraint_score + \
                      (1 - self.baking_weight) * adaptation_score
        
        return self.narrative_model.generate(
            context=scene_context,
            constraints=baking_constraints,
            weight=final_weight
        )
```

### 文本化快照存档系统 (TSAS)
**定义**: 将游戏全状态（地图、背包、任务进度、角色关系、空间位置）编码为结构化文本，支持跨引擎导出/导入

**技术实现**:
- **JSON-LD标准化格式**: 支持语义化标签
- **跨引擎兼容性**: 计划支持Unity/Unreal/Godot适配插件

### 多模态叙事接口层 (MNIL)
**定义**: 适配文本、图像、音频、地理数据、空间传感器数据的统一接口，实现多模态输入与叙事生成联动

**融合逻辑实现**:
```python
class MNILAdapter:
    def process_multimodal_input(self, text, image=None, audio=None, gps=None):
        # 多模态数据解析与融合
        parsed_data = {
            'text': self._parse_text(text),
            'image': self._parse_image(image) if image else None,
            'audio': self._parse_audio(audio) if audio else None,
            'gps': self._map_gps_to_virtual(gps) if gps else None
        }
        
        # 基于SNMP协议的空间映射
        if gps:
            virtual_scene = self.snmp_mapper.map_to_virtual(gps)
            parsed_data['virtual_scene'] = virtual_scene
            
        return self._fuse_modalities(parsed_data)
```

### 空间-叙事映射协议 (SNMP)
**定义**: 定义虚拟叙事元素（任务、场景、NPC）与现实空间/地理坐标的映射规则，支撑 AR/空间计算场景

**技术标准**:
- **触发机制**: 基于地理围栏的事件触发
- **AR适配**: 计划支持主流AR设备（ARKit/ARCore）

## 关键技术术语与工程实现

### 文本状态烘焙 (Text State Baking)
**核心定义**: 类比 3D 游戏 "光照烘焙"，将文本游戏的 "核心固定信息" 提前编写并结构化存储，避免 AI 生成时偏离基础逻辑。

**工程实现细节**:
```json
// 三级标签体系结构
{
  "baking_core": {
    "world_view": "2114年太空殖民时代，人类与外星文明和平共处",
    "core_task": "守护虚拟空间站核心数据不被窃取"
  },
  "baking_mid": {
    "character": {
      "name": "舰长艾娃",
      "personality": ["冷静", "果断", "重视同伴"],
      "behavior_constraint": "不会主动攻击非敌对目标"
    },
    "space_rule": "空间站禁区（核心机房）需权限卡才能进入"
  },
  "baking_extend": {
    "branch_plot": ["救援被困船员", "调查异常信号"],
    "interaction_limit": "禁止生成违反太空安全公约的内容"
  }
}
```

**技术优势**:
- **叙事一致性**: 预烘焙约束有助于确保生成内容与基础逻辑匹配
- **生成效率**: 减少AI模型重新学习基础设定的计算开销

### 双模型分工 (Dual-Model Division)
**核心定义**: 将 AI 需求拆分为 "叙事生成" 与 "逻辑决策" 两类任务，分别由专用模型承担，平衡 "质量" 与 "速度"。

**技术实现方案**:
- **通信协议**: Protocol Buffers轻量级数据交换
- **优先级管理**: 支持多级优先级标识
- **冲突解决**: 逻辑优先策略，自动修正叙事偏差

### 文本化快照存档 (TSAS)
**核心定义**: 将游戏全状态编码为 "结构化文本 + 标签" 的快照文件，支持自然语言交互导出/导入，实现跨引擎、跨游戏复用。

**技术标准与兼容性**:
- **数据格式**: JSON-LD标准化，支持语义化查询
- **版本管理**: 计划实现快照版本兼容性检测机制

## 相关链接

- [[技术架构]] - 详细技术实现架构
- [[模型套餐]] - 分级硬件适配方案
- [[研究基础]] - 学术研究支撑
- [[开发指南]] - 开发者使用手册
