Для реализации сложной логики которая не предусмотрина модом, мы предоставляем поддержку таких модов как 
([CraftTweaker](https://www.curseforge.com/minecraft/mc-mods/crafttweaker), [KubeJs](https://www.curseforge.com/minecraft/mc-mods/kubejs))

### Доступный функционал
- Создавать свои проверки для `dev.sixik.sdmshop2.libs.shop.scripting.ScriptConditionComponent`
- Создавать свои нагрыд для `dev.sixik.sdmshop2.libs.shop.scripting.ScriptRewardComponent`
- Создавать свои магазины через скриптинг
- Управлять посчётом цены у товара

# События

## ScriptConditionEvent (Кастомное условие)
При добавлении компонента `dev.sixik.sdmshop2.libs.shop.scripting.ScriptConditionComponent` вы указываете `ID` скрипта для
ослеживания вызова. В примере будет использоваться `ID` `my_script_id`

### KubeJS
```js
SDMShop.register(event => {

    event.registerConditionEvent((player, component, scriptId) => {
        
        // Проверяем есть ли у игрока стадия
        if(scriptId == "my_script_id") {
            return player.stages.has("one");
        }
        
        // По умолчанию мы должны вернуть true чтобы другие условия не поломались
        return true;
    });
});
```

### CraftTweaker
```ts
import mods.sdmshop.scripting.ShopScripting;

ShopScripting.registerConditionEvent((player, component, scriptId) => {

    // Проверяем есть ли у игрока в инвентаре булыжник
    if(scriptId == "my_script_id") {
        return (<item:minecraft:cobblestone> in player.inventory);
    }

    // По умолчанию мы должны вернуть true чтобы другие условия не поломались
    return true;
});
```
