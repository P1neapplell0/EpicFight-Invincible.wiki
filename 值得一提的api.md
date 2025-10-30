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
### 使用DuplicateAnimationRegistryEvent进行重新注册（13.5.0以后的版本）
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
