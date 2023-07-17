Inside your minecraft folder, in the `config` folder, and inside the `thirst` folder, you'll find the `keyword.toml` file. If items have the name contained a keyword in files, then the item will be considered as able to quench players' thirst.

## Difference about Drink, Soup, Fruit
They are three types that will recover different thirst levels.

## Removing items
In case an item named "dried apple", if you don't want this item to be recognized as a fruit because it contains the "Apple" keyword,you can add "dried" to the "BlackList" keyword.

## About priority
item_settings/BlackList > item_settings/drink = item_settings/foods > keyword/BlackList > keyword/drink > keyword/soup > keyword/fruit

So don't rely too much on keywords. If there is some mistakes, adding items one by one as much as possible.

## About Format
This is actually a regular expression. If you know what this is, do what you want as you like. If not just do as example.

`(XXXX|XXXXX)` Split each item with | 





