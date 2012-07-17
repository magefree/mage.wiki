### One Shot Effect
```java
class ${effectName newVarName default="New"}Effect extends ${osef type="mage.abilities.effects.OneShotEffect" default="OneShotEffect" editable="false"}<${effectName}Effect> {

    public ${effectName}Effect() {
        super(Outcome.Benefit);
        this.staticText = "${selection}${cursor}";
    }

    public ${effectName}Effect(final ${effectName}Effect effect) {
        super(effect);
    }

    @Override
    public ${effectName}Effect copy() {
        return new ${effectName}Effect(this);
    }

    @Override
    public boolean apply(${game type="mage.game.Game" default="Game" editable="false"} game, ${ability type="mage.abilities.Ability" default="Ability" editable="false"} source) {
        return false;
    }
}
```

### Triggered Ability
```java
class ${abilityName default="New"}TriggeredAbility extends ${trab type="mage.abilities.TriggeredAbilityImpl" default="TriggeredAbilityImpl" editable="false"}<${abilityName}TriggeredAbility> {

    public ${abilityName}TriggeredAbility() {
        super(Zone.BATTLEFIELD, null, false);
    }

    public ${abilityName}TriggeredAbility(final ${abilityName}TriggeredAbility ability) {
        super(ability);
    }

    @Override
    public ${abilityName}TriggeredAbility copy() {
        return new ${abilityName}TriggeredAbility(this);
    }

    @Override
    public boolean checkTrigger(${gameEvent type="mage.game.events.GameEvent" default="GameEvent" editable="false"} event, ${game type="mage.game.Game" default="Game" editable="false"} game) {
        return false;
    }

    @Override
    public String getRule() {
        return "${cursor}" + super.getRule();
    }
}
```