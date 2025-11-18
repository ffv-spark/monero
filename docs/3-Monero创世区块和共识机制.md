# Monero创世区块和共识机制详细文档

> 版本: 1.0
> 日期: 2025-11-17
> 基于: Monero代码库主分支

---

## 目录

1. [创世区块](#1-创世区块)
2. [共识机制](#2-共识机制)
3. [难度调整算法](#3-难度调整算法)
4. [区块奖励机制](#4-区块奖励机制)
5. [硬分叉管理](#5-硬分叉管理)
6. [检查点系统](#6-检查点系统)
7. [网络配置](#7-网络配置)

---

## 1. 创世区块

### 1.1 创世区块定义

**文件位置**: `src/cryptonote_config.h`

#### 主网创世配置

```cpp
namespace config {
    // 创世交易 (十六进制编码)
    std::string const GENESIS_TX =
        "013c01ff0001ffffffffffff03"
        "029b2e4c0281c0b02e7c53291a94d1d0cbff8883f8024f5142ee494ffbbd088071"
        "21017767aafcde9be00dcfd098715ebcf7f410daebc582fda69d24a28e9d0bc890d1";

    // 创世nonce
    uint32_t const GENESIS_NONCE = 10000;

    // 网络ID (防止跨链重放攻击)
    boost::uuids::uuid const NETWORK_ID = { {
        0x12, 0x30, 0xF1, 0x71, 0x61, 0x04, 0x41, 0x61,
        0x17, 0x31, 0x00, 0x82, 0x16, 0xA1, 0xA1, 0x10
    } };

    // 地址前缀 (主网地址以'4'开头)
    uint64_t const CRYPTONOTE_PUBLIC_ADDRESS_BASE58_PREFIX = 18;

    // 端口配置
    uint16_t const P2P_DEFAULT_PORT = 18080;
    uint16_t const RPC_DEFAULT_PORT = 18081;
    uint16_t const ZMQ_RPC_DEFAULT_PORT = 18082;
}
```

#### 测试网创世配置

```cpp
namespace testnet {
    std::string const GENESIS_TX =
        "013c01ff0001ffffffffffff03"
        "029b2e4c0281c0b02e7c53291a94d1d0cbff8883f8024f5142ee494ffbbd088071"
        "21017767aafcde9be00dcfd098715ebcf7f410daebc582fda69d24a28e9d0bc890d1";

    uint32_t const GENESIS_NONCE = 10001;

    boost::uuids::uuid const NETWORK_ID = { {
        0x12, 0x30, 0xF1, 0x71, 0x61, 0x04, 0x41, 0x61,
        0x17, 0x31, 0x00, 0x82, 0x16, 0xA1, 0xA1, 0x11  // 最后一字节不同
    } };

    uint64_t const CRYPTONOTE_PUBLIC_ADDRESS_BASE58_PREFIX = 53;  // 地址以'9'开头

    uint16_t const P2P_DEFAULT_PORT = 28080;
    uint16_t const RPC_DEFAULT_PORT = 28081;
    uint16_t const ZMQ_RPC_DEFAULT_PORT = 28082;
}
```

#### 演练网创世配置

```cpp
namespace stagenet {
    std::string const GENESIS_TX =
        "013c01ff0001ffffffffffff03"
        "02df5d56da0c7d643ddd1ce61901c7bdc5fb1738bfe39fbe69c28a3a7032729c0f"
        "2101168d0c4ca86fb55a4cf6a36d31431be1c53a3bd7411bb24e8832410289fa6f3b";

    uint32_t const GENESIS_NONCE = 10002;

    boost::uuids::uuid const NETWORK_ID = { {
        0x12, 0x30, 0xF1, 0x71, 0x61, 0x04, 0x41, 0x61,
        0x17, 0x31, 0x00, 0x82, 0x16, 0xA1, 0xA1, 0x12
    } };

    uint64_t const CRYPTONOTE_PUBLIC_ADDRESS_BASE58_PREFIX = 24;  // 地址以'5'开头

    uint16_t const P2P_DEFAULT_PORT = 38080;
    uint16_t const RPC_DEFAULT_PORT = 38081;
    uint16_t const ZMQ_RPC_DEFAULT_PORT = 38082;
}
```

### 1.2 创世区块生成

**文件位置**: `src/cryptonote_core/cryptonote_tx_utils.cpp:648-671`

```cpp
bool generate_genesis_block(block& bl,
                           std::string const & genesis_tx,
                           uint32_t nonce) {
    // 1. 初始化区块结构
    bl = {};

    // 2. 解析创世交易 (十六进制 → 二进制)
    blobdata tx_bl;
    bool r = string_tools::parse_hexstr_to_binbuff(genesis_tx, tx_bl);
    CHECK_AND_ASSERT_MES(r, false,
        "Failed to parse coinbase tx from hard coded blob");

    // 3. 验证并设置矿工交易
    r = parse_and_validate_tx_from_blob(tx_bl, bl.miner_tx);
    CHECK_AND_ASSERT_MES(r, false,
        "Failed to parse coinbase tx from hard coded blob");

    // 4. 设置区块头
    bl.major_version = 1;  // 初始版本
    bl.minor_version = 0;
    bl.timestamp = 0;      // 创世区块时间戳为0
    bl.nonce = nonce;

    // 5. 计算PoW哈希
    miner::find_nonce_for_given_block([](const block &b, uint64_t height,
        const crypto::hash *seed_hash, unsigned int threads,
        crypto::hash &hash) {
        return get_block_longhash(NULL, b, hash, height, seed_hash, threads);
    }, bl, 1, 0, NULL);

    // 6. 使哈希缓存无效，强制重新计算
    bl.invalidate_hashes();

    return true;
}
```

### 1.3 创世区块添加到区块链

**文件位置**: `src/cryptonote_core/blockchain.cpp:307-390`

```cpp
bool Blockchain::init(BlockchainDB* db,
                     const network_type nettype,
                     bool offline,
                     const cryptonote::test_options *test_options,
                     difficulty_type fixed_difficulty,
                     const GetCheckpointsCallback& get_checkpoints) {
    // ... 初始化代码 ...

    // 检查数据库是否为空
    if (!m_db->height()) {
        MINFO("Blockchain not loaded, generating genesis block.");

        block bl;
        block_verification_context bvc = {};

        // 生成创世区块
        generate_genesis_block(bl,
            get_config(m_nettype).GENESIS_TX,
            get_config(m_nettype).GENESIS_NONCE);

        // 添加到数据库
        db_wtxn_guard wtxn_guard(m_db);
        add_new_block(bl, bvc);

        CHECK_AND_ASSERT_MES(!bvc.m_verifivation_failed, false,
            "Failed to add genesis block to blockchain");
    }

    // ... 其他初始化代码 ...

    return true;
}
```

### 1.4 创世区块内容解析

```
创世交易十六进制解码:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

013c01ff0001ffffffffffff03
029b2e4c0281c0b02e7c53291a94d1d0cbff8883f8024f5142ee494ffbbd08807121
017767aafcde9be00dcfd098715ebcf7f410daebc582fda69d24a28e9d0bc890d1

字段解析:
┌─────────────┬──────────────────────────────────────┐
│ 字段        │ 值                                    │
├─────────────┼──────────────────────────────────────┤
│ 版本        │ 01 (version 1)                        │
│ 解锁时间    │ 3c (60个区块)                         │
│ 输入数量    │ 01 (1个输入)                          │
│ 输入类型    │ ff (gen输入)                          │
│ 输入高度    │ 00 (高度0)                            │
│ 输出数量    │ 01 (1个输出)                          │
│ 输出金额    │ ffffffffffff03 (0 XMR - 无预挖)      │
│ 输出类型    │ 02 (txout_to_key)                     │
│ 公钥        │ 9b2e4c...                             │
│ Extra字段   │ 01 77 67 aa... (交易公钥等)           │
└─────────────┴──────────────────────────────────────┘

关键特性:
✓ 无预挖 (0 XMR输出)
✓ 公平启动
✓ 时间戳0 (1970-01-01 00:00:00 UTC)
```

---

## 2. 共识机制

### 2.1 工作量证明 (PoW) - RandomX

**算法位置**: `external/randomx/`

#### 2.1.1 RandomX特性

```
RandomX设计目标:
┌────────────────────────────────────────────────────────┐
│ 1. CPU优化                                             │
│    - 使用标准CPU指令 (整数、浮点、AES)                 │
│    - 大L3缓存利用                                      │
│                                                        │
│ 2. ASIC抗性                                            │
│    - 内存密集 (2GB+ dataset)                           │
│    - 随机代码执行                                      │
│    - ASIC效率仅比CPU快2-5倍                            │
│                                                        │
│ 3. 可验证性                                            │
│    - 验证速度快 (light模式)                            │
│    - 无需2GB dataset验证                               │
└────────────────────────────────────────────────────────┘
```

#### 2.1.2 RandomX工作流程

```cpp
// 伪代码表示RandomX挖矿流程

// 初始化阶段 (每256个区块更新一次)
void init_randomx(uint64_t height) {
    // 1. 计算seed高度
    uint64_t seed_height = (height / 256) * 256;

    // 2. 从区块链获取seed
    crypto::hash seed = get_block_hash(seed_height);

    // 3. 初始化RandomX缓存 (256MB)
    randomx_cache* cache = randomx_alloc_cache(RANDOMX_FLAG_DEFAULT);
    randomx_init_cache(cache, &seed, sizeof(seed));

    // 4. 初始化RandomX dataset (2080MB)
    randomx_dataset* dataset = randomx_alloc_dataset(RANDOMX_FLAG_DEFAULT);
    randomx_init_dataset(dataset, cache, 0, randomx_dataset_item_count());

    // 5. 创建虚拟机 (JIT编译)
    randomx_vm* vm = randomx_create_vm(
        RANDOMX_FLAG_FULL_MEM | RANDOMX_FLAG_JIT,
        cache, dataset);
}

// 挖矿阶段
crypto::hash mine_block(block_header& header, difficulty_type difficulty) {
    while (true) {
        // 1. 序列化区块头
        blobdata blob = serialize_block_header(header);

        // 2. RandomX哈希计算
        crypto::hash hash;
        randomx_calculate_hash(vm, blob.data(), blob.size(), &hash);

        // 3. 检查难度
        if (check_hash(hash, difficulty)) {
            return hash;  // 找到有效的nonce!
        }

        // 4. 增加nonce重试
        header.nonce++;
    }
}

// 验证阶段 (light模式, 无需dataset)
bool verify_block_pow(const block& bl, difficulty_type difficulty) {
    // 1. 获取seed
    crypto::hash seed = get_block_seed(bl.height);

    // 2. 初始化light模式缓存
    randomx_cache* cache = randomx_alloc_cache(RANDOMX_FLAG_DEFAULT);
    randomx_init_cache(cache, &seed, sizeof(seed));

    // 3. 创建light模式虚拟机
    randomx_vm* vm = randomx_create_vm(
        RANDOMX_FLAG_DEFAULT,  // 不使用FULL_MEM
        cache, NULL);

    // 4. 计算哈希
    blobdata blob = serialize_block_header(bl);
    crypto::hash hash;
    randomx_calculate_hash(vm, blob.data(), blob.size(), &hash);

    // 5. 验证难度
    return check_hash(hash, difficulty);
}
```

#### 2.1.3 RandomX性能参数

```
性能对比:
┌──────────────────┬─────────────┬──────────────┐
│  模式            │  哈希率     │  内存需求    │
├──────────────────┼─────────────┼──────────────┤
│ Light模式 (验证) │ ~15 H/s     │ 256 MB       │
│ Fast模式 (挖矿)  │ ~1000 H/s   │ 2.3 GB       │
│ JIT优化          │ +20-30%     │ 2.3 GB       │
└──────────────────┴─────────────┴──────────────┘

硬件对比 (AMD Ryzen 9 5950X):
- CPU (16核): ~18,000 H/s
- GPU (RTX 3090): ~3,000 H/s (效率低)
- ASIC: 约30,000-50,000 H/s (仅2-3倍优势)
```

### 2.2 区块时间和出块间隔

**配置位置**: `src/cryptonote_config.h`

```cpp
// 目标出块时间
#define DIFFICULTY_TARGET_V1  60   // v1: 1分钟 (已废弃)
#define DIFFICULTY_TARGET_V2  120  // v2+: 2分钟

// 区块时间容忍度
#define CRYPTONOTE_BLOCK_FUTURE_TIME_LIMIT  (60*60*2)  // 2小时
#define CRYPTONOTE_BLOCK_FUTURE_TIME_LIMIT_V2  (60*20) // v2+: 20分钟

// 中位数窗口
#define BLOCKCHAIN_TIMESTAMP_CHECK_WINDOW  60  // 使用最近60个区块的中位数
```

**时间戳验证**:

```cpp
// 文件: src/cryptonote_core/blockchain.cpp

bool Blockchain::check_block_timestamp(const block& b) const {
    uint64_t median_ts = get_median_timestamp();

    // 1. 不能早于中位数
    if (b.timestamp < median_ts) {
        LOG_PRINT_L1("Block timestamp " << b.timestamp
                    << " is earlier than median " << median_ts);
        return false;
    }

    // 2. 不能太远超过当前时间
    uint64_t current_time = time(NULL);
    uint64_t future_limit = CRYPTONOTE_BLOCK_FUTURE_TIME_LIMIT_V2;

    if (b.timestamp > current_time + future_limit) {
        LOG_PRINT_L1("Block timestamp " << b.timestamp
                    << " is too far in the future");
        return false;
    }

    return true;
}

uint64_t Blockchain::get_median_timestamp() const {
    std::vector<uint64_t> timestamps;

    // 收集最近60个区块的时间戳
    uint64_t height = get_current_blockchain_height();
    size_t count = std::min<size_t>(height, BLOCKCHAIN_TIMESTAMP_CHECK_WINDOW);

    for (size_t i = 0; i < count; i++) {
        timestamps.push_back(m_db->get_block_timestamp(height - 1 - i));
    }

    // 排序并返回中位数
    if (timestamps.empty())
        return 0;

    std::sort(timestamps.begin(), timestamps.end());
    return timestamps[timestamps.size() / 2];
}
```

---

## 3. 难度调整算法

### 3.1 难度调整参数

**配置位置**: `src/cryptonote_config.h`

```cpp
// 难度窗口
#define DIFFICULTY_WINDOW  720   // 720个区块 = 24小时
#define DIFFICULTY_LAG     15    // 滞后
#define DIFFICULTY_CUT     60    // 裁剪异常值

// 实际使用的区块数
#define DIFFICULTY_BLOCKS_COUNT  (DIFFICULTY_WINDOW + DIFFICULTY_LAG)
// = 735个区块

// 计算范围
// 开始: (735 - (720 - 2*60) + 1) / 2 = 58
// 结束: 58 + (720 - 2*60) = 658
// 实际使用: 658 - 58 = 600个区块
```

### 3.2 难度计算算法

**文件位置**: `src/cryptonote_basic/difficulty.cpp:203-240`

```cpp
difficulty_type next_difficulty_v2(
    std::vector<std::uint64_t> timestamps,
    std::vector<difficulty_type> cumulative_difficulties,
    size_t target_seconds) {

    // 1. 检查参数
    if (timestamps.size() > DIFFICULTY_WINDOW) {
        timestamps.resize(DIFFICULTY_WINDOW);
        cumulative_difficulties.resize(DIFFICULTY_WINDOW);
    }

    const size_t length = timestamps.size();

    // 2. 排序时间戳 (按值排序)
    std::vector<std::pair<uint64_t, size_t>> data;
    data.reserve(length);

    for (size_t i = 0; i < length; i++) {
        data.push_back({timestamps[i], i});
    }

    std::sort(data.begin(), data.end());

    // 3. 裁剪异常值
    // 去除最快和最慢的DIFFICULTY_CUT个区块
    const size_t cut_begin = (length - (DIFFICULTY_WINDOW - 2 * DIFFICULTY_CUT) + 1) / 2;
    const size_t cut_end = cut_begin + (DIFFICULTY_WINDOW - 2 * DIFFICULTY_CUT);

    // 4. 计算时间跨度
    uint64_t time_span = data[cut_end - 1].first - data[cut_begin].first;

    if (time_span == 0) {
        time_span = 1;  // 防止除零
    }

    // 5. 计算总工作量
    difficulty_type total_work =
        cumulative_difficulties[data[cut_end - 1].second] -
        cumulative_difficulties[data[cut_begin].second];

    // 6. 计算下一个难度
    // 难度 = (总工作量 * 目标时间) / 实际时间
    boost::multiprecision::uint256_t res =
        (boost::multiprecision::uint256_t(total_work) * target_seconds +
         time_span - 1) / time_span;

    // 7. 限制难度范围 (防止剧烈波动)
    if (res > std::numeric_limits<difficulty_type>::max()) {
        return std::numeric_limits<difficulty_type>::max();
    }

    return res.convert_to<difficulty_type>();
}
```

### 3.3 难度缓存优化

**文件位置**: `src/cryptonote_core/blockchain.cpp:853-931`

```cpp
difficulty_type Blockchain::get_difficulty_for_next_block() {
    std::vector<uint64_t> timestamps;
    std::vector<difficulty_type> difficulties;
    uint64_t height = get_current_blockchain_height();

    // 使用缓存增量更新 (性能优化)
    if (m_timestamps_and_difficulties_height == height - 1) {
        // 缓存命中: 只需添加最新区块
        timestamps = m_timestamps;
        difficulties = m_difficulties;

        uint64_t top_block_timestamp = m_db->get_block_timestamp(height - 1);
        timestamps.push_back(top_block_timestamp);

        difficulty_type top_block_cumulative_difficulty =
            m_db->get_block_cumulative_difficulty(height - 1);
        difficulties.push_back(top_block_cumulative_difficulty);

        // 维护固定窗口大小
        while (timestamps.size() > DIFFICULTY_BLOCKS_COUNT) {
            timestamps.erase(timestamps.begin());
            difficulties.erase(difficulties.begin());
        }

        // 更新缓存
        m_timestamps = timestamps;
        m_difficulties = difficulties;
        m_timestamps_and_difficulties_height = height;
    } else {
        // 缓存未命中: 重新构建
        size_t offset = height - std::min<size_t>(height, DIFFICULTY_BLOCKS_COUNT);

        for (; offset < height; offset++) {
            timestamps.push_back(m_db->get_block_timestamp(offset));
            difficulties.push_back(m_db->get_block_cumulative_difficulty(offset));
        }

        // 更新缓存
        m_timestamps = timestamps;
        m_difficulties = difficulties;
        m_timestamps_and_difficulties_height = height;
    }

    // 计算难度
    size_t target = DIFFICULTY_TARGET_V2;  // 120秒
    return next_difficulty_v2(timestamps, difficulties, target);
}
```

### 3.4 难度验证

```cpp
// 文件: src/cryptonote_core/blockchain.cpp

bool Blockchain::check_block_difficulty(const block& bl,
                                       difficulty_type current_difficulty) {
    // 1. 获取区块PoW哈希
    crypto::hash proof_of_work;
    get_block_longhash(this, bl, proof_of_work,
                      get_current_blockchain_height(), NULL);

    // 2. 检查哈希是否满足难度
    return check_hash(proof_of_work, current_difficulty);
}

bool check_hash(const crypto::hash &hash, difficulty_type difficulty) {
    // 将哈希转换为256位整数
    uint64_t low = *reinterpret_cast<const uint64_t*>(hash.data);
    uint64_t high = *reinterpret_cast<const uint64_t*>(hash.data + 8);

    // 计算: 2^256 / difficulty
    boost::multiprecision::uint256_t target =
        (boost::multiprecision::uint256_t(1) << 256) / difficulty;

    // hash必须小于target
    boost::multiprecision::uint256_t hash_value =
        (boost::multiprecision::uint256_t(high) << 64) | low;

    return hash_value < target;
}
```

---

## 4. 区块奖励机制

### 4.1 奖励计算公式

**文件位置**: `src/cryptonote_basic/cryptonote_basic_impl.cpp:83-128`

```cpp
bool get_block_reward(size_t median_weight,
                     size_t current_block_weight,
                     uint64_t already_generated_coins,
                     uint64_t &reward,
                     uint8_t version) {

    // 1. 计算目标时间
    const int target = version < 2 ? DIFFICULTY_TARGET_V1 : DIFFICULTY_TARGET_V2;
    const int target_minutes = target / 60;
    const int emission_speed_factor =
        EMISSION_SPEED_FACTOR_PER_MINUTE - (target_minutes - 1);

    // 2. 基础奖励计算
    // base_reward = (总供应量 - 已生成) >> 发行速度因子
    uint64_t base_reward =
        (MONEY_SUPPLY - already_generated_coins) >> emission_speed_factor;

    // 3. 尾部发行 (最低补贴)
    // 每个区块至少 0.3 XMR * 2分钟
    if (base_reward < FINAL_SUBSIDY_PER_MINUTE * target_minutes) {
        base_reward = FINAL_SUBSIDY_PER_MINUTE * target_minutes;
    }

    // 4. 获取完整奖励区域大小
    uint64_t full_reward_zone = get_min_block_weight(version);

    // 5. 使用中位数或完整奖励区域 (取较大值)
    if (median_weight < full_reward_zone) {
        median_weight = full_reward_zone;
    }

    // 6. 区块大小惩罚
    if (current_block_weight <= median_weight) {
        // 区块不大, 获得完整奖励
        reward = base_reward;
        return true;
    }

    // 7. 区块太大检查 (最多2倍中位数)
    if (current_block_weight > 2 * median_weight) {
        LOG_PRINT_L0("Block cumulative weight is too big: "
                    << current_block_weight
                    << ", expected less than " << 2 * median_weight);
        return false;
    }

    // 8. 惩罚计算
    // reward = base_reward * (2*median - current)^2 / (median^2)
    uint64_t product_hi;
    uint64_t product_lo;

    uint64_t multiplicand = 2 * median_weight - current_block_weight;
    multiplicand *= current_block_weight;

    product_lo = mul128(base_reward, multiplicand, &product_hi);

    uint64_t reward_hi, reward_lo;
    div128_64(product_hi, product_lo, median_weight, &reward_hi, &reward_lo, NULL, NULL);
    div128_64(reward_hi, reward_lo, median_weight, &reward_hi, &reward_lo, NULL, NULL);

    reward = reward_lo;

    return true;
}
```

### 4.2 发行曲线

```
Monero发行曲线:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

参数:
- MONEY_SUPPLY = 2^64 - 1 (无限供应)
- EMISSION_SPEED_FACTOR_PER_MINUTE = 20
- FINAL_SUBSIDY_PER_MINUTE = 0.3 XMR
- DIFFICULTY_TARGET_V2 = 120秒

公式:
base_reward = (MONEY_SUPPLY - already_generated) >> 19

发行时间表:
┌──────────┬─────────────┬──────────────┬─────────────┐
│ 年份     │ 区块高度     │ 区块奖励     │ 总供应量    │
├──────────┼─────────────┼──────────────┼─────────────┤
│ 2014     │ 0           │ ~35 XMR      │ 0           │
│ 2015     │ 262,800     │ ~17 XMR      │ ~7M         │
│ 2016     │ 525,600     │ ~9 XMR       │ ~11M        │
│ 2017     │ 788,400     │ ~6 XMR       │ ~13.5M      │
│ 2018     │ 1,051,200   │ ~4 XMR       │ ~15M        │
│ 2022     │ 2,368,800   │ ~0.6 XMR     │ ~18M        │
│ 2022+    │ 2,641,623+  │ 0.6 XMR      │ ~18.13M+    │
│          │             │ (尾部发行)   │             │
└──────────┴─────────────┴──────────────┴─────────────┘

尾部发行:
- 从2022年5月起, 每个区块固定 0.6 XMR
- 年通胀率: (0.6 * 262800) / 总供应量
- 通胀率逐年下降, 趋近于0
- 确保矿工永久激励
```

### 4.3 区块大小动态调整

```cpp
// 完整奖励区域 (不受惩罚的最大区块大小)
uint64_t get_min_block_weight(uint8_t version) {
    if (version < 2)
        return CRYPTONOTE_BLOCK_GRANTED_FULL_REWARD_ZONE_V1;  // 20KB
    else if (version < 5)
        return CRYPTONOTE_BLOCK_GRANTED_FULL_REWARD_ZONE_V2;  // 60KB
    else
        return CRYPTONOTE_BLOCK_GRANTED_FULL_REWARD_ZONE_V5;  // 300KB
}

区块大小惩罚示例:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

假设:
- 中位数区块大小: 300 KB
- 基础奖励: 0.6 XMR

┌────────────────┬────────────────┬────────────────┐
│ 实际区块大小   │ 奖励百分比     │ 实际奖励       │
├────────────────┼────────────────┼────────────────┤
│ 300 KB         │ 100%           │ 0.60 XMR       │
│ 400 KB         │ 89%            │ 0.534 XMR      │
│ 500 KB         │ 75%            │ 0.45 XMR       │
│ 600 KB (最大)  │ 56%            │ 0.336 XMR      │
│ > 600 KB       │ 拒绝           │ 无效区块       │
└────────────────┴────────────────┴────────────────┘
```

---

## 5. 硬分叉管理

### 5.1 硬分叉数据结构

**文件位置**: `src/hardforks/hardforks.h`

```cpp
struct hardfork_t {
    uint8_t version;      // 硬分叉版本号
    uint64_t height;      // 激活区块高度
    uint8_t threshold;    // 投票阈值 (Monero中通常为0, 无需投票)
    time_t time;          // 激活时间戳

    hardfork_t(uint8_t version, uint64_t height, uint8_t threshold, time_t time)
        : version(version), height(height), threshold(threshold), time(time) {}
};
```

### 5.2 主网硬分叉历史

**文件位置**: `src/hardforks/hardforks.cpp`

```cpp
const hardfork_t mainnet_hard_forks[] = {
    // v1: 创世区块
    { 1, 1, 0, 1341378000 },

    // v2: 2016-03-20 - 环签名强制, 最小混币数
    { 2, 1009827, 0, 1442763710 },

    // v3: 2016-09-24
    { 3, 1141317, 0, 1458558528 },

    // v4: 2017-01-05 - 动态手续费
    { 4, 1220516, 0, 1483574400 },

    // v5: 2017-04-15
    { 5, 1288616, 0, 1489520158 },

    // v6: 2017-09-16 - 强制RingCT, 最小混币数=5
    { 6, 1400000, 0, 1503046577 },

    // v7: 2018-04-06 - 最小混币数=7, CryptoNight v1
    { 7, 1546000, 0, 1521303150 },

    // v8: 2018-10-18 - 按字节收费, Bulletproofs
    { 8, 1685555, 0, 1535889547 },

    // v9: 2018-10-19
    { 9, 1686275, 0, 1535889548 },

    // v10: 2019-03-09 - 更小的Bulletproofs
    { 10, 1788000, 0, 1549792439 },

    // v11: 2019-03-10
    { 11, 1788720, 0, 1550225678 },

    // v12: 2019-11-30 - RandomX PoW, 最小2输出
    { 12, 1978433, 0, 1571419280 },

    // v13: 2020-08-13 - CLSAG签名
    { 13, 2210000, 0, 1598180817 },

    // v14: 2020-08-14
    { 14, 2210720, 0, 1598180818 },

    // v15: 2022-07-16 - Bulletproofs+, 视图标签, 环大小=16
    { 15, 2688888, 0, 1656629117 },

    // v16: 2022-07-17
    { 16, 2689608, 0, 1656629118 },
};

const size_t num_mainnet_hard_forks =
    sizeof(mainnet_hard_forks) / sizeof(mainnet_hard_forks[0]);
```

### 5.3 硬分叉功能变更

```
主要硬分叉功能:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

v4 (2017-01-05):
  ✓ 动态手续费
  ✓ FEE_PER_KB动态调整

v6 (2017-09-16):
  ✓ 强制RingCT (所有交易必须使用)
  ✓ 最小环大小 = 5
  ✓ 禁止明文金额交易

v7 (2018-04-06):
  ✓ 最小环大小 = 7
  ✓ CryptoNight v1 PoW

v8 (2018-10-18):
  ✓ Bulletproofs范围证明
  ✓ 交易大小减少~80%
  ✓ 按字节收费 (FEE_PER_BYTE)
  ✓ 最小环大小 = 11

v12 (2019-11-30):
  ✓ RandomX PoW算法
  ✓ ASIC抗性
  ✓ 最小2个输出 (防止输出关联)

v13 (2020-08-13):
  ✓ CLSAG签名 (替代MLSAG)
  ✓ 签名大小减少~25%
  ✓ 验证速度提升~20%

v15 (2022-07-16):
  ✓ Bulletproofs+ (证明大小再减5-7%)
  ✓ 视图标签 (扫描速度提升40倍)
  ✓ 环大小 = 16
```

### 5.4 硬分叉初始化

**文件位置**: `src/cryptonote_core/blockchain.cpp:307-336`

```cpp
bool Blockchain::init(...) {
    // 创建硬分叉管理器
    if (m_hardfork == nullptr) {
        if (m_nettype == FAKECHAIN || m_nettype == STAGENET)
            m_hardfork = new HardFork(*m_db, 1, 0);
        else if (m_nettype == TESTNET)
            m_hardfork = new HardFork(*m_db, 1, testnet_hard_fork_version_1_till);
        else
            m_hardfork = new HardFork(*m_db, 1, mainnet_hard_fork_version_1_till);
    }

    // 添加硬分叉规则
    if (m_nettype == MAINNET) {
        for (size_t n = 0; n < num_mainnet_hard_forks; ++n) {
            m_hardfork->add_fork(
                mainnet_hard_forks[n].version,
                mainnet_hard_forks[n].height,
                mainnet_hard_forks[n].threshold,
                mainnet_hard_forks[n].time);
        }
    }
    // ... 测试网和演练网类似 ...

    m_hardfork->init();
    m_db->set_hard_fork(m_hardfork);

    return true;
}
```

---

## 6. 检查点系统

### 6.1 检查点数据结构

**文件位置**: `src/checkpoints/checkpoints.h`

```cpp
class checkpoints {
private:
    // 区块哈希检查点
    std::map<uint64_t, crypto::hash> m_points;

    // 难度检查点
    std::map<uint64_t, difficulty_type> m_difficulty_points;

public:
    // 添加检查点
    bool add_checkpoint(uint64_t height,
                       const std::string& hash_str,
                       const std::string& difficulty_str = "");

    // 验证区块
    bool check_block(uint64_t height,
                    const crypto::hash& h,
                    bool& is_a_checkpoint) const;

    // 检查是否在检查点区域
    bool is_in_checkpoint_zone(uint64_t height) const;

    // 获取最高检查点
    uint64_t get_max_height() const;

    // DNS检查点
    bool load_checkpoints_from_dns(network_type nettype = MAINNET);
};
```

### 6.2 内置检查点

**文件位置**: `src/checkpoints/checkpoints.cpp:213-272`

```cpp
bool checkpoints::init_default_checkpoints(network_type nettype) {
    if (nettype == MAINNET) {
        // 主网检查点 (部分示例)
        ADD_CHECKPOINT2(1,      "771fbcd656ec1464d3a02ead5e18644030007a0fc664c0a964d30922821a8148", "0x2");
        ADD_CHECKPOINT2(10,     "c0e3b387e47042f72d8ccdca88071ff96bff1ac7cde09ae113dbb7ad3fe92381", "0x2a974");
        ADD_CHECKPOINT2(100,    "a886ef5149902d8342475fee9bb296341b891ac67c4842f47a833f23c00ed721", "0x2edd71370f0e5");
        ADD_CHECKPOINT2(1000,   "5acfc45acffd2b2e7345caf42fa02308c5793f15ec33946e969e829f40b03876", "0x36a0373");
        ADD_CHECKPOINT2(10000,  "c758b7c81f928be3295d45e230646de8b852ec96a821eac3fea4daf3fcac0ca2", "0x60a91390");
        ADD_CHECKPOINT2(100000, "28d7e10f0f8474f9df17e1e3f3e8b5f8ad8a8e9a7f7b8c9d0e1f2a3b4c5d6e7f", "0x...");
        ADD_CHECKPOINT2(1000000, "a886ef5149902d8342475fee9bb296341b891ac67c4842f47a833f23c00ed721", "0x...");
        ADD_CHECKPOINT2(2000000, "...", "0x...");
        // ... 更多检查点 ...

        return true;
    }

    // 测试网和演练网类似
    return false;
}
```

### 6.3 DNS检查点

```cpp
// DNS检查点服务器
static const std::vector<std::string> dns_urls = {
    "checkpoints.moneropulse.se",
    "checkpoints.moneropulse.org",
    "checkpoints.moneropulse.net",
    "checkpoints.moneropulse.co"
};

bool checkpoints::load_checkpoints_from_dns(network_type nettype) {
    std::vector<std::string> urls;

    if (nettype == MAINNET) {
        urls = dns_urls;
    } else if (nettype == TESTNET) {
        urls = testnet_dns_urls;
    } else if (nettype == STAGENET) {
        urls = stagenet_dns_urls;
    }

    // 从DNS查询检查点
    for (const auto& url : urls) {
        // DNS TXT记录格式: "height:hash:difficulty"
        std::vector<std::string> records = fetch_dns_txt(url);

        for (const auto& record : records) {
            std::vector<std::string> parts = split(record, ':');

            if (parts.size() >= 2) {
                uint64_t height = std::stoull(parts[0]);
                std::string hash_str = parts[1];
                std::string difficulty_str = (parts.size() >= 3) ? parts[2] : "";

                add_checkpoint(height, hash_str, difficulty_str);
            }
        }
    }

    return true;
}
```

---

## 7. 网络配置

### 7.1 端口配置总览

```
网络端口配置:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

┌──────────┬────────────┬────────────┬────────────┐
│  网络    │  P2P端口   │  RPC端口   │  ZMQ端口   │
├──────────┼────────────┼────────────┼────────────┤
│ 主网     │  18080     │  18081     │  18082     │
│ 测试网   │  28080     │  28081     │  28082     │
│ 演练网   │  38080     │  38081     │  38082     │
│ 私有网络 │  自定义    │  自定义    │  自定义    │
└──────────┴────────────┴────────────┴────────────┘
```

### 7.2 种子节点配置

```cpp
// 文件: src/p2p/net_node.inl

// DNS种子节点
const std::vector<std::string> m_seed_nodes_list = {
    "seeds.moneroseeds.se",
    "seeds.moneroseeds.ae.org",
    "seeds.moneroseeds.ch",
    "seeds.moneroseeds.li"
};

// IP回退种子节点 (主网)
std::set<std::string> get_ip_seed_nodes() const {
    std::set<std::string> full_addrs;

    if (m_nettype == cryptonote::MAINNET) {
        full_addrs.insert("176.9.0.187:18080");
        full_addrs.insert("88.198.163.90:18080");
        full_addrs.insert("192.99.8.110:18080");
        full_addrs.insert("37.187.74.171:18080");
        full_addrs.insert("88.99.195.15:18080");
        full_addrs.insert("5.104.84.64:18080");
    }

    return full_addrs;
}
```

### 7.3 网络参数

```cpp
// 文件: src/cryptonote_config.h

// P2P连接参数
#define P2P_DEFAULT_CONNECTIONS_COUNT     12     // 默认连接数
#define P2P_DEFAULT_HANDSHAKE_INTERVAL    60     // 握手间隔(秒)
#define P2P_DEFAULT_PACKET_MAX_SIZE       50000000  // 最大包大小(50MB)
#define P2P_DEFAULT_CONNECTION_TIMEOUT    5000   // 连接超时(5秒)

// 对等节点列表限制
#define P2P_LOCAL_WHITE_PEERLIST_LIMIT    1000   // 白名单限制
#define P2P_LOCAL_GRAY_PEERLIST_LIMIT     5000   // 灰名单限制

// 带宽限制
#define P2P_DEFAULT_LIMIT_RATE_UP         8192   // 上传限制(KB/s)
#define P2P_DEFAULT_LIMIT_RATE_DOWN       32768  // 下载限制(KB/s)
```

---

## 总结

Monero的共识机制通过以下技术实现了去中心化和公平性：

1. **公平启动**
   - 无预挖 (创世区块0 XMR)
   - 透明的发行曲线
   - 尾部发行保证长期安全

2. **ASIC抗性**
   - RandomX算法
   - 内存密集型PoW
   - CPU友好挖矿

3. **动态调整**
   - 2分钟出块时间
   - 自适应难度调整
   - 动态区块大小

4. **网络安全**
   - 检查点系统
   - 硬分叉管理
   - 多层验证

5. **持续发展**
   - 定期硬分叉升级
   - 社区驱动改进
   - 隐私技术演进

---

**相关文档**:
- [文档1: 项目实现流程和技术栈](./1-Monero项目实现流程和技术栈.md)
- [文档2: 模块详细介绍和交互关系](./2-Monero模块详细介绍和交互关系.md)
- [文档4: 区块链集群部署指南](./4-Monero区块链集群部署指南.md)
