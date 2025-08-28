
## 代码示例
测试物品：invincible:debug 可用give命令获取。使用此物品时控制台会打印本次按键输入信息。


值得注意的是，技能注册可能在某些注册项之后。因此若有使用MobEffect之类的，必要时请使用Supplier。


原理很简单，就是把武器连段数据作为一个技能存下来，并且替换掉原来的WeaponInnate技能，然后自己写[输入处理](https://github.com/GaylordFockerCN/EpicFight-Invincible/blob/1.20.1-20.11/src/main/java/com/p1nero/invincible/client/events/InputManager.java)，再发起技能执行请求。输入部分实现了延迟发包和预存输入，支持双键，支持自定义按键和对应的连击类型。

[技能模板注册](https://github.com/GaylordFockerCN/EpicFight-Invincible/blob/1.20.1-20.11/src/main/java/com/p1nero/invincible/gameassets/InvincibleDemoSkills.java)

[武器模板注册](https://github.com/GaylordFockerCN/EpicFight-Invincible/blob/1.20.1-20.11/src/main/java/com/p1nero/invincible/gameassets/InvincibleWeaponCapabilityPresets.java)

[样例项目](https://github.com/GaylordFockerCN/Mo-Falchion)

这个样例项目中的Skill是继承自无坚不摧提供的ComboBasicAttack技能的，也就是意味着你可以在其中重写 [Skill#getTooltipOnItem](https://github.com/GaylordFockerCN/Mo-Falchion/blob/master/src/main/java/com/p1nero/mo_falchion/skill/FalchionComboAttack.java#L20) 方法，即可添加技能描述。同理，你也可以把它当一个正常的技能类来使用，例如订阅事件，添加Datakey等，实现收刀，蓄力之类的功能。


## 自定义按键和连击类型枚举
首先[实现枚举类型ComboType](https://github.com/GaylordFockerCN/EpicFight-Invincible/blob/1.20.1-20.11/src/main/java/com/p1nero/invincible/skill/api/ComboNode.java#L408)，然后[在主类注册分配id](https://github.com/GaylordFockerCN/EpicFight-Invincible/blob/1.20.1-20.11/src/main/java/com/p1nero/invincible/InvincibleMod.java#L32)，最后订阅FMLClientSetupEvent事件，使用[InputManager.register()](https://github.com/GaylordFockerCN/EpicFight-Invincible/blob/1.20.1-20.11/src/main/java/com/p1nero/invincible/client/events/InputManager.java#L56)即可绑定按键和自定义连击类型枚举。注册完成后，对于每个ComboNode，可以使用[addChild](https://github.com/GaylordFockerCN/EpicFight-Invincible/blob/1.20.1-20.11/src/main/java/com/p1nero/invincible/skill/api/ComboNode.java#L239)或者[addLeaf](https://github.com/GaylordFockerCN/EpicFight-Invincible/blob/1.20.1-20.11/src/main/java/com/p1nero/invincible/skill/api/ComboNode.java#L231)来添加自己的连击类型所触发的连击。


## 额外需求
如果在别的时候你需要额外请求技能执行，可用[InputManager#sendExecuteRequest](https://github.com/GaylordFockerCN/EpicFight-Invincible/blob/1.20.1-20.11/src/main/java/com/p1nero/invincible/client/events/InputManager.java#L210)额外发起一次技能执行请求。第一个参数是请求执行的技能栏，一般填SkillSlots.WEAPON_INNATE，第二个是是否预存按键。若为true，则本次请求失败后的几个tick都会自动再次尝试请求。


如果需要更加复杂的连段变化，可以使用[InvincibleCapabilityProvider#get](https://github.com/GaylordFockerCN/EpicFight-Invincible/blob/1.20.1-20.11/src/main/java/com/p1nero/invincible/capability/InvincibleCapabilityProvider.java#L37)来获取InvinciblePlayer对象，然后使用[setCurrentNode()](https://github.com/GaylordFockerCN/EpicFight-Invincible/blob/master/src/main/java/com/p1nero/invincible/capability/InvinciblePlayer.java#L153)来改变当前节点。



## 数据包示例
测试物品：invincible:custom_combo_demo 可用give命令获取。使用此物品时控制台会打印本次按键输入信息。


首先需要注册连段数据，本质上是注册一个新的技能：[示例](https://github.com/GaylordFockerCN/EpicFight-Invincible/blob/1.20.1-20.11/run/config/invincible_combos/demo.json)

**（注:自20.10起改在config/invincible_combos内存放连段数据，而非在data文件夹内）**

接下来，和常规的武器模板一样，注册武器模板：[示例](https://github.com/GaylordFockerCN/EpicFight-Invincible/tree/1.20.1-20.11/src/main/resources/data/invincible/capabilities/weapons/types/custom_combo_demo.json)

需要注意的是，模板里的combos不应该放空，需要随便填一些，因为模板还是依赖于原本的方式。注意style要对应上，然后把上面注册的连段数据的
mod_id:name 填入模板的 innate skill

接下来就是应用到自己的武器上：[示例](https://github.com/GaylordFockerCN/EpicFight-Invincible/tree/1.20.1-20.11/src/main/resources/data/invincible/capabilities/weapons/datapack_debug.json)

如果你只是想自定义一个武器技能（weapon innate skill），而沿用史诗战斗默认的武器类型数据包模板，可以参考[简单技能样例](https://github.com/GaylordFockerCN/EpicFight-Invincible/blob/1.20.1-20.11/run/config/invincible_skills/demo.json) 。你可以注册一个简单的武器技能，包括自定义动画和执行某些命令等。注册完成后将它填在原来的数据包的weapon_innate的位置即可。


## 目前提供的命令

* _/invincible entityAfterImage entity_ 在实体的位置留下残影。


* _/invincible groundSlam entity radius noSound noParticle hurtEntities x y z_  在实体的位置生成裂地效果后面四个为布尔值。


* _/invincible setPlayerPhase value_ 设置自定义玩家阶段，不能为0，一旦使用将只有在死亡后才会自动重置为0。结合["invincible:phase"](#目前支持的condition解释)使用


* _/invincible setStack value_ 设置技能层数


* _/invincible consumeStack value_ 消耗技能层数


* _/invincible setConsumption value_ 设置充能值


* _/invincible consumeConsumption value_ 消耗充能值

## 目前提供的配置项

即config/invincible-common.toml


* _effect_tick_ 招架成功/闪避成功结束后多长时间内符合对应Condition的使用条件。默认20tick


* _reset_tick_ 重置连段的时间，默认16tick


* _reserve_tick_ 预存输入时间，仅客户端修改有效，默认8tick。代码开发者可在Builder额外设置。


* _press_protect_tick_ 长按保护时间。在新版本的无坚不摧当中，新加入了长按检测，因此发包改为抬手时发包。若长按时间超过长按保护时间，且本节点不存在长按检测条件时，将跳过节点的触发。代码开发者可在Builder额外设置。


* _max_press_tick_ 最长长按时间。超过此时间仍未松手，则直接发包。代码开发者可在Builder额外设置。


## 数据包目前支持的参数解释

如果你会使用indestructible（坚不可摧），那应该能很快上手。代码上则有对应的setter和getter可以使用。

* "key"：
  本次动画所需的按键，共支持KEY_1, KEY_2, KEY_3, KEY_4, KEY_1_2, KEY_1_3, KEY_1_4, KEY_2_3, KEY_2_4, KEY_3_4;
  KEY_1_2代表KEY_1和KEY_2同时按下


* "animation"：
  本次播放的动画，某些动画可能由于它自身对武器的限制而无法使用。


* "speed_multiplier"：
  整数，本次攻击动画的播放倍速，仅对AttackAnimation有效。**值得注意的是，玩家的攻击动画播放速度受武器攻速的影响。**


* "convert_time"：
  整数，本次动画的过渡时间


* "damage_multiplier"：
  修改本次攻击动画的伤害值。共有setter，multiplier，adder可选。**值得注意的是，会替换动画原先的伤害倍率，并非叠加，但不影响武器基础数值。**


* "impact_multiplier"：
  修改本次攻击动画的冲击倍率，**值得注意的是，会替换动画原先的冲击倍率，而非叠加。**


* "armor_negation":
  修改本次攻击动画的穿甲值，直接修改为新填入的值，不能为0。


* "stun_type"：
  修改本次攻击动画的硬直类型，共有NONE，SHORT，LONG，HOLD，KNOCKDOWN，NEUTRALIZE和FALL可选。具体含义请参考史诗战斗wiki。


* "hurt_damage_multiplier"：
  修改动画期间受到伤害的值。


* "set_phase"：
  整数，本次动画开始播放后，玩家进入的阶段。不能为0，一旦使用将只有在死亡后才会自动重置为0。配合自定义条件中的 ["invincible:phase"](#目前支持的condition解释)使用


* "cooldown"：
  整数，本次动画开始播放后，玩家进入的冷却tick数。配合自定义条件中的 ["invincible:cooldown"](#目前支持的condition解释)使用


* "not_charge"：
  布尔值，本次动画造成伤害不会进行充能。适合作为技能的动画使用。


* "time_command_list"：
  时间戳事件列表，在本次动画播放的某个时间点执行。
  **受到播放速度的影响。**
  对于每一个元素，
    1. "time": 播放的时间点，为浮点数
    2. "command": 执行的命令，为字符串
    3. "execute_at_target": 是否在目标身上执行，为布尔值


* "hurt_command_list"：
  玩家受击事件列表，玩家在动画播放期间受击时执行
    1. "command": 执行的命令，为字符串
    2. "execute_at_target": 是否在目标身上执行，为布尔值


* "hit_command_list"：
  玩家成功攻击事件列表，玩家在动画播放期间成功造成伤害时执行。

  参数同上。


* "dodge_success_command_list"：
  玩家闪避成功事件列表，玩家在动画播放期间闪避成功时执行。本次动画应为闪避动画，否则无效。

  参数同上。


* "conditions"：
  本次执行的条件限制。值得注意的是,无法根据不同condition控制一个输入播不同动画。如有需要请使用[condition_animations](#特殊参数-condition_animations)
    1. "predicate"： 本条件的类型，支持所有史诗战斗的Condition，也包括坚不可摧的Condition。
    2. 各个predicate所需的参数，invincible提供的将会在下面介绍。其他模组的condition请参阅他们的文档。

## 目前支持的Condition解释

此处列出的并非是全部的Condition，史诗战斗以及其他附属的Condition亦可使用。 [本附属使用的Conditions](https://github.com/GaylordFockerCN/EpicFight-Invincible/blob/1.20.1-20.11/src/main/java/com/p1nero/invincible/gameassets/InvincibleConditions.java)

* invincible:jumping
  玩家在跳跃状态时执行。由于本技能会顶掉原版的跳跃攻击和冲刺攻击，所以以此作为补偿。


* invincible:sprinting
  玩家在冲刺时执行。由于本技能会顶掉原版的跳跃攻击和冲刺攻击，所以以此作为补偿。


* invincible:stack_count
  检测玩家技能层数，一般结合命令 ["/invincible consumeStack 1"](#目前提供的命令) 来使用
    1. "min"：整数，玩家技能栈的最小值
    2. "max"：整数，玩家技能栈的最大值


* invincible:phase
  检测玩家自定义状态
    1. "min"：整数，玩家自定义状态的最小值
    2. "max"：整数，玩家自定义状态的最大值


* invincible:target_blocking
  检测目标是否在防御状态，对于怪物的检测仅与坚不可摧一起安装时有效。


* invincible:cooldown
  检测技能的冷却状态，一般与 ["cooldown"](#数据包目前支持的参数解释) 合用
    1. "inCooldown"：布尔值，请求玩家是否处于冷却。一般用false


* invincible:dodge_success
  检测玩家是否处于成功闪避后的一段时间内，这段时间与config中的EFFECT_TICK一致。


* invincible:parry_success
  检测玩家是否处于成功招架后的一段时间内，这段时间与config中的EFFECT_TICK一致。


* invincible:up
  检测玩家右方向键是否按下。


* invincible:down
  检测玩家下方向键是否按下。


* invincible:left
  检测玩家左方向键是否按下。


* invincible:right
  检测玩家右方向键是否按下。


* invincible:blocking
  检测玩家是否正在防御状态。


* invincible:enchantment
  检测玩家主副手物品的附魔状态。
    1. "is_main_hand"：布尔，是否检测主手，false时检测副手
    2. "enchantment"：字符串，要检测的附魔的id
    3. "min"：整数，附魔等级的最小值
    4. "max"：整数，附魔等级的最大值


* invincible:mob_effect
  检测玩家或其目标身上的药水效果。
    1. "is_target"：布尔，是否检测目标，false时检测自身
    2. "effect"：字符串，要检测的效果的id
    3. "min"：整数，药水效果等级的最小值
    4. "max"：整数，药水效果等级的最大值


* invincible:press_time_condition
  检测当前节点触发的长按时间。
    3. "min"：整数，长按时间的最小值
    4. "max"：整数，长按时间的最大值

## 特殊参数 "condition_animations"

参考 [代码示例](https://github.com/GaylordFockerCN/Mo-Falchion/blob/1.20.1-20.11/src/main/java/com/p1nero/mo_falchion/gameassets/Skills.java#L35) 或 [数据包示例](https://github.com/GaylordFockerCN/EpicFight-Invincible/tree/1.20.1-20.11/src/main/resources/data/invincible/capabilities/weapons/invincible_combos/demo.json#L115)

此参数用于控制一个按键在不同的条件组下播放不同的动画。当condition_animations参数存在时，同级参数仅 "key" 和 "combos"
有效，其余会被忽略。

"condition_animations"
中的每一个元素，都可以使用上面所有参数。**值得注意的是，每个元素中也可以存在combos数组**，当每个对象中存在combos参数。当combos参数存在时，下一个连招表将以执行的动画同级的combos为准。若不存在则执行外层combos。