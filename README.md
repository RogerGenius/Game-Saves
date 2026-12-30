# 游戏云存档

#### 介绍
备份Steam通关游戏的存档。

Steam ID：指自己的Steam好友代码。

#### 游戏存档路径：顺序与仓库文件夹顺序一致
- Dying Light：Steam安装目录\userdata\Steam ID\239140\remote
- STEINS;GATE 0：文档\My Games\mages_steam\STEINS GATE 0\zhc
- STEINS;GATE：文档\My Games\mages_steam\STEINS;GATE\zhc
- Summer Pockets：Steam安装目录\steamapps\common\Summer Pockets\savedata_zh
- Summer Pockets REFLECTION BLUE：Steam安装目录\userdata\Steam ID\3418570\remote
- 《消逝的光芒：困兽》：Steam安装目录\userdata\Steam ID\3008130\remote\out
- 不/存在的你，和我：C:\Users\用户名\AppData\LocalLow\Nino\TheNOexistenceNofyouANDme\NaninovelData\Saves
- 侏罗纪世界：进化 2：保存的游戏\Frontier Developments\Jurassic World Evolution 2
- 傲慢的怪兽公主与名侦探使魔：Steam安装目录\steamapps\common\傲慢的怪獸公主與名偵探使魔\The Detective Servant_Data\StreamingAssets\Formal
- 怠惰的怪兽公主不想工作：Steam安装目录\steamapps\common\KaijuPrincess\KaijuPrincess_Data
- 恋爱绮谭 不存在的回忆：C:\Users\用户名\AppData\LocalLow\Never Knowns Best\MysteryLover2.5\Utage\SaveMysteryLover
- 暴食的怪兽公主：惑星美食之旅：Steam安装目录\steamapps\common\Kaiju Princess 2\Kaiju Princess 2_Data\SaveData
- 沙耶之歌：C:\Users\用户名\AppData\Roaming\Nitroplus
  - saya_ch_steam：放置在 C:\Users\用户名\AppData\Roaming\Nitroplus 下
  - 由于云存档读取的是 `saya_ch`，游戏读取的是 `saya_ch_steam`，为了云存档正常，需以管理员身份运行 `cmd` 并执行以下命令：
    ```cmd
    mklink /D "C:\Users\用户名\AppData\Roaming\Nitroplus\saya_ch" "C:\Users\用户名\AppData\Roaming\Nitroplus\saya_ch_steam"
    ```
  - 注意：该游戏有 2 种存档存储路径：
    - 未打补丁时：
      - 云存档交互目录：C:\Users\用户名\AppData\Roaming\Nitroplus\saya_ch\1.00S
      - 游戏读取存档目录：C:\Users\用户名\AppData\Roaming\Nitroplus\saya_ch_steam\1.00S
    - 打补丁时：
      - 云存档交互目录：C:\Users\用户名\AppData\Roaming\Nitroplus\saya_ch\1.00
      - 游戏读取存档目录：C:\Users\用户名\AppData\Roaming\Nitroplus\saya_ch_steam\1.00
- 消逝的光芒2: 重装上阵版：Steam安装目录\userdata\Steam ID\534380\remote\out
- 生化危机2 重制版：Steam安装目录\userdata\Steam ID\883710\remote\win64_save
- 饿殍：明末千里行：C:\Users\用户名\AppData\LocalLow\ZeroCreation\The Hungry Lamb\Utage\SaveStarveling
