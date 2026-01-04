# MetaNodeSwap 合约技术方案

## 摘要

MetaNodeSwap 是一套基于 Solidity（0.8.24）的去中心化交易协议合约集合，采用“单区间（tickLower～tickUpper）池 + 回调收款”的 AMM 模型，提供建池/初始化、流动性头寸（NFT）管理、交易路由与链上报价能力。该实现参考 Uniswap V3 的核心思路（CREATE2 可预测地址、精确输入/输出、回调付款），同时对跨 tick 的撮合与多 position 记账做了简化，以降低实现复杂度并便于教学/实验验证。

目标读者：产品/业务方、前端/后端、合约开发、测试与运维同学。

## 项目背景

- 业务背景：为 DEX 场景提供链上“建池 + 交易 + 做市（LP）+ 手续费分配”的基础能力，便于前端快速搭建 Swap 与 LP 页面，并支持脚本/索引服务枚举所有池子与交易对。
- 关联诉求：
  - 交易：支持精确输入/精确输出，提供滑点保护。
  - 做市：LP 可注入/移除流动性，并领取本金与手续费；以 NFT 表达头寸归属与权限控制。
  - 可观测：前端可枚举交易对与池子列表，展示价格、tick、流动性等状态。
  - 可集成：统一通过 PoolManager 路由获取池子地址，便于 Router/PositionManager/前端一致定位池子。
- 业务价值（技术视角）：
  - 用可预测地址的池子（CREATE2）降低集成与索引成本。
  - 用回调收款模式减少代币托管与中间态，提高可组合性。
  - 提供链上 quote 接口，便于前端直接展示预估成交量与所需输入。

## 目标

- 在同一套合约中完成“建池-初始化-做市-交易-领取手续费”的闭环能力，支持 DEX MVP 上线与端到端演示。
- 将池子定位能力标准化为 (tokenIn, tokenOut, index) 或 (token0, token1, index)，让 Router 与 PositionManager 可在无需额外配置的情况下完成池子交互。
- 提供面向前端/索引的可枚举数据入口（交易对列表与全量池子信息），降低前端展示与链下索引实现复杂度。

## 非目标

- 不实现 Uniswap V3 的“跨多个 tick 的多步撮合”和“多区间流动性曲线”，当前 Pool 为单区间简化模型。
- 不提供协议层手续费（feeProtocol）与治理/费率开关等复杂经济系统能力（当前 PoolInfo.feeProtocol 固定为 0）。
- 不提供多跳路径（tokenA→tokenB→tokenC）的自动路由；Router 当前只在同一 tokenIn/tokenOut 下按 indexPath 尝试多个池子。
- 不包含链下服务（撮合、风控、索引、监控告警）与前端 UI 的实现细节。

## 名词解释

- Pool：交易池，维护价格（sqrtPriceX96/tick）、流动性（liquidity）与手续费增长（feeGrowthGlobal*X128），提供 mint/burn/collect/swap。
- Factory：池子工厂，负责 CREATE2 部署 Pool，并以 (token0, token1) → pool[] 索引池子。
- PoolManager：在 Factory 基础上扩展“建池并初始化价格”以及“枚举交易对/全量池子”能力。
- PositionManager：头寸管理器，使用 ERC721 NFT 代表 LP 头寸，封装 mint/burn/collect，并在 mintCallback 中支付资金。
- SwapRouter：交换路由器，封装精确输入/输出交易，并在 swapCallback 中支付资金；支持 quote。
- tick / sqrtPriceX96：价格表达方式，sqrtPriceX96 为 Q64.96 定点数的 sqrt(price)。
- index：同一交易对下，用于区分不同参数（tickLower/tickUpper/fee）创建出的多个 Pool 的序号。
- 回调收款：Pool 在 mint/swap 中先计算应收数量，再回调调用方要求其把 token 转入 Pool，Pool 再校验余额变化。

## 总体设计

### 竞品调研

对标对象（行业标杆）：Uniswap V3（CLMM）。

- Uniswap V3 优势：
  - 跨 tick 多步撮合，价格曲线精确且资本效率高。
  - position 按 tick 区间精细化记账，手续费分配严谨。
  - 路由与周边生态成熟（SDK、索引、分析工具）。
- 本项目优势（相对 Uniswap V3）：
  - 单区间池与简化状态减少实现复杂度，更易理解与快速迭代。
  - PoolManager 暴露链上可枚举数据结构，前端无需复杂索引即可展示池子列表。
  - Router 内置 quote（通过 revert 回传）便于前端快速获得预估值。
- 本项目劣势/限制：
  - 单步计算不支持跨 tick，无法反映真实 CLMM 的价格推进过程。
  - Pool 内 position 记账按 address 聚合，PositionManager 以“快照切片”的方式映射到多个 NFT，精度与可扩展性不如 V3 原生 position 模型。

### 流程模型

#### 1) 建池与初始化（PoolManager）

```mermaid
flowchart TD
  A["调用 PoolManager.createAndInitializePoolIfNecessary"] --> B{"token0 < token1 ?"}
  B -- 否 --> X["revert"]
  B -- 是 --> C["Factory.createPool / CREATE2 部署或复用"]
  C --> D{"Pool.sqrtPriceX96 == 0 ?"}
  D -- 否 --> E["返回 poolAddress"]
  D -- 是 --> F["Pool.initialize(sqrtPriceX96)"]
  F --> G{"该交易对 pools 长度是否为 1 ?"}
  G -- 是 --> H["pairs.push(token0, token1)"]
  G -- 否 --> E
  H --> E

```

关键实现参考：
```solidity
    /// @notice 如果池子不存在则创建，并在未初始化价格时完成初始化
    /// @dev 流程：
    /// 1) 调用 Factory.createPool（幂等：如果已存在相同参数池子则直接返回旧地址）
    /// 2) 若池子 sqrtPriceX96==0，则调用 initialize 设置初始价格，并在首次创建该交易对时记录到 pairs
    /// @param params token0/token1 必须满足 token0 < token1（与本项目的约定一致）
    function createAndInitializePoolIfNecessary(
        CreateAndInitializeParams calldata params
    ) external payable override returns (address poolAddress) {
        // 约束 token0/token1 的排序，避免同一交易对用两种顺序写入导致数据分裂
        require(
            params.token0 < params.token1,
            "token0 must be less than token1"
        );

        // 创建（或复用）Pool：tickLower/tickUpper/fee 决定同一交易对下不同池子
        poolAddress = this.createPool(
            params.token0,
            params.token1,
            params.tickLower,
            params.tickUpper,
            params.fee
        );

        IPool pool = IPool(poolAddress);

        // 读取该交易对当前 pools 数组长度
        // - 若本次是第一次创建该交易对的池子，则创建后长度为 1
        // - 若已存在池子，则长度 >= 1
        uint256 index = pools[pool.token0()][pool.token1()].length;

        // 新创建的池子（或尚未初始化价格的池子）需要初始化价格
        // 该项目用 sqrtPriceX96==0 作为“未初始化”的标记
        if (pool.sqrtPriceX96() == 0) {
            // 初始化价格会同时约束价格必须落在 [tickLower, tickUpper) 区间内（见 Pool.initialize）
            pool.initialize(params.sqrtPriceX96);

            if (index == 1) {
                // 如果是第一次添加该交易对，需要记录到 pairs，便于后续 getAllPools 枚举
                pairs.push(
                    Pair({token0: pool.token0(), token1: pool.token1()})
                );
            }
        }
    }
}
```

```solidity
    function createPool(
        address tokenA,
        address tokenB,
        int24 tickLower,
        int24 tickUpper,
        uint24 fee
    ) external override returns (address pool) {
        // token 必须不同
        require(tokenA != tokenB, "IDENTICAL_ADDRESSES");

        // 将 tokenA/tokenB 规范化为 token0/token1（按地址排序）
        address token0;
        address token1;

        (token0, token1) = sortToken(tokenA, tokenB);

        // 取出该交易对当前所有已存在的 Pool
        address[] memory existingPools = pools[token0][token1];

        // 如果已存在相同 (tickLower, tickUpper, fee) 的 Pool，则直接返回已存在的地址（幂等）
        for (uint256 i = 0; i < existingPools.length; i++) {
            IPool currentPool = IPool(existingPools[i]);

            if (
                currentPool.tickLower() == tickLower &&
                currentPool.tickUpper() == tickUpper &&
                currentPool.fee() == fee
            ) {
                return existingPools[i];
            }
        }

        // 将本次创建 Pool 所需的参数写入 storage，供 Pool 构造函数读取
        // 注意：不是通过 `new Pool(token0, token1, ...)` 传参，原因是 CREATE2 的地址与 initcode 有关，
        // 若构造函数参数参与编码，会导致地址不可预测/不可复现
        parameters = Parameters(
            address(this),
            token0,
            token1,
            tickLower,
            tickUpper,
            fee
        );

        // CREATE2 的 salt：同一交易对 + 同一区间 + 同一费率 => 同一个 salt => 同一个地址
        // 这样链下可用相同规则预测 Pool 地址
        bytes32 salt = keccak256(
            abi.encode(token0, token1, tickLower, tickUpper, fee)
        );

        // 使用 CREATE2 部署 Pool（salt 固定 -> 地址确定）
        pool = address(new Pool{salt: salt}());

        // 保存新创建的 Pool（index = existingPools.length）
        pools[token0][token1].push(pool);

        // 清理临时参数，避免被后续创建误用
        delete parameters;

        // 触发事件，便于前端/索引服务获取新 Pool 信息
        emit PoolCreated(
            token0,
            token1,
            uint32(existingPools.length),
            tickLower,
            tickUpper,
            fee,
            pool
        );
    }
}
```

```solidity
    function initialize(uint160 sqrtPriceX96_) external override {
        // 价格只能初始化一次
        require(sqrtPriceX96 == 0, "INITIALIZED");
        // 通过价格获取 tick，判断 tick 是否在 tickLower 和 tickUpper 之间
        tick = TickMath.getTickAtSqrtPrice(sqrtPriceX96_);
        require(
            tick >= tickLower && tick < tickUpper,
            "sqrtPriceX96 should be within the range of [tickLower, tickUpper)"
        );
        // 初始化 Pool 的 sqrtPriceX96
        sqrtPriceX96 = sqrtPriceX96_;
    }
```

#### 2) 增加流动性（PositionManager + Pool）

```mermaid
sequenceDiagram
  participant U as 用户
  participant PM as PositionManager
  participant M as PoolManager
  participant P as Pool

  U->>PM: mint(MintParams)<br/>(已 approve token0/token1 给 PM)
  PM->>M: getPool(token0, token1, index)
  M-->>PM: poolAddress
  PM->>P: mint(recipient=PM, liquidity, data)
  P->>PM: mintCallback(amount0, amount1, data)
  PM->>P: transferFrom(payer -> Pool)<br/>token0 / token1
  P-->>PM: Mint 返回 (amount0, amount1)
  PM-->>U: 铸造 ERC721 positionId 给 recipient

```

关键实现参考：
```solidity
    /// @notice 创建一个新的头寸并铸造对应 NFT 给 recipient
    /// @dev
    /// - 通过 PoolManager.getPool 找到目标 Pool
    /// - 根据 Pool 当前价格与 tick 区间，结合用户期望投入的 token 数量，计算可注入的 liquidity
    /// - 调用 Pool.mint 增加流动性：Pool 会回调 mintCallback 以便本合约向 Pool 付款
    /// - 记录本次 mint 完成后的手续费增长快照（feeGrowthInside*LastX128）
    function mint(
        MintParams calldata params
    )
        external
        payable
        override
        checkDeadline(params.deadline)
        returns (
            uint256 positionId,
            uint128 liquidity,
            uint256 amount0,
            uint256 amount1
        )
    {
        // 1) 找到本次操作对应的 Pool
        // - token0/token1: 池子交易对
        // - index: 用于区分同一交易对下的不同池子（如不同费率或不同策略池）
        address _pool = poolManager.getPool(
            params.token0,
            params.token1,
            params.index
        );
        IPool pool = IPool(_pool);

        // 2) 计算可注入的流动性（liquidity）
        // - sqrtPriceX96: Pool 当前价格（平方根价格，Q64.96）
        // - sqrtRatioA/BX96: tickLower/tickUpper 对应的边界价格（平方根价格）
        // - amount0Desired/amount1Desired: 用户希望投入的 token 数量上限
        uint160 sqrtPriceX96 = pool.sqrtPriceX96();
        uint160 sqrtRatioAX96 = TickMath.getSqrtPriceAtTick(pool.tickLower());
        uint160 sqrtRatioBX96 = TickMath.getSqrtPriceAtTick(pool.tickUpper());

        liquidity = LiquidityAmounts.getLiquidityForAmounts(
            sqrtPriceX96,
            sqrtRatioAX96,
            sqrtRatioBX96,
            params.amount0Desired,
            params.amount1Desired
        );

        // 3) 组装回调参数 data
        // Pool 在执行 mint 时会回调 mintCallback(amount0, amount1, data)，
        // PositionManager 需要在回调中验证调用者确实为该 Pool，并从 payer 拉取 token 支付给 Pool。
        bytes memory data = abi.encode(
            params.token0,
            params.token1,
            params.index,
            msg.sender
        );

        // 4) 向 Pool 注入流动性
        // amount0/amount1 为本次实际支付给 Pool 的 token 数量
        (amount0, amount1) = pool.mint(address(this), liquidity, data);

        // 5) 铸造 NFT 给 recipient，并分配新的 positionId
        _mint(params.recipient, (positionId = _nextId++));

        // 6) 读取 Pool 内 PositionManager 的手续费增长快照并写入 positions[positionId]
        // 注意：此设计中 Pool 的 position key 仅使用 address(this)，意味着 Pool 侧是按管理器聚合的头寸信息；
        // positions mapping 负责将聚合信息的快照“切片”到每个 NFT 头寸中，用于后续计算应得手续费。
        (
            ,
            uint256 feeGrowthInside0LastX128,
            uint256 feeGrowthInside1LastX128,
            ,

        ) = pool.getPosition(address(this));

        positions[positionId] = PositionInfo({
            id: positionId,
            owner: params.recipient,
            token0: params.token0,
            token1: params.token1,
            index: params.index,
            fee: pool.fee(),
            liquidity: liquidity,
            tickLower: pool.tickLower(),
            tickUpper: pool.tickUpper(),
            tokensOwed0: 0,
            tokensOwed1: 0,
            feeGrowthInside0LastX128: feeGrowthInside0LastX128,
            feeGrowthInside1LastX128: feeGrowthInside1LastX128
        });
    }
```

```solidity
    /// @notice Pool.mint 的回调：向 Pool 支付本次 mint 需要的 token0/token1
    /// @dev
    /// - 仅允许对应 Pool 调用（通过 PoolManager.getPool 校验 msg.sender）
    /// - payer 为发起 mint 的用户地址，需要提前对本合约 approve 足额 token
    function mintCallback(
        uint256 amount0,
        uint256 amount1,
        bytes calldata data
    ) external override {
        // 1) 解码回调数据并校验调用者为正确的 Pool
        (address token0, address token1, uint32 index, address payer) = abi
            .decode(data, (address, address, uint32, address));
        address _pool = poolManager.getPool(token0, token1, index);
        require(_pool == msg.sender, "Invalid callback caller");

        // 2) 向 Pool 转账（由本合约从 payer 拉取资金再转入 Pool）
        // 如果 payer 未给本合约足额 approve，此处 transferFrom 会失败并回滚整个 mint
        if (amount0 > 0) {
            IERC20(token0).transferFrom(payer, msg.sender, amount0);
        }
        if (amount1 > 0) {
            IERC20(token1).transferFrom(payer, msg.sender, amount1);
        }
    }
}
```

```solidity
    function mint(
        address recipient,
        uint128 amount,
        bytes calldata data
    ) external override returns (uint256 amount0, uint256 amount1) {
        require(amount > 0, "Mint amount must be greater than 0");
        // mint 的输入是“流动性数量”，Pool 计算为了获得这份流动性需要存入多少 token0/token1
        // 计算后会通过 callback 机制要求调用者把 token 打进 Pool
        (int256 amount0Int, int256 amount1Int) = _modifyPosition(
            ModifyPositionParams({
                owner: recipient,
                liquidityDelta: int128(amount)
            })
        );
        amount0 = uint256(amount0Int);
        amount1 = uint256(amount1Int);

        uint256 balance0Before;
        uint256 balance1Before;
        if (amount0 > 0) balance0Before = balance0();
        if (amount1 > 0) balance1Before = balance1();
        // 回调 mintCallback：调用者需要在回调中把 amount0/amount1 对应的 token 转入 Pool
        // 常见调用者：PositionManager（从用户 transferFrom 到 Pool），或测试用的 TestLP（自身余额转入）
        IMintCallback(msg.sender).mintCallback(amount0, amount1, data);

        // 回调后校验余额确实增长到位（防止 callback 没付钱）
        if (amount0 > 0)
            require(balance0Before.add(amount0) <= balance0(), "M0");
        if (amount1 > 0)
            require(balance1Before.add(amount1) <= balance1(), "M1");

        emit Mint(msg.sender, recipient, amount, amount0, amount1);
    }
```

#### 3) 交易（SwapRouter + Pool）与报价（quote）

```mermaid
sequenceDiagram
  participant U as 用户
  participant R as SwapRouter
  participant M as PoolManager
  participant P as Pool

  U->>R: exactInput / exactOutput<br/>(已 approve tokenIn 给 Router)
  R->>M: getPool(tokenIn, tokenOut, index)
  M-->>R: poolAddress
  R->>P: swap(recipient, zeroForOne, amountSpecified,<br/>sqrtPriceLimitX96, data)
  P->>R: swapCallback(amount0Delta, amount1Delta, data)

  alt 报价模式 payer == address(0)
    R-->>P: revert(amount0Delta, amount1Delta)
    R-->>U: catch revert<br/>解析并返回报价
  else 正常交易
    R->>P: transferFrom(payer → Pool)<br/>tokenIn
    P-->>U: tokenOut 转给 recipient
  end

```

关键实现参考：
```solidity
    /// @notice 精确输入：给定 tokenIn 的精确数量，尽可能换出 tokenOut
    /// @dev
    /// - amountSpecified 传入正数，表示“精确输入（Exact Input）”
    /// - 在每个 pool.swap 后，根据返回的 amount0/amount1 计算本次实际消耗的 tokenIn 与获得的 tokenOut
    /// - 本实现按 indexPath 顺序遍历池子，直到 amountIn 被完全消耗（amountIn == 0）或遍历结束
    function exactInput(
        ExactInputParams calldata params
    ) external payable override returns (uint256 amountOut) {
        // 记录剩余可用的 tokenIn 数量（会在每次 swap 后扣减）
        uint256 amountIn = params.amountIn;

        // 根据 token 地址大小关系，确定在 Pool 内是否为 token0 -> token1（zeroForOne）
        // 约定：token0 为较小地址，token1 为较大地址
        bool zeroForOne = params.tokenIn < params.tokenOut;

        // 依次尝试 indexPath 中的每个池子
        for (uint256 i = 0; i < params.indexPath.length; i++) {
            address poolAddress = poolManager.getPool(
                params.tokenIn,
                params.tokenOut,
                params.indexPath[i]
            );

            // pool 不存在直接报错
            require(poolAddress != address(0), "Pool not found");

            // 获取 pool 实例
            IPool pool = IPool(poolAddress);

            // 构造 swapCallback 所需 data
            // payer:
            // - recipient != address(0) 时，payer 设为 msg.sender，表示需要从用户钱包 transferFrom 支付给 Pool
            // - recipient == address(0) 时，payer 设为 address(0)，表示报价模式（回调中会 revert 回传 deltas）
            bytes memory data = abi.encode(
                params.tokenIn,
                params.tokenOut,
                params.indexPath[i],
                params.recipient == address(0) ? address(0) : msg.sender
            );

            // 调用 pool.swap 执行交换
            // - amountSpecified 为正：精确输入（exact input）
            // - 返回的 (amount0, amount1) 为 Pool 视角的 token0/token1 净变化量：
            //   * 正数：Pool 收到该 token（用户支付）
            //   * 负数：Pool 付出该 token（用户收到）
            (int256 amount0, int256 amount1) = this.swapInPool(
                pool,
                params.recipient,
                zeroForOne,
                int256(amountIn),
                params.sqrtPriceLimitX96,
                data
            );

            // 更新剩余 amountIn 与累计 amountOut
            // zeroForOne:
            // - tokenIn == token0：用户支付 token0（amount0 > 0），用户收到 token1（amount1 < 0）
            // - tokenIn == token1：用户支付 token1（amount1 > 0），用户收到 token0（amount0 < 0）
            amountIn -= uint256(zeroForOne ? amount0 : amount1);
            amountOut += uint256(zeroForOne ? -amount1 : -amount0);

            // amountIn 为 0 表示已完全使用输入额度，结束
            if (amountIn == 0) {
                break;
            }
        }

        // 滑点保护：实际输出必须 >= 最小期望输出
        require(amountOut >= params.amountOutMinimum, "Slippage exceeded");

        // 发送 Swap 事件（记录最初输入、剩余输入、以及累计输出）
        emit Swap(msg.sender, zeroForOne, params.amountIn, amountIn, amountOut);

        // 返回累计输出
        return amountOut;
    }
```

```solidity
    /// @notice Pool.swap 的回调：Router 需要在此向 Pool 支付本次 swap 所需的输入 token
    /// @dev
    /// - 必须校验 msg.sender 为正确的 Pool，防止恶意合约伪造回调
    /// - amount0Delta/amount1Delta 中，正数表示 Router 需要向 Pool 支付的那一侧 token 数量
    /// - payer == address(0) 为报价模式：用 revert 回传 deltas 给 swapInPool.catch 解析
    function swapCallback(
        int256 amount0Delta,
        int256 amount1Delta,
        bytes calldata data
    ) external override {
        // 1) 解码 data 并定位 Pool
        (address tokenIn, address tokenOut, uint32 index, address payer) = abi
            .decode(data, (address, address, uint32, address));
        address _pool = poolManager.getPool(tokenIn, tokenOut, index);

        // 2) 检查 callback 的合约地址是否是 Pool
        require(_pool == msg.sender, "Invalid callback caller");

        // 3) 计算需要支付给 Pool 的输入 token 数量
        // 在一次 swap 中，必然只有一侧 delta 为正数（代表需要支付的 token）
        uint256 amountToPay = amount0Delta > 0
            ? uint256(amount0Delta)
            : uint256(amount1Delta);

        // payer 为 address(0)：报价模式
        // - 不做任何 transferFrom
        // - 直接 revert 回传 (amount0Delta, amount1Delta) 以便上层 try/catch 捕获并解析
        if (payer == address(0)) {
            assembly {
                let ptr := mload(0x40)
                mstore(ptr, amount0Delta)
                mstore(add(ptr, 0x20), amount1Delta)
                revert(ptr, 64)
            }
        }

        // 4) 正常交易：从 payer 拉取 tokenIn 并支付给 Pool
        // payer 需要事先对 Router 进行 approve，否则 transferFrom 会失败并回滚 swap
        if (amountToPay > 0) {
            IERC20(tokenIn).transferFrom(payer, _pool, amountToPay);
        }
    }
}
```

```solidity
    function swap(
        address recipient,
        bool zeroForOne,
        int256 amountSpecified,
        uint160 sqrtPriceLimitX96,
        bytes calldata data
    ) external override returns (int256 amount0, int256 amount1) {
        require(amountSpecified != 0, "AS");

        // zeroForOne: 如果从 token0 交换 token1 则为 true，从 token1 交换 token0 则为 false
        // sqrtPriceLimitX96: 用户愿意接受的最差成交价（价格保护/滑点保护）
        // 判断当前价格是否满足交易的条件
        require(
            zeroForOne
                ? sqrtPriceLimitX96 < sqrtPriceX96 &&
                    sqrtPriceLimitX96 > TickMath.MIN_SQRT_PRICE
                : sqrtPriceLimitX96 > sqrtPriceX96 &&
                    sqrtPriceLimitX96 < TickMath.MAX_SQRT_PRICE,
            "SPL"
        );

        // amountSpecified 的符号决定“精确输入/精确输出”（沿用 Uniswap V3 的惯例）：
        // - exactInput:  amountSpecified > 0，指定“输入 token”的数量上限
        // - exactOutput: amountSpecified < 0，指定“输出 token”的数量（绝对值）
        bool exactInput = amountSpecified > 0;

        // state.amountIn / state.amountOut / state.feeAmount 由 SwapMath 计算得出
        // feeGrowthGlobalX128 用于把本次 swap 产生的手续费分摊到全局手续费增长上
        SwapState memory state = SwapState({
            amountSpecifiedRemaining: amountSpecified,
            amountCalculated: 0,
            sqrtPriceX96: sqrtPriceX96,
            feeGrowthGlobalX128: zeroForOne
                ? feeGrowthGlobal0X128
                : feeGrowthGlobal1X128,
            amountIn: 0,
            amountOut: 0,
            feeAmount: 0
        });

        // 计算交易的上下限，基于 tick 计算价格
        uint160 sqrtPriceX96Lower = TickMath.getSqrtPriceAtTick(tickLower);
        uint160 sqrtPriceX96Upper = TickMath.getSqrtPriceAtTick(tickUpper);
        // 计算用户交易价格的限制，如果是 zeroForOne 是 true，说明用户会换入 token0，会压低 token0 的价格（也就是池子的价格），所以要限制最低价格不能超过 sqrtPriceX96Lower
        uint160 sqrtPriceX96PoolLimit = zeroForOne
            ? sqrtPriceX96Lower
            : sqrtPriceX96Upper;

        // 计算交易的具体结果（单步计算，简化版不考虑跨多个 tick 的循环撮合）：
        // - state.sqrtPriceX96：成交后的新价格
        // - state.amountIn：   用户实际付入的输入 token 数量（不含手续费 or 含手续费，取决于 SwapMath 实现）
        // - state.amountOut：  用户实际得到的输出 token 数量
        // - state.feeAmount：  本次 swap 产生的手续费（以输入侧 token 计）
        (
            state.sqrtPriceX96,
            state.amountIn,
            state.amountOut,
            state.feeAmount
        ) = SwapMath.computeSwapStep(
            sqrtPriceX96,
            (
                zeroForOne
                    ? sqrtPriceX96PoolLimit < sqrtPriceLimitX96
                    : sqrtPriceX96PoolLimit > sqrtPriceLimitX96
            )
                ? sqrtPriceLimitX96
                : sqrtPriceX96PoolLimit,
            liquidity,
            amountSpecified,
            fee
        );

        // 更新价格与 tick
        sqrtPriceX96 = state.sqrtPriceX96;
        tick = TickMath.getTickAtSqrtPrice(state.sqrtPriceX96);

        // 把本次手续费累积到“每单位流动性的手续费增长”中
        // feeGrowthGlobal += feeAmount * Q128 / liquidity
        state.feeGrowthGlobalX128 += FullMath.mulDiv(
            state.feeAmount,
            FixedPoint128.Q128,
            liquidity
        );

        // 更新手续费相关信息
        if (zeroForOne) {
            feeGrowthGlobal0X128 = state.feeGrowthGlobalX128;
        } else {
            feeGrowthGlobal1X128 = state.feeGrowthGlobalX128;
        }

        // 根据 exactInput/exactOutput 更新 remaining 与 calculated
        // - remaining：还未被“消耗/满足”的那部分指定数量
        // - calculated：对手币种的累计变化量（Pool 视角，通常为负表示转出给用户）
        if (exactInput) {
            state.amountSpecifiedRemaining -= (state.amountIn + state.feeAmount)
                .toInt256();
            state.amountCalculated = state.amountCalculated.sub(
                state.amountOut.toInt256()
            );
        } else {
            state.amountSpecifiedRemaining += state.amountOut.toInt256();
            state.amountCalculated = state.amountCalculated.add(
                (state.amountIn + state.feeAmount).toInt256()
            );
        }

        // 输出 amount0/amount1：Pool 视角的 token0/token1 delta
        // - 正数：Pool 需要在 callback 后收到这么多 token
        // - 负数：Pool 会向 recipient 转出这么多 token
        (amount0, amount1) = zeroForOne == exactInput
            ? (
                amountSpecified - state.amountSpecifiedRemaining,
                state.amountCalculated
            )
            : (
                state.amountCalculated,
                amountSpecified - state.amountSpecifiedRemaining
            );

        if (zeroForOne) {
            // zeroForOne: token0 -> token1
            // callback 中需要给 Pool 转入 token0（amount0 > 0）
            uint256 balance0Before = balance0();
            ISwapCallback(msg.sender).swapCallback(amount0, amount1, data);
            require(balance0Before.add(uint256(amount0)) <= balance0(), "IIA");

            // 如果 amount1 为负，表示 Pool 需要向用户转出 token1
            if (amount1 < 0)
                TransferHelper.safeTransfer(
                    token1,
                    recipient,
                    uint256(-amount1)
                );
        } else {
            // oneForZero: token1 -> token0
            // callback 中需要给 Pool 转入 token1（amount1 > 0）
            uint256 balance1Before = balance1();
            ISwapCallback(msg.sender).swapCallback(amount0, amount1, data);
            require(balance1Before.add(uint256(amount1)) <= balance1(), "IIA");

            // 如果 amount0 为负，表示 Pool 需要向用户转出 token0
            if (amount0 < 0)
                TransferHelper.safeTransfer(
                    token0,
                    recipient,
                    uint256(-amount0)
                );
        }

        emit Swap(
            msg.sender,
            recipient,
            amount0,
            amount1,
            sqrtPriceX96,
            liquidity,
            tick
        );
    }
}
```

### 数据模型

#### 链上数据结构（概念 ER）

```mermaid
erDiagram
  POOL_MANAGER ||--o{ PAIR : records
  POOL_MANAGER ||--o{ POOL : indexes
  FACTORY ||--o{ POOL : creates
  POSITION_MANAGER ||--o{ POSITION_NFT : mints
  POOL ||--|| POOL_POSITION : aggregates

  PAIR {
    address token0
    address token1
  }

  POOL {
    address pool
    address token0
    address token1
    uint32 index
    int24 tickLower
    int24 tickUpper
    uint24 fee
  }

  POSITION_NFT {
    uint256 positionId
    address owner
    address token0
    address token1
    uint32 index
    uint128 liquidity
    uint128 tokensOwed0
    uint128 tokensOwed1
  }

  POOL_POSITION {
    address ownerKey
    uint128 liquidity
    uint256 feeGrowthInside0LastX128
    uint256 feeGrowthInside1LastX128
    uint128 tokensOwed0
    uint128 tokensOwed1
  }
```

实现要点：
- Factory 存储 `pools[token0][token1] = address[]`，同一交易对下以数组 index 区分不同参数池。
```solidity
    /// @notice pools[token0][token1] = 该交易对下所有已创建的 Pool 地址数组（用 index 区分不同 fee/tick 区间）
    /// @dev token0/token1 必须是按地址排序后的结果，保证同一交易对只有一个存储位置
    mapping(address => mapping(address => address[])) public pools;

    /// @notice 创建 Pool 时，给 Pool 构造函数读取的临时参数
    /// @dev createPool 内会写入，Pool 构造函数会读取，然后 createPool 会立刻 delete，避免被重复使用
    Parameters public override parameters;

    function sortToken(
        address tokenA,
        address tokenB
    ) private pure returns (address, address) {
        // 通过地址排序统一 token0/token1 的顺序，避免 (A,B) 与 (B,A) 被视为两个交易对
        return tokenA < tokenB ? (tokenA, tokenB) : (tokenB, tokenA);
    }

    function getPool(
        address tokenA,
        address tokenB,
        uint32 index
    ) external view override returns (address) {
        // 防止传入相同 token
        require(tokenA != tokenB, "IDENTICAL_ADDRESSES");
        // 防止零地址
        require(tokenA != address(0) && tokenB != address(0), "ZERO_ADDRESS");

        // 将 tokenA/tokenB 规范化为 token0/token1（按地址排序）
        address token0;
        address token1;

        (token0, token1) = sortToken(tokenA, tokenB);

        // 返回该交易对下第 index 个 Pool 地址
        return pools[token0][token1][index];
    }

    function createPool(
        address tokenA,
        address tokenB,
        int24 tickLower,
        int24 tickUpper,
        uint24 fee
    ) external override returns (address pool) {
        // token 必须不同
        require(tokenA != tokenB, "IDENTICAL_ADDRESSES");

        // 将 tokenA/tokenB 规范化为 token0/token1（按地址排序）
        address token0;
        address token1;

        (token0, token1) = sortToken(tokenA, tokenB);

        // 取出该交易对当前所有已存在的 Pool
        address[] memory existingPools = pools[token0][token1];

        // 如果已存在相同 (tickLower, tickUpper, fee) 的 Pool，则直接返回已存在的地址（幂等）
        for (uint256 i = 0; i < existingPools.length; i++) {
            IPool currentPool = IPool(existingPools[i]);

            if (
                currentPool.tickLower() == tickLower &&
                currentPool.tickUpper() == tickUpper &&
                currentPool.fee() == fee
            ) {
                return existingPools[i];
            }
        }

        // 将本次创建 Pool 所需的参数写入 storage，供 Pool 构造函数读取
        // 注意：不是通过 `new Pool(token0, token1, ...)` 传参，原因是 CREATE2 的地址与 initcode 有关，
        // 若构造函数参数参与编码，会导致地址不可预测/不可复现
        parameters = Parameters(
            address(this),
            token0,
            token1,
            tickLower,
            tickUpper,
            fee
        );

        // CREATE2 的 salt：同一交易对 + 同一区间 + 同一费率 => 同一个 salt => 同一个地址
        // 这样链下可用相同规则预测 Pool 地址
        bytes32 salt = keccak256(
            abi.encode(token0, token1, tickLower, tickUpper, fee)
        );

        // 使用 CREATE2 部署 Pool（salt 固定 -> 地址确定）
        pool = address(new Pool{salt: salt}());

        // 保存新创建的 Pool（index = existingPools.length）
        pools[token0][token1].push(pool);

        // 清理临时参数，避免被后续创建误用
        delete parameters;

        // 触发事件，便于前端/索引服务获取新 Pool 信息
        emit PoolCreated(
            token0,
            token1,
            uint32(existingPools.length),
            tickLower,
            tickUpper,
            fee,
            pool
        );
    }
}
```
- PoolManager 维护 `pairs[]` 作为交易对索引，并可汇总读取每个 Pool 的状态用于展示。
```solidity
    /// @notice 返回所有池子的聚合信息（跨所有交易对）
    /// @dev 这是一个链上枚举函数，gas 与 pairs/pools 数量线性相关，适合前端用 eth_call 读取
    function getAllPools()
        external
        view
        override
        returns (PoolInfo[] memory poolsInfo)
    {
        uint32 length = 0;
        // 先计算总共需要返回多少个 PoolInfo（所有交易对下 pools 数组长度之和）
        for (uint32 i = 0; i < pairs.length; i++) {
            length += uint32(pools[pairs[i].token0][pairs[i].token1].length);
        }

        // 再分配数组并逐个填充
        poolsInfo = new PoolInfo[](length);
        uint256 index;
        for (uint32 i = 0; i < pairs.length; i++) {
            address[] memory addresses = pools[pairs[i].token0][
                pairs[i].token1
            ];
            for (uint32 j = 0; j < addresses.length; j++) {
                IPool pool = IPool(addresses[j]);
                // 从 Pool 读取实时状态，封装为 PoolInfo 结构（供 UI 展示/索引）
                poolsInfo[index] = PoolInfo({
                    pool: addresses[j],
                    token0: pool.token0(),
                    token1: pool.token1(),
                    index: j,
                    fee: pool.fee(),
                    feeProtocol: 0,
                    tickLower: pool.tickLower(),
                    tickUpper: pool.tickUpper(),
                    tick: pool.tick(),
                    sqrtPriceX96: pool.sqrtPriceX96(),
                    liquidity: pool.liquidity()
                });
                index++;
            }
        }
        return poolsInfo;
    }
```
- Pool 内 `positions[address]` 以地址为 key 记账；在本方案下常用 ownerKey 为 PositionManager 地址，导致 Pool 侧是“按管理器聚合”的头寸。
```solidity
    struct Position {
        // 该 Position 拥有的流动性（以 uint128 表示）
        uint128 liquidity;
        // 已累积但尚未 collect 的 token0 数量（来自 burn 或手续费）
        uint128 tokensOwed0;
        // 已累积但尚未 collect 的 token1 数量（来自 burn 或手续费）
        uint128 tokensOwed1;
        // 上次同步手续费时记录的 feeGrowthGlobal0X128（用于差分计算新增手续费）
        uint256 feeGrowthInside0LastX128;
        // 上次同步手续费时记录的 feeGrowthGlobal1X128（用于差分计算新增手续费）
        uint256 feeGrowthInside1LastX128;
    }

    // 该实现用 address 作为 Position 的 key（简化版：一个地址在本 Pool 只有一份 position 记录）
    // 上层的 PositionManager 会以 ERC721 的形式给用户发“仓位凭证”，但 Pool 内部记账仍按 address 聚合
    mapping(address => Position) public positions;
```
- PositionManager 以 NFT 的 positions 映射记录“每个 tokenId 的快照”，用于 burn 时按快照差分计算手续费。
```solidity
    /// @notice positionId => PositionInfo
    /// @dev PositionInfo 由接口 IPositionManager 定义；本 mapping 保存每个 NFT 对应的头寸信息快照
    mapping(uint256 => PositionInfo) public positions;
```

### 设计概述

- 可预测池子地址：Factory 采用 CREATE2 部署 Pool，salt 由 (token0, token1, tickLower, tickUpper, fee) 计算，Pool 构造函数从 Factory.parameters() 读取初始化参数，避免参数进入 initcode 导致地址不可预测。
- 交易/做市统一的回调收款：Pool.mint 与 Pool.swap 都通过回调让调用方支付 token，并在回调后做余额增量校验，防止“未付款却获得流动性/成交输出”。
- “单区间 + 单步撮合”的简化：Pool.swap 通过 SwapMath.computeSwapStep 单步计算成交与手续费，不循环推进 tick，减少复杂状态与边界处理。
- Router 支持链上报价：通过在 swapCallback 中对 payer==0 的请求 revert 回传 deltas，再由 try/catch 解析，实现无需真实转账的报价。

### 模块设计

```mermaid
flowchart LR
  subgraph Core[核心合约]
    F[Factory]
    PMgr[PoolManager]
    P[Pool]
    PosM[PositionManager]
    R[SwapRouter]
  end

  PMgr -- extends --> F
  F -- CREATE2 部署 --> P
  PMgr -- getPool/createAndInitialize --> P
  PosM -- mint/burn/collect --> P
  R -- swap/quote --> P
  PosM -- 查询池子 --> PMgr
  R -- 查询池子 --> PMgr
```

主要职责列表：
- Factory：池子创建与索引；提供 parameters 临时参数以支持 CREATE2 可预测地址。
- PoolManager：建池与初始化组合接口；提供 `pairs` 与 `getAllPools` 供前端/索引读取。
- Pool：AMM 核心；维护价格/流动性/手续费增长；实现 mint/burn/collect/swap。
- PositionManager：LP 入口；把流动性头寸用 ERC721 表达，并处理 mintCallback 付款。
- SwapRouter：交易入口；封装 exactInput/exactOutput 与 quote，并处理 swapCallback 付款。

## 详细设计

### API 设计

#### PoolManager

- `createAndInitializePoolIfNecessary(CreateAndInitializeParams)`：若池子不存在则创建；若未初始化则设置初始价格；首次创建交易对时记录 pairs。
- `getPairs()`：返回交易对数组（token0 < token1）。
- `getAllPools()`：跨交易对枚举 PoolInfo，读取每个池子的实时 tick/price/liquidity。

#### Factory

- `createPool(tokenA, tokenB, tickLower, tickUpper, fee)`：CREATE2 部署或复用池子。
- `getPool(tokenA, tokenB, index)`：按交易对与 index 获取池子。

#### Pool

- `initialize(sqrtPriceX96)`：初始化价格，仅允许一次，且需落在 [tickLower, tickUpper)。
- `mint(recipient, liquidity, data)`：增加流动性；回调收款；Position 以 address 聚合记账。
- `burn(liquidity)`：移除流动性；把应退本金先记入 tokensOwed*，等待 collect。
- `collect(recipient, amount0Requested, amount1Requested)`：提取 tokensOwed*。
- `swap(recipient, zeroForOne, amountSpecified, sqrtPriceLimitX96, data)`：精确输入/输出；回调收款；滑点保护。

#### PositionManager

- `mint(MintParams)`：计算可注入 liquidity，调用 Pool.mint，铸造 NFT，并记录手续费快照。
- `burn(positionId)`：移除该 NFT 对应的全部流动性，按快照差分累积 tokensOwed*。
- `collect(positionId, recipient)`：从 Pool 提取 tokensOwed*，必要时销毁已无流动性的 NFT。

#### SwapRouter

- `exactInput(ExactInputParams)`：按 indexPath 顺序在多个池子尝试成交，累计输出；输出需 >= amountOutMinimum。
- `exactOutput(ExactOutputParams)`：按 indexPath 顺序尝试满足输出目标，累计输入；输入需 <= amountInMaximum。
- `quoteExactInput/quoteExactOutput`：用“报价模式”返回预估数值（recipient=address(0) 触发）。

### 数据库设计

无（纯链上合约项目，不涉及链下数据库）。

### 核心状态机

本项目的核心状态集中在 Pool 合约：

- 状态集合：
  - `Uninitialized`：`sqrtPriceX96 == 0`
  - `Active`：`sqrtPriceX96 != 0`
- 状态迁移：
  - `Uninitialized -> Active`：任意人调用 `initialize`，且价格在 tick 区间内
  - `Active` 下允许 `mint/burn/collect/swap`

```mermaid
stateDiagram-v2
  [*] --> Uninitialized
  Uninitialized --> Active: initialize(sqrtPriceX96)\n校验 tickLower<=tick<tickUpper
  Active --> Active: mint/burn/collect/swap\n更新价格/流动性/手续费
```

### 性能设计

- 容量评估（链上视角）：
  - `pairs[]`：交易对数量增长线性存储；适合中小规模枚举。
  - `pools[token0][token1]`：同交易对下池子数量增长线性存储。
  - `getAllPools()`：链上枚举，eth_call 可用；gas 与总池子数线性相关，不建议在链上交易中调用。
  - `getAllPositions()`：PositionManager 链上枚举所有 NFT，gas 随 NFT 数量线性增长，仅建议链下调用。
- 潜在瓶颈与处理：
  - 枚举函数体量增长：当池子/头寸规模较大时，建议用事件（PoolCreated/Mint/Swap 等）做链下索引，而非依赖链上全量枚举。
  - swap 单步计算：当前实现不跨 tick，避免了循环导致的高 gas，但也带来价格推进精度限制。
- 一致性保障：
  - 回调后余额校验（mint 的 M0/M1、swap 的 IIA）保证“先算后收款”的一致性。
  - 手续费按 feeGrowthGlobal*X128 差分结算，避免在每次 swap 时遍历所有 position。

### 安全设计

- 访问控制与权限：
  - Pool.initialize 无权限控制但只能执行一次，符合常见 AMM 设计。
  - PositionManager 对 burn/collect 做 owner/approve/operator 校验（ERC721 授权体系）。
  - Router/PositionManager 的回调均校验 `msg.sender` 为 PoolManager 解析出的正确 Pool，防止伪造回调盗取 approve 额度。
- 资金安全：
  - 回调收款前置“应付金额”由 Pool 计算，回调后用余额增量校验确保付款到位。
  - Router/PositionManager 通过 `transferFrom(payer, pool, amount)` 收款，依赖用户对合约的 approve；需在前端明确提示授权风险与额度管理。
- 交易安全：
  - `sqrtPriceLimitX96` 与 `amountOutMinimum/amountInMaximum` 提供滑点保护；前端应基于报价计算合理阈值。
- 已知风险/注意点：
  - 回调过程中存在外部调用，需注意可重入调用带来的复杂交互；当前实现依赖“先更新关键状态，再回调收款并校验余额”的模式降低风险面，但仍建议在正式上线前进行审计与更完备的防护设计（例如更严格的状态锁或可重入边界分析）。
  - ERC20 兼容性：部分非标准 ERC20（返回值不规范、转账税等）可能导致余额校验失败或行为偏差，建议在产品层做代币白名单或适配。

### 容错容灾

- 依赖方不可用：
  - 纯链上协议不依赖外部服务即可执行核心交易与做市；前端/索引不可用时，用户仍可通过区块浏览器或脚本直接调用合约。
- 代码故障/合约缺陷：
  - 本项目未引入可升级代理与紧急暂停开关（circuit breaker），一旦部署主网不可修改；上线前需充分测试与审计。
  - 推荐在测试网完成至少一轮端到端演练（建池/初始化/做市/交易/领取/报价），并做 fuzz/coverage。
- 容量超限：
  - 当池子/头寸规模增长导致枚举函数不可用时，转向事件索引方案（链下服务）作为降级与扩展。

## 项目计划

以下以“合约功能已开发完成，准备上线”为基线给出建议排期（可按实际调整）：

- 第 1 周
  - 合约单测补齐与覆盖率（mint/burn/collect/swap/quote/边界参数）
  - Gas 与回归基线建立（hardhat-gas-reporter）
  - 静态分析与 lint 规则（Slither/solhint 等按团队规范）
- 第 2 周
  - 外部审计/内部 review（重点：回调安全、滑点保护、费用计算、权限）
  - Sepolia 测试网部署演练与前端联调（建池/做市/交易/报价）
  - 上线清单（部署参数、前端默认费率/区间、监控指标）冻结

负责人建议（按模块）：
- Pool/数学库：合约开发 A
- PoolManager/Factory：合约开发 B
- PositionManager/SwapRouter：合约开发 C
- 测试与部署脚本：测试/DevOps D
- 前端集成与交互：前端 E

## 上线计划

- 上线分批：
  1) 测试网（Sepolia）：部署 PoolManager、PositionManager、SwapRouter；验证端到端路径与报价。
  2) 主网/目标链：先灰度开放少量白名单交易对与池子参数（fee、tick 区间），再逐步扩大。
- 上线顺序：
  - 先部署 PoolManager（内含 Factory 逻辑）→ 再部署 PositionManager/SwapRouter（依赖 PoolManager 地址）→ 再按交易对逐个建池并初始化价格。
- 上线后观测指标（链上可得）：
  - PoolCreated/Mint/Burn/Collect/Swap 事件频次与失败率（revert 原因分类）
  - 池子 liquidity 与价格（sqrtPriceX96/tick）变化趋势
  - 用户授权失败（transferFrom 失败）与滑点失败（Slippage exceeded）比例

## 待解决问题

- 多 NFT “快照切片”与 Pool 侧聚合 position 的一致性边界：当同一池子存在多个 NFT 头寸时，手续费结算与流动性变更是否满足预期，需要用更系统的测试验证。
- 代币兼容性策略：是否引入代币白名单/黑名单，如何处理转账税代币导致的余额校验失败。
- 跨 tick 撮合的需求评估：若未来要对齐 CLMM 行业能力，需要引入跨 tick 循环撮合与更完整的 tick 状态结构。
- 生产级安全能力：是否需要暂停开关、协议费、治理与升级策略（当前均未包含）。
