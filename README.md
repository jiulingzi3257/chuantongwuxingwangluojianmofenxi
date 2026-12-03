### 语言说明 / Language Note
**本仓库文档主体为简体中文（方便国内用户阅读），关键声明、核心术语均提供中英双语对照，符合数字人文领域国际协作规范。**
**The documentation in this repository is primarily in Simplified Chinese for accessibility to domestic researchers, with bilingual key statements and core terminology aligned with international collaboration standards in digital humanities.**

## 介绍:
**以传世原典《尚书・周书・洪范》为依据，用现代网络科学方法论活化华夏轴心文化体系核心 - 传统五行这一传统五节点 20 加权有向边多层属性动态关系模型知识结构化整理的古籍数字化知识工程开源基础研究，已采取 cc0-1.0 开源**
**Based on the ancient classic "Shang Shu" and "Zhou Shu" of the Confucian classics, using modern network science methodology to revitalize the core of the Chinese axis culture system - the traditional five elements - this traditional five-node 20 weighted directed edge multi-layer attribute dynamic relationship model knowledge structureized digitalization of ancient books digital knowledge engineering open-source basic research has adopted cc0-1.0 open source.**
## 定位：本开源项目践行马克思主义基本原理同中华优秀传统文化相结合重大论断，面向国家古籍数字化工程需求，以阴阳五行、干支、八卦为华夏轴心传统系统思维载体，依托网络科学、Python 数据工程、古汉语 NLP 技术，完成传统典籍知识结构化、可计算建模，属于数字人文跨学科实证研究开源底座，采用 CC-0 协议完全开放。
**This open-source project adheres to the major assertion of integrating the fundamental principles of Marxism with China's fine traditional culture. It is oriented towards the demands of the national ancient books digitalization project, taking Yin-Yang, Five Elements, Heavenly Stems and Branches, and the Eight Trigrams as the traditional systems thinking carriers of the Chinese axis. Relying on network science, Python data engineering, and ancient Chinese NLP technology, it completes the structuring and computable modeling of traditional classic knowledge. It belongs to the open-source foundation for interdisciplinary empirical research in digital humanities and is fully open under the CC-0 license.**


**中文NLP领域，以及知识工程方面、古籍数字化方面在传统五行、易图学方向存在明显的结构性数据空白与方法论错配。**
**现有资源要么是零散的文本摘录，要么是未经文献校验的二手整理，缺乏一套有古籍出处、经过人工审计、可直接用于 NLP 任务的结构化知识图谱；方法论长期错配，易形成误解。
而本项目从《尚书·洪范》《春秋繁露》等传世原典出发，遵循《网络科学导论》的基础规范，先以 5 节点（木火土金水）、20 条加权有向边的最小可复现骨架立住本体口径；二维宽表标注模板持续扩充，完整一维长表尚未发布，模板条目数不等同于已建模节点数，尝试为这一空白提供第一块可复现的数据底座。
In the field of Chinese NLP, as well as in knowledge engineering and the digitization of ancient books, there are obvious structural data gaps and methodological mismatches in the directions of traditional Five Elements and I Ching Graph Theory (Yi Tu Xue,Here 'graph' refers both to the traditional Yijing diagrams (e.g., Xiantian tu) and to graph-theoretic modeling). The existing resources are either scattered text excerpts or second-hand compilations without literature verification. There is a lack of a structured knowledge graph with ancient book sources, manually audited, and directly applicable to NLP tasks. Methodology has long been mismatched, which can easily lead to misunderstandings. Starting from transmitted classics such as the Hongfan chapter of the Shangshu and the Chunqiu Fanlu, and following the basic norms of Introduction to Network Science, this project initially establishes a minimal reproducible skeleton of 5 nodes (Wood/Fire/Earth/Metal/Water) and 20 weighted directed edges; the two-dimensional annotation template keeps expanding, while the full one-dimensional long table is not yet released, so template entry counts are not treated as modeled nodes.**

**本项目全程遵循《网络科学导论》的学术基准与规范标准，不涉及吉凶推断、个人命运、娱乐命理等具体事件预测，旨在为华夏轴心文化知识体系核心的易学文化现代化研究、古籍知识结构化整理、中医藏象系统动力学分析提供一套跨学科的开源知识工程底座框架。This project strictly adheres to the academic standards and norms of "Introduction to Network Science". It does not involve specific event predictions such as auspicious or inauspicious judgments, personal fate, or entertainment astrology. Its aim is to provide a cross-disciplinary open-source knowledge engineering framework for the modernization research of the core Yi culture knowledge system, the structuring of ancient books' knowledge, and the dynamic analysis of the TCM zang-xing system.**

## 项目核心任务：解构中华传统多层关联系统（自然万物类象、藏象生理、人格认知、民俗决策体系），构建加权有向多层异质网络，提供标准化节点标注、关系权重标定、拓扑验证、AI 训诂工具链（规划方向：当前仅 README 示例代码，非已交付流水线），为古籍活化、本土心理建模、中医系统动力学、传统文化大模型语义锚定提供标准化行业通识数据集与代码框架。
**Core task of the project: Deconstruct the multi-layered interconnection system of traditional Chinese culture (natural phenomena, internal organ physiology, personality cognition, folk decision-making system), construct a weighted directed multi-layer heterogeneous network, provide a complete tool chain for standardizing node labeling, relationship weight calibration, topological verification, and AI interpretation, and offer standardized industry general data sets and code frameworks for the activation of ancient books, the establishment of local psychological models, the system dynamics of traditional Chinese medicine, and the semantic anchoring of traditional culture large models.**
## 核心目标：通过 Python 或 gephi 协同工作流可视化量化建模，解构传统五行的中华轴心文化体系（自然万物类象、藏象系统、动态人格认知、民俗决策体系），构建加权有向多层异质网络，提供标准化节点标注、关系权重标定、拓扑验证、AI 训诂工具链（规划方向：设计中的工具链，非已交付实现），为古籍活化、本土心理建模、中医藏象系统的动力学机制、传统文化大模型语义锚定提供标准化数据集与代码框架。
**Core objective Through the visualization and quantitative modeling of collaborative workflows in Python or gephi, deconstruct the traditional Chinese axis cultural system of the Five Elements (the natural image of all things, the Tibetan image system, dynamic personality cognition, and the folk custom decision-making system), and construct a weighted directed multi-layer heterogeneous network. It provides a full-process toolchain including standardized node annotation, relationship weight calibration, topological verification, AI exegesis, offering standardized datasets and code frameworks for the activation of ancient books, local psychological modeling, the dynamic mechanism of the traditional Chinese medicine Zangxiang system, and the semantic anchoring of large models of traditional culture**

1. Build an initial machine-readable ontology draft of the Five Elements, recorded as a working note from the annotation process; this is not a claim of first-in-field discovery.
2. Test the open topological hypothesis: whether the five-node, 20-weighted-directed-edge skeleton shows any core-periphery or community structure. At this stage only descriptive statistics of the K5 complete graph have been reproduced; core-periphery, community and small-world claims are not yet empirically supported.
3. By establishing a mathematical model of the dynamic mechanism of the Five Elements network, it supports subsequent cross-text mining of Chinese nlp, machine learning and large models of ancient Chinese.
4. Provide knowledge engineering underlying data and correct methodological support for the digitization of core ancient books, knowledge graph construction, and AI explainability research of the core cultural systems of the Huaxia axis such as  I Ching Graph Theory (Yitu Xue) and Xiangshu School.
**This project applies network science methods to conduct quantitative modeling of classical Chinese correlative thought, with a focus on the Five Phases (Wuxing五行) system originating from the Chinese Axial Age. The modeling framework covers the full system of categorical correspondence (万物类象 wanwu leixiang), as well as ancient Chinese spatial orientation and temporal classification systems, all reconstructed from pre-modern textual sources.**
**本项目基于网络科学构建了《周易》（《易经》）系统的动态网络模型，旨在解构中国轴心时代哲学的内在逻辑。该建模框架不仅限于《周易》，还涵盖了五行（五行，Five Phases）和指南针传统中更广泛的分类对应系统（万物类象，wanwu leixiang）.**

**Peers from digital humanities, network science, Sinology, and philosophy are warmly welcomed to contribute suggestions, critiques, or collaborations.**
**我们热烈欢迎来自数字人文、网络科学、汉学和哲学领域的同行提出建议、批评或合作。**

## 核心特色
1. **跨学科融合**：网络科学方法论 + 传统五行/罗盘体系 + Python数据工程； 
2. **分层节点设计**：核心节点（五行：金木水火土）+ 多层属性节点（万物类象），通过标点/空格分隔复杂属性，适配网络建模；
3. **渐进式实操路径**：从基础网络验证 → 多层嵌套字典构建 → 八卦万物类象预演 → AI模型API接入
4. 支持调整关系边权重、拓展关系节点，接入不同AI模型训练。

## 数据目录
[五行万物类象表-3b874189 (2).xlsx](五行万物类象表-3b874189%20(2).xlsx)
五行体系标注基准样例表

[八卦万物类象.pdf](八卦万物类象.pdf)

> **基础骨架模型 / Minimal skeleton**：5 节点（木火土金水）+ 20 条加权有向边的 nodes、edges 两表（Gephi / NetworkX 可直接导入）同时保留于本仓库根目录（`五行基础模型-万物nodes.xlsx`、`五行基础模型edges类象关系表.xlsx`）与 Gitee 主仓库 `项目数据/` 目录。
> The minimal skeleton (5 nodes / 20 weighted directed edges; importable to Gephi/NetworkX) is kept at the repository root here (`五行基础模型-万物nodes.xlsx`, `五行基础模型edges类象关系表.xlsx`) and under `项目数据/` in the Gitee main repository (link at the bottom).

## 节点、关系数据来源 / Sources

### （1）有传世原典回标的建模出处 / Cited sources backing current edges
《尚书·周书·洪范》；汉·董仲舒《春秋繁露》（卷十·五行对；卷十一·五行之义；卷十三·五行相生·五行相胜·五行顺逆·治水五行；卷十四·治乱五行·五行变数·五行五事）；隋·萧吉《五行大义》。相生、相克两类边已回标《春秋繁露·五行相生》《五行相胜》；相泄、相耗两类边出处待考，暂留白。

### （2）参考书目与待训诂材料 / Reference readings, not yet cited as edge sources
先秦·汉佚名《黄帝内经》（《素问》《金匮真言论》《阴阳应象大论》《灵兰秘典论》《六节藏象论》《五藏生》《五藏别论》《经脉别论》《脏气法时论》《宣明五气论》《玉机真藏论》《天元纪大论》《五运行大论》《气交变大论》《至真要大论》《灵枢·本神》《经脉》等）为中医藏象方向参考，尚未逐条回标为建模边出处。

### （3）命理术数类参考材料 / Folk and divination reference readings
民俗 / 术数参考材料，不进入当前建模边与权重依据：
郑同《御定子平》

宋·徐子平、徐升《渊海子平》

清·沈孝瞻《子平真诠》

清·雷明夏《子平管见》

明·张楠《神峰通考》

民国·韦千里《千里命稿》

宋·京图《滴天髓》

清·任铁樵《滴天髓·阐微》

民国·袁树珊《命理探原》

明·廖中《五行精纪》

辽·耶律淳《星命总括》

清·佚名《星平会海》

清·余春台《穷通宝鉴》

明·万民英《三命通会》

清·隐溪居士《奇门遁甲元灵经》

三国·蜀·诸葛亮《奇门遁甲统宗大全》 《奇门遁甲秘笈大全》

清·野鹤老人《增删卜易》（六爻方面对关系边权重的看法）等多部碎片化古籍。以上术数书目仅作文化背景参考，不作为当前网络关系边或权重的出处依据。
## 核心数据说明
### 1.五行万物类象表-3b874189 (2).xlsx （wuxing_nodes.xlsx）
为适配非技术背景标注人员作业习惯，采用二维宽表作为人工标注模板，完整记录节点名称、类型、所属维度（S=天/D=地/R=人）、异文、文献出处等全量属性，是全项目标注口径统一与质量校验的基准。

数据结构：首行为列标题，第二行为五行核心节点，多层属性通过全角标点分隔；标注完成后经自动化脚本转换为标准三元组格式，用于后续网络建模。
​
2. 基础关系边权重表
当前已录入五行生克泄耗共20条核心基础关系及初始权重，对应《尚书·周书·洪范》等传世文献的经典表述；其余衍生关系、跨文本关联关系，将通过最短路径算法、跨文献语义计量与古汉语大模型辅助训诂相结合的方式逐步挖掘补充。

基础骨架文件（Gitee 主仓库 `项目数据/`）：`五行基础模型-万物nodes.xlsx`（列：Id, Label, Iswuxingcore, 维度, wuxing label, wuxing Id）与 `五行基础模型edges类象关系表.xlsx`（列：Source, Target, Type=Directed, Kind, Id, Label, Weight；相生 +1.0 / 相克 -0.5 / 相泄 -0.8 / 相耗 -1.0）。

文献出处口径（无征不信 / exegesis-first）：相生 5 条回标《春秋繁露·五行相生》（Weight=+1.0），相克 5 条回标《春秋繁露·五行相胜》（Weight=-0.5）；相泄 5 条（-0.8）、相耗 5 条（-1.0）共 10 条暂仅标注关系类型编号，待找到可靠传世原典出处后逐条补入 Label，不以后人附会预支。Only edges backed by verifiable transmitted-source citations carry a Label citation; relation types without a confirmed source remain blank rather than retrofitted. 完整一维长表 nodes.csv / edges.csv 仍在人工标注迭代中，暂未发布。

（规划方向，当前尚未实现）核心拓扑结构后续可通过决策树、K近邻、随机森林等算法开展鲁棒性验证，校验网络结构稳定性；现阶段未运行上述算法，不产出对应指标。

### 七、 核心发现与待实证的假设
![输入图片说明](screenshot_225648.png)
**本项目以华夏轴心文化底层系统认知范式（五行体系）为研究对象，将“传统五行是否具备核心-边缘多层属性动态网络拓扑结构”列为待检验假设（hypothesis）。当前公开的最小骨架（5 节点 / 20 条加权有向边）尚不足以证实该结构；核心-边缘、小世界等结论须在补充有传世出处的实体关系、并完成拓扑指标与随机图基准对照后再行给出。**
**This project takes the five-element system as the underlying cognition paradigm and treats “whether it forms a core-periphery multi-layer network topology” as a hypothesis to be tested. The current minimal skeleton (5 nodes / 20 weighted directed edges) does not yet provide evidence for core-periphery structure; such conclusions require evidence-based edge expansion plus metric testing against a random-graph baseline.**

该理论发现核心价值可从四个层面入手： 一、范式价值：从“还原论”到“系统论”的跨越

过去两千年，五行主要被当作哲学概念或占卜工具，长期被还原论思维排斥在科学话语之外。本项目提出一个**待检验命题（而非已证明结论）**：五行可能不是五个孤立标签，而是由生克泄耗关系边权重连接、并可附加多层属性（S/D/R 维度列当前待补）的有向关系系统；其是否呈现核心-边缘结构、是否存在度分布异质性（幂律），须由度分布与相关统计指标检验，当前不作断言。现阶段公开物为**中国传统五行五节点、20 条基础加权有向边的最小可复现骨架**，先为“古系统思维可否计算化”提供一个可复现的小样本底座；“东方智慧只能定性、不能定量”这一判断是否成立，留待扩边后的实证检验回答，本阶段不下定论。

二、网络科学价值：待检验的“小世界 / 异质网络”研究方向

现代网络科学通常研究社交网络、生物网络、互联网等。待检验方向：五行体系能否作为一个非西方、独立起源的网络科学案例。**复算事实（见《骨架拓扑复算说明.md》，networkx 3.6.1 实跑）**：当前 5 节点最小骨架的无向投影为完全图 K5，有向总度序列 [8,8,8,8,8] 全相同（正则图、无度异质性），聚类系数与传递性均为 1.0、平均路径长度为 1.0——这些数值是完全图与 n=5 的数学必然，**不构成小世界证据，也不存在“约 3 步可达”的实测路径**。小世界判据（高聚类 + 相对随机图基准的短路径）须在补充有传世出处的实体关系、节点数显著扩大后，对照 WS 等随机图基准重新计算。天、地、人（S/D/R）三维异质分布是规划中的多层 / 异质网络方向；当前 nodes 表“维度”列尚为空，暂不构成现成的异质数据集。

三、方法论价值：为古籍活化提供“知识结构化”的元框架

当前古籍数字化多停留在影像扫描和文本标引层面，缺乏对知识内在逻辑的建模。在标注实践中先行整理出五行类象的可机读本体初稿（Ontology draft，尚未数据清洗），为后续知识图谱构建、AI 训练、跨文本挖掘提供初步数据底座；此处为标注工作中的具身整理记录，不主张领域首创。这一方向回应古籍数字化“知识结构化”的需求。

**四、跨学科价值：连接人文、社科与自然科学的桥梁**

· 本土心理学：我基于本次将五行的建模，回归其作为“**关系模型**”本质，对其本土人格研究中“**五行人格理论**”的扩展与延伸，为中医五态人格、大五人格等提供了动态演化的计算框架，可以开发比九型人格更具文化根基的人格测评工具。 
· 复杂系统医学（规划方向）：基于“五脏-五志-五气”的对应关系，未来可探索藏象学说的网络动力学建模；是否满足小世界判据须另行检验，现阶段仅为方法设想，不预设结论。

· AI可解释性：我的节点表为大语言模型理解中华传统概念（如“仁—木—肝—怒”）提供了结构化的语义锚点，有助于减少AI的“幻觉”和偏见。 
更具体落地方向可参考主仓库 `项目数据/` 内的模拟网络建模分析素材；需说明：这些素材由二维表开展模拟网络分析得到，是对整体模型的结构性估测，仅供参考，不构成对核心架构的实测数据分析。

·**The minimal skeleton (5 nodes / 20 weighted directed edges) operationalizes the Five Phases as a weighted directed graph for further testing. Whether it exhibits a distinct core-periphery structure or small-world properties remains a hypothesis: the current K5-like projection and regular degree sequence do not by themselves demonstrate core-periphery or small-world topology, which must be reassessed after evidence-based edge expansion against a random-graph baseline. The framework may support follow-up work in digital humanities, computational linguistics, and the history of systems thought.**

## 核心流程实操
### 步骤 1：核心体系教学可视化生成

基于《尚书·周书·洪范》标注样例，生成五行核心网络的动态交互可视化网页，用于原理教学演示与基础拓扑验证。

依赖安装：

       python -m pip install networkx pyvis pandas openpyxl numpy
       
输出结果：可交互HTML动态网页，直观展示五行生克泄耗核心拓扑关系，适配教学讲解、项目演示场景。

[五行核心基础网络框架.py](五行核心基础网络框架.py)


后续计划：
Subsequent Plans

步骤 2：构建多层嵌套字典
Step 2: Construct multi-level nested dictionaries

Parse the node table based on pandas to generate multi-level nested dictionaries adapted for network analysis (layered by dimension-node-attribute).
基于pandas解析节点表，生成适配网络分析的多层嵌套字典（按维度 - 节点 - 属性分层）

步骤 3：利用邵雍八卦万物类象进行本地预演：
Step 3: Conduct local pre-simulation by applying Shao Yong's Eight Trigrams analogous in appearance of All Things:

Preparation for installing Python libraries:
安装准备：
      
      pip install scikit-learn python-louvain

步骤 4：接入AI模型：
Step 4: Integrate AI model
开发建议：
Development suggestions:

可借用doubao-seed-1-6-thinking-250615、doubao-pro-32k大模型
Borrowable doubao-seed-1-6-thinking-250615、doubao-pro-32k large model

调用API示例(python)：
Example of calling API:

     pip install volcenginesdkarkruntime

official example:
官方示例：

     from volcenginesdkarkruntime import Ark
     client = Ark(api_key="your_api_key")
     response = client.chat.completions.create(model="your_endpoint_id", messages=[{"role": "user", "content": "分析网络拓扑结构..."}])

 完整版:
**Example of calling API in the full version:**

```python
# 1. 导入依赖库
from volcenginesdkarkruntime import Ark
from volcenginesdkarkruntime.errors import ArkError
import json  # 可选：若需要结构化输出时使用

# 2. 初始化Ark客户端（核心配置）
def init_ark_client(api_key: str):
    """初始化Ark客户端"""
    try:
        client = Ark(api_key=api_key)
        return client
    except Exception as e:
        print(f"客户端初始化失败：{str(e)}")
        return None

# 3. 构造拓扑分析的Prompt（结合你的预处理结果）
def build_topology_analysis_prompt():
    """结合节点表清洗、社区发现/随机森林/决策树预演结果，构造精准Prompt（请根据实际数据替换示例中的占位符内容）"""
    # 格式占位示例（下列字段值均为虚构样例，非任何实测结果，须替换为真实数据）：预处理后的关键信息（你实际的节点/算法结果）
    preprocess_info = {
        "节点表维度": ["维度编号", "关系节点名", "属性列1", "属性列2"],
        "社区发现结果": "共识别出3个核心社区，社区1包含节点A/B/C，社区2包含节点D/E...",
        "随机森林预演结论": "节点属性X对拓扑连接权重的特征重要性达0.85",
        "决策树预演结论": "节点关系判定的核心分裂条件为属性Y>0.7"
    }
    # 构造用户指令（明确分析目标）
    prompt = f"""
    基于以下预处理后的网络拓扑数据和本地算法预演结果，完成以下分析：
    1. 预处理信息：{json.dumps(preprocess_info, ensure_ascii=False, indent=2)}
    2. 分析要求：
       - 解读社区发现结果对应的拓扑结构特征；
       - 结合随机森林的特征重要性，分析节点属性对拓扑连接的影响；
       - 基于决策树结论，给出拓扑关系判定的简化规则；
       - 总结该网络拓扑的核心特点和潜在优化方向。
    """
    return prompt

# 4. 核心调用逻辑
def analyze_network_topology(api_key: str, endpoint_id: str):
    """调用Ark API分析网络拓扑结构"""
    # 初始化客户端
    client = init_ark_client(api_key)
    if not client:
        return
    # 构造请求消息
    messages = [
        {"role": "user", "content": build_topology_analysis_prompt()}
    ]
    try:
        # 调用Chat Completions API
        response = client.chat.completions.create(
            model=endpoint_id,  # 你的方舟模型端点ID
            messages=messages,
            temperature=0.3,   # 低随机性，保证分析结果稳定
            max_tokens=2000     # 按需调整输出长度
        )
        # 解析响应结果
        analysis_result = response.choices[0].message.content
        print("=== 网络拓扑分析结果 ===")
        print(analysis_result)
        return analysis_result
    except ArkError as e:
        # 捕获方舟API专属异常
        print(f"API调用失败（ArkError）：错误码={e.code}，错误信息={e.message}")
    except Exception as e:
        # 捕获其他通用异常
        print(f"API调用异常：{str(e)}")

# 5. 执行调用（替换为你的实际配置）
if __name__ == "__main__":
    # 替换为你的真实API Key和Endpoint ID（火山方舟控制台获取）
    YOUR_API_KEY = "your_api_key"
    YOUR_ENDPOINT_ID = "your_endpoint_id"
    # 执行分析
    analyze_network_topology(YOUR_API_KEY, YOUR_ENDPOINT_ID)
```

## 关键说明
1.  配置替换： **your_api_key**：从火山引擎方舟控制台获取的 API 密钥（注意保密，不要硬编码到代码仓库）；**your_endpoint_id**：你部署的模型端点 ID（需先在方舟控制台完成模型部署）。
2. Prompt 优化： 示例中**preprocess_info**是占位符，需替换为你实际清洗后的节点表、社区发现 / 随机森林 / 决策树的输出结果；  分析要求可根据需求调整（比如增加「拓扑漏洞分析」「节点重要性排序」等）。
3. 工程化建议： ◦ API Key 建议通过环境变量注入（而非硬编码），例如**os.getenv("ARK_API_KEY")**； ◦ 若节点表数据量较大，可先提炼核心结论（而非全量传入），避免 Prompt 过长； 可增加响应结果的持久化（如写入文件 / 数据库），方便后续复用。
4. 异常处理： 代码中捕获了ArkError（Ark API 专属异常）和通用异常，可根据实际需求扩展错误重试、告警等逻辑。
## 扩展场景（可选）
如果需要将本地预处理的节点表数据（CSV/Excel）直接传入 API，可在**preprocess_info**中补充数据样例（或文件链接），例如：
    
    import pandas as pd
    node_df = pd.read_csv("清洗后的节点表.csv")
    preprocess_info["节点表样例"] = node_df.head(10).to_dict(orient="records")  # 传入前10行样例

## 项目依赖：
数据处理	pandas、numpy
网络建模	networkx
可视化	matplotlib（可自选）、seaborn（可自选）、pyvis
深度学习：	DGL、PyTorch Geometric（预留，当前未使用）
全网检索与对接：requests、openai-python  （可自选）  
古汉语大模型-AI太炎

知乎开放数据平台：https://developer.zhihu.com

DeepSeek开放数据平台：https://platform.deepseek.com/usage

火山引擎开放数据平台：https://www.volcengine.com/product/doubao

火山引擎开放数据平台相关 API 文档：http://api.volcengine.com/api-docs/view?action=AddGraphTables&version=2025-08-15&serviceCode=graph

国内学术，核心资料，想深入了解者请走主仓库镜像：https://gitee.com/intellectualdisability-of-jun-sen/chuantongwuxingwangluojianmofenxi


**欢迎各位同行提出建议、交流协作。国际同行可通过 GitHub Issues 提交英文反馈，我会以中文+简短英文回复。**
**International peers are welcome to submit feedback, bug reports, or collaboration inquiries via GitHub Issues. I will respond in English or bilingual format. For longer discussions related to classical text exegesis or network modeling methodology, feel free to reference the node and edge tables at the repository root (五行基础模型-万物nodes.xlsx, 五行基础模型edges类象关系表.xlsx), or open GitHub Discussions for in-depth methodology.**

## 早期笔记与参考资料 / Early Notes & References

> 以下文件为早期整理稿、教学材料或 AI 辅助文献综述初稿，仅供背景参考；除骨架两表与框架脚本外，均不作为当前模型的实证依据。

- [Gephi 保姆级指南：古籍活化工程网络科学](Gephi保姆级指南：古籍活化工程网络科学.docx) —— 本地 Gephi 安装与操作笔记
- [五行通篇新义](五行通篇新义.docx) —— 早期个人议论文
- [基于图论与藏象系统对传统五行动态关系模型构建](基于图论与藏象系统对传统五行动态关系模型构建.pdf) —— AI 辅助文献综述初稿，观点待人工核验
- [传统五行理论网络建模分析与落地应用](传统五行理论网络建模分析与落地应用.pdf) —— AI 辅助文献综述初稿，观点待人工核验
- [传统五行网络建模分析与落地应用](传统五行网络建模分析与落地应用.pdf) —— AI 辅助文献综述初稿，观点待人工核验
- [早期易学研究笔记截图](mmexport1778593065798.jpg) —— 早期学习阶段笔记

### 开源协议 / Open Source License

**This project is open-sourced under the [CC0-1.0 Open Source License], and you are free to use, modify, and distribute the resources of this project in accordance with the terms of the license.**
**本项目采用 [CC0-1.0开源协议] 开源，您可遵循协议条款自由使用、修改和分发本项目资源。**
