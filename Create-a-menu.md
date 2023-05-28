# Basic
1. Create a JSON file in "<ServerDir>/plugins/LKMenu/menus" directory (e.g. D:\MyPaperServer\plugins\LKMenu\menus\mymenu.json)
2. First, write `{}` in this file.
3. Then, write `height` option. This option must be interger. **Don't less than 1 and greater than 6! **

```json
    "height": 6,
```
4. Write `title` option. You can use "&" and "§" colors but if you want to use "&" you need write `&$`.

This option is optional. If you not set this option, it will be set to untitled menu title.

```json
    "title": "&lAn example of menu &c&$",
```
5. Write `items` array. 

```json
    "items": []
```

6. Write an item!
Next, we will add an item. First, add `{}` in `[]`.
```json
    "items": [{
        
    }]
```

6-1. Set item index.

You need set item index to make LKMenu know what is the item index.

This option must be interger. 
> Minimum index: 0
> Maximum index: 9×`"height"`-1

For example, this item's index is 4.

```json
        "index": 4, 
``` 

6-2. Set item's ID.

Set item's ID to make rendering this item on the menu.

**
HINT: DO NOT USE NUMBER ID!
      This option supports prefix "minecraft:". 
**

```json
        "id": "minecraft:iron_ingot",
```

7. Save this file.
8. add menu in config.yml.
```yaml
...
enabled-menus: 
......
 - **mymenu** # (Don't append ".json"!)
```
9. Type `/lkmenu reload` in server if server is running. 
10. Type `/openmenu mymenu`, you will see it! 

# Manual
<writing...>