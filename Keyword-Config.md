Inside your minecraft folder, in the `config` folder, and inside the `thirst` folder, you'll find the `keyword.toml` file. If items have the name contained a keyword in files, then the item will be considered able to quench players' thirst.

## Difference about Drink, Soup, Fruit
There are three types that will recover different levels of thirst.

## Removing items
In case of an item named "dried apple", if you don't want this item to be recognized as a fruit because it contains the "Apple" keyword, you can add "dried" to the "BlackList" keyword.

## About priority
item_settings/BlackList > item_settings/drink = item_settings/foods > keyword/BlackList > keyword/drink > keyword/soup > keyword/fruit

So don't rely too much on keywords. If there are any mistakes, add items one by one as much as possible.

## About Format
This is actually a regular expression. If you know what this is, do whatever you like. If not, just follow the example.

`(XXXX|XXXXX)` Split each item with a vertical bar (|).





