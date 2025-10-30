*注意，本页内容可能不适用于旧版本
## 动画修改器
使用无坚不摧，您可以很方便地修改现有的动画

### 使用ComboNode进行一般修改
```java
basicAttack = ComboNode.createNode(Animations.SWORD_AUTO1)//1a
                .setPlaySpeed(0.5F)//修改播放速度
                .setStunTypeModifier(StunType.KNOCKDOWN)//修改硬直类型
                .setDamageMultiplier(ValueModifier.multiplier(0.5F))//修改伤害
                .setCanBeInterrupt(false)//是否霸体
                .setImpactMultiplier(2.0F)//修改冲击
                .setConvertTime(0.15F)
                .setPriority(1)
                //自定义事件
                .addTimeEvent(new TimeStampedEvent(0.12F, (playerPatch, target, invinciblePlayer) -> {
                    if (playerPatch.getOriginal() instanceof ServerPlayer serverPlayer) {
                        serverPlayer.serverLevel().sendParticles(ParticleTypes.SOUL_FIRE_FLAME, serverPlayer.getX(), serverPlayer.getY(), serverPlayer.getZ(), 10, 1, 1, 1, 1);
                    }
                }))
                .addBeginEvent()//开始播放动画时
                .addHitEvent()//动画击中时
                .addHurtEvent()//动画期间被击中时
                .addDodgeSuccessEvent();//动画期间触发完美闪避时
```
ComboNode可添加各种便捷的即时动画修改参数，该操作并不会影响原动画。
### 使用DuplicateAnimationRegistryEvent进行重新注册
当你觉得ComboNode不足以满足你对动画的需求时，可以选择重新注册它。无坚不摧提供了DuplicateAnimationRegistryEvent，以免你复制它人的动画文件，占用体积。该过程发生在所有动画注册之后。

以下是重新注册sword auto1的例子：
```java

    public static AnimationManager.AnimationAccessor<ComboAttackAnimation> SWORD_AUTO1;

    @SubscribeEvent
    public static void registerAnimations(DuplicateAnimationRegistryEvent event) {
        event.newBuilder(YourMod.MOD_ID, (builder) -> {
            SWORD_AUTO1 = builder.nextAccessor(Animations.SWORD_AUTO1, (accessor) ->
                    new ComboAttackAnimation(0.1F, 0.0F, 0.1F, 0.4F, null, Armatures.BIPED.get().toolR, accessor, Armatures.BIPED)
                            .addProperty(AnimationProperty.AttackAnimationProperty.BASIS_ATTACK_SPEED, 1.6F)
                            .addProperty(AnimationProperty.StaticAnimationProperty.PLAY_SPEED_MODIFIER, ((self, entitypatch, speed, prevElapsedTime, elapsedTime) -> 0.5F)));

        });
    }

```
随后，[你的modid:原动画path]将成为此动画的名字。调用它即可使用与原动画相同的动画，但是你可以随意调整参数并且不影响原动画。

## 全新的动画类型
无坚不摧自带了一些动画类型，希望它们可以帮助你

### MultiPhaseAttackAnimation
原版的史诗战斗并不会考虑多个碰撞箱的武器分开计算出伤的情况，因此无坚不摧提供了MultiPhaseAttackAnimation动画类，旨在对每个phase进行单独的出伤判断，适用于多碰撞箱武器。
```java
SUMMONED_SWORD_IN = builder.nextAccessor("effect/summoned_sword/summoned_sword_in", accessor ->
                new MultiPhaseAttackAnimation(0.0F, accessor, SummonedSword_Circle,
                        new MultiPhaseAttackAnimation.Phase(0, 0, 0, 0.55F, 0.55F, 0.55F, SummonedSword_Circle.get().searchJointByName("Root.001"), SIN_SUMMONED_SWORD_COLL)
                                .addProperty(AnimationProperty.AttackPhaseProperty.SWING_SOUND, EFNSounds.NOSOUND.get())
                                .addProperty(AnimationProperty.AttackPhaseProperty.DAMAGE_MODIFIER, ValueModifier.multiplier(0.3F)),
                        new MultiPhaseAttackAnimation.Phase(0, 0, 0, 0.55F, 0.55F, 0.55F, SummonedSword_Circle.get().searchJointByName("Root.002"), SIN_SUMMONED_SWORD_COLL)
                                .addProperty(AnimationProperty.AttackPhaseProperty.SWING_SOUND, EFNSounds.NOSOUND.get())
                                .addProperty(AnimationProperty.AttackPhaseProperty.DAMAGE_MODIFIER, ValueModifier.multiplier(0.3F)),
                        new MultiPhaseAttackAnimation.Phase(0, 0, 0, 0.55F, 0.55F, 0.55F, SummonedSword_Circle.get().searchJointByName("Root.003"), SIN_SUMMONED_SWORD_COLL)
                                .addProperty(AnimationProperty.AttackPhaseProperty.SWING_SOUND, EFNSounds.NOSOUND.get())
                                .addProperty(AnimationProperty.AttackPhaseProperty.DAMAGE_MODIFIER, ValueModifier.multiplier(0.3F)),
                        new MultiPhaseAttackAnimation.Phase(0, 0, 0, 0.55F, 0.55F, 0.55F, SummonedSword_Circle.get().searchJointByName("Root.004"), SIN_SUMMONED_SWORD_COLL)
                                .addProperty(AnimationProperty.AttackPhaseProperty.SWING_SOUND, EFNSounds.NOSOUND.get())
                                .addProperty(AnimationProperty.AttackPhaseProperty.DAMAGE_MODIFIER, ValueModifier.multiplier(0.3F))
        );
```
### ScanAttackAnimation
ScanAttackAnimation是专门为弓类动画准备的动画类，它会在攻击时间内（antic～contact）自动转向target或最近的攻击碰撞箱扫描到的实体。使用ScanAttackAnimation#getNearestScannedTarget即可获得当前最合适的目标。
```java
BOW_AUTO1 = builder.nextAccessor("biped/bow_auto1", accessor ->
                new ScanAttackAnimation(0.15F, 0, 0.15F, 65 / 60F, 65 / 60F,
                    InteractionHand.MAIN_HAND, EFBowColliders.BOW_SCAN, Armatures.BIPED.get().rootJoint, accessor, Armatures.BIPED)
                        .addProperty(AnimationProperty.ActionAnimationProperty.CANCELABLE_MOVE, true)
                        .addEvents(setFullBowUseTime(20 / 60F), shootIn(30 / 60F),
                                setFullBowUseTime(50 / 60F), shootIn(60 / 60F)));
        
public static AnimationEvent.InTimeEvent<?> shootIn(float time) {
        return AnimationEvent.InTimeEvent.create(time, ((livingEntityPatch, assetAccessor, animationParameters) -> {
            LivingEntity target = ScanAttackAnimation.getTarget(livingEntityPatch);
            //...射箭
        }), AnimationEvent.Side.BOTH);
    }
```
