# EHNA 技术架构白皮书

[[Core-Concepts]] | [[Model-Packages]] | [[Development-Guide]] | [[Empirical-Data]]

## 六层架构设计与工程实现

### 1. 预烘焙资源层
**核心功能**: 存储结构化核心资源  
**技术载体**: 结构化 JSON（三级标签体系）+ 本地资源库  
**工程实现**:
```python
class BakingResourceLayer:
    def __init__(self):
        self.core_constraints = {}    # 核心层：世界观/核心任务
        self.mid_constraints = {}     # 中间层：角色人设/空间规则
        self.extend_constraints = {}  # 扩展层：分支剧情/交互选项
        
    def load_baking_data(self, json_file):
        """加载预烘焙JSON数据"""
        with open(json_file, 'r', encoding='utf-8') as f:
            data = json.load(f)
            
        self.core_constraints = data.get('baking_core', {})
        self.mid_constraints = data.get('baking_mid', {})
        self.extend_constraints = data.get('baking_extend', {})
        
        return self.validate_constraints()
    
    def validate_constraints(self):
        """验证约束完整性"""
        required_fields = ['world_view', 'core_task']
        return all(field in self.core_constraints for field in required_fields)
```

**性能特点**: 快速加载预烘焙约束，支持大量规则存储

### 2. 多模态输入层
**核心功能**: 接收边缘设备输入  
**技术载体**: 跨平台传感器接口 + VLM 模型  
**工程实现**:
- **统一接口适配器**: 支持文本/图像/音频/地理数据标准化输入
- **实时数据流处理**: 基于异步IO的多模态数据并行处理
- **传感器融合算法**: 卡尔曼滤波优化多源数据一致性

**兼容性特点**: 支持主流移动设备传感器

### 3. 双模型计算层
**核心功能**: 叙事模型与逻辑模型分工计算  
**技术载体**: 轻量化大模型 + Ollama API  
**通信协议实现**:
```protobuf
syntax = "proto3";

message ModelRequest {
    enum RequestType {
        NARRATION_GENERATE = 0;
        LOGIC_JUDGE = 1;
        CONFLICT_RESOLVE = 2;
    }
    
    RequestType request_type = 1;
    string state_data = 2;           // TSAS格式状态文本
    string generate_instruction = 3; // 生成指令
    int32 priority = 4;              // 1-5级优先级
    float temperature = 5;           // 生成随机性（0.0-1.0）
}

message ModelResponse {
    bool success = 1;
    string generated_content = 2;
    string error_message = 3;
    int32 processing_time_ms = 4;    // 处理耗时
}
```

**性能特点**: 低延迟模型间通信，高效冲突解决机制

### 4. Agent 调度层
**核心功能**: 多智能体协同调度  
**技术载体**: 多智能体通信协议  
**调度算法**:
- **优先级调度**: 基于任务紧急度和资源需求的动态优先级分配
- **负载均衡**: 实时监控各Agent负载，智能分配计算任务
- **容错机制**: Agent故障自动检测与任务重分配

**调度特点**: 支持多并发Agent，动态任务分配

### 5. 跨域兼容层
**核心功能**: 数据格式转换与资源适配  
**技术载体**: 标准化数据协议 + 快照编码算法  
**适配器架构**:
```python
class CrossDomainAdapter:
    def __init__(self):
        self.unity_adapter = UnityTSASAdapter()
        self.unreal_adapter = UnrealTSASAdapter()
        self.godot_adapter = GodotTSASAdapter()
    
    def export_to_engine(self, tsas_data, target_engine):
        """导出TSAS快照到目标引擎"""
        adapter = self._get_adapter(target_engine)
        return adapter.export(tsas_data)
    
    def import_from_engine(self, engine_data, source_engine):
        """从源引擎导入数据为TSAS格式"""
        adapter = self._get_adapter(source_engine)
        return adapter.import_to_tsas(engine_data)
```

**兼容性特点**: 支持跨引擎数据转换

### 6. MCP 引擎核心层
**核心功能**: 硬件资源调度与模块协同  
**技术载体**: 跨平台 C++/Python 核心  
**资源管理**:
- **内存优化**: 智能缓存管理，支持动态内存分配
- **GPU加速**: CUDA/OpenCL支持，模型推理加速30-50%
- **能耗控制**: 基于使用场景的动态功耗管理

## 核心模块详细设计

### EHNA Agent 核心
**架构特征**: 模块化设计，支持热插拔部署

**本地 Agent**:
- **玩家交互模块**: 支持自然语言理解
- **多模态解析器**: 支持实时图像/音频流处理
- **快照管理器**: 自动版本控制，支持增量更新

**服务器 Agent**:
- **分布式同步**: 基于Raft协议的状态一致性保证
- **多人协同**: 支持多玩家实时交互
- **数据持久化**: 支持MySQL/PostgreSQL/Redis多存储后端

**空间 Agent**:
- **AR场景适配**: 支持ARKit/ARCore
- **地理围栏触发**: 基于GPS的事件触发
- **空间计算**: 支持SLAM技术

### TSAS 快照系统
**技术标准**: JSON-LD语义化格式，支持SPARQL查询

**编码算法**:
```python
class TSASEncoder:
    def encode_game_state(self, game_objects, relationships, tasks):
        """编码游戏状态为TSAS格式"""
        tsas_document = {
            "@context": "https://ehna.dev/tsas/v1.0",
            "@type": "GameSnapshot",
            "version": "1.0",
            "timestamp": datetime.now().isoformat(),
            "game_objects": self._encode_objects(game_objects),
            "relationships": self._encode_relationships(relationships),
            "tasks": self._encode_tasks(tasks),
            "spatial_data": self._encode_spatial_data()
        }
        return json.dumps(tsas_document, ensure_ascii=False, indent=2)
```

**性能特点**: 高效的快照编码和解码机制

### MNIL 多模态接口
**统一接口规范**:
- **文本接口**: 支持Markdown/纯文本，字符编码自动检测
- **图像接口**: 支持JPEG/PNG/WebP，最大分辨率4K
- **音频接口**: 支持MP3/WAV/FLAC，采样率16-48kHz
- **地理接口**: 支持WGS84坐标，精度0.0001度

**融合算法**: 基于注意力机制的多模态特征融合

## 系统性能与可扩展性

### 可扩展性设计
- **水平扩展**: 支持多实例部署，负载均衡自动分配
- **垂直扩展**: 模块化架构，支持硬件资源动态扩容
- **插件系统**: 标准接口规范，第三方插件热插拔支持

## 相关链接

- [[核心概念]] - 技术概念详细说明
- [[模型套餐]] - 硬件适配与性能优化
- [[研究基础]] - 学术理论与实证研究
- [[开发指南]] - 开发者使用手册
- [[实证数据]] - 完整性能测试数据