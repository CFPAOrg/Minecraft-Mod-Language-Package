---
item_ids: [logisticsnetworks:dimensional_upgrade, logisticsnetworks:mekanism_chemical_upgrade, logisticsnetworks:ars_source_upgrade, logisticsnetworks:network_upgrade]
navigation:
  title: 特种升级
  parent: nodes/index.md
  icon: logisticsnetworks:dimensional_upgrade
  position: 5
---

# 特种升级

特种升级不会改动节点的吞吐量上限，而是会解锁**新能力**——跨维度传输、传输通用机械的化学品、传输新生魔艺的魔源、访问存储网络。每一种都需占据一个升级槽，且可和同节点中的[性能升级](upgrades-performance.md)协同使用。

升级槽位于[过滤器与升级](filters-upgrades.md)面板。它们不接受重复升级，但不重复的升级可以随意添加——通常来说，高端节点的配置如下：下界合金级、跨维度、通用机械化学品、新生魔艺魔源各一。

## 跨维度升级

**解锁跨维度传输。**&zwnj;若未安装此升级，节点便仅能与同维度的节点交流。安装跨维度升级之后，节点就可同其他维度的节点收发资源——主世界和下界、末地和下界，以及其他模组维度。

**传输两端都需安装。**&zwnj;输出端和输入端都需安装跨维度升级。仅在其中一端安装无效——引擎会在跨维度传输前检查两端的节点。

同维度内的传输不受此升级影响——未安装此升级也可进行此类传输。

<RecipeFor id="logisticsnetworks:dimensional_upgrade" />

## 通用机械化学品升级

**解锁化学品频道类型。**&zwnj;若未安装此升级，资源窗口中的化学品会显示为锁定；它仍可勾选，且会在安装升级后立即开始传输。安装后，节点即可通过启用化学品的频道感知和传输通用机械的化学品（气体、灌注类型、颜料、浆液）。

此升级仅会在经过配置的频道中生效。化学品输出端需要此升级，化学品输入端节点也需要。无需传输化学品的节点不用安装此升级。

此升级需要安装**通用机械**模组才可合成和使用。下方配方仅会在加载有通用机械时出现。

<RecipeFor id="logisticsnetworks:mekanism_chemical_upgrade" fallbackText="安装通用机械以解锁此配方。" />

## 新生魔艺魔源升级

**解锁魔源频道类型。**&zwnj;与通用机械化学品升级一致，只不过对应的是新生魔艺魔源。若未安装，资源窗口中的魔源会显示为锁定；它仍可勾选，且会在安装升级后立即开始传输。安装后，节点即可在新生魔艺魔源罐和其他接受魔源的方块间进行传输。安装有Ars Énergistique时，依附于ME魔源罐的节点可访问AE2网络中的所有魔源。

需要传输魔源的所有节点（输出端和输入端）都需安装新生魔艺魔源升级。

此升级需要安装**新生魔艺**模组才可合成和使用。下方配方仅会在加载有新生魔艺时出现。

<RecipeFor id="logisticsnetworks:ars_source_upgrade" fallbackText="安装新生魔艺以解锁此配方。" />

## 网络升级

**允许直接访问存储网络。**&zwnj;位于应用能源2/精致存储接口、且带有此升级的节点可直接传输相连存储网络中的物品和流体，与在[频道设置](channel-settings.md)中描述的一致。在AE2中有Applied Mekanistics，或在精致存储中有精致存储：通用机械兼容时，化学品的传输与之一致。安装有Ars Énergistique时，AE2接口上的节点即可访问魔源，但此类节点只会在接口配置中设置了魔源时输出魔源。未安装此升级时，接口和其他的普通容器没有区别，节点也只能看见接口内部存储的资源。

位于接口、且需要访问网络的所有节点均需安装网络升级。其他方块上的节点无需安装。

此升级有两个配方，两存储模组各对应一个。相应配方只会在安装模组时出现。

<Recipe id="logisticsnetworks:network_upgrade_ae2" fallbackText="安装应用能源2以解锁此配方。" />

<Recipe id="logisticsnetworks:network_upgrade_refinedstorage" fallbackText="安装精致存储以解锁此配方。" />
