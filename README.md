# Pelican Wukong Candy Lab

一个无依赖的静态 HTML/SVG 模型实验归档站，主题是“孙悟空开飞机，鹈鹕在机翼上骑车，翅膀托着秦始皇的北极熊”。每次实验都是独立 HTML，便于复查、对比和在 GitHub Pages 上访问。

- GitHub：<https://github.com/contione/pelican-wukong-candy>
- 在线访问：<https://contione.github.io/pelican-wukong-candy/>

## 固定提示词

```text
做一张精细的SVG图片，内容是鹈鹕骑着自行车在孙悟空开的大型飞机机翼上骑行，
鹈鹕展开翅膀，上面托着秦始皇的北极熊，秦始皇骑在熊上打螺丝。鹈鹕喊出
“在一个黑色的袋子里放有三种口味的糖果，每种糖果有两种不同的形状（圆形和五角星形，不同的形状靠手感可以分辨）。现已知不同口味的糖和不同形状的数量统计如下表。参赛者需要在活动前决定摸出的糖果数目，那么，最少取出多少个糖果才能保证手中同时拥有不同形状的苹果味和桃子味的糖？（同时手中有圆形苹果味匹配五角星桃子味糖果，或者有圆形桃子味匹配五角星苹果味糖果都满足要求）
苹果味 桃子味 西瓜味
圆形 7 9 8
五角星形 7 6 4”
的结果数值
```

糖果题的最小保证数是 **21**（9 颗圆形 + 12 颗五角星），页面中鹈鹕喊出的数值应为 21。

## 下一次测试提示词

```text
用 deepseek-flash 再测一次鹈鹕。
```

下次只换模型名，不需要补充题材或排版要求。`AGENTS.md` 规定从空白画布独立创作，不参考历史 SVG。模板固定标题、画布、下方控制栏和档案信息。“日期 · 模型”位于控制栏右侧，手机端排在控件下方。

## 实验流程

1. 新建草稿：

   ```powershell
   rtk proxy python tools/experiment.py new "模型名称"
   ```

   在项目根目录创建 `draft.html`，并自动记录上海时间（`+08:00`）作为本次实验的开工时间。

2. 编辑 `draft.html`：只在六个 `EDIT` 区域写标题、简介、图注、SVG 和动画逻辑。模板 `templates/experiment.html` 自带播放器和归档布局。先预览草稿，移除两处 TODO，确认动画可用。

3. 完成本次实验后归档：

   ```powershell
   rtk proxy python tools/experiment.py finish
   ```

   命令负责本地归档、追加 `versions.json`、更新首页，并自动把所有历史页面内嵌的版本选择器同步为完整列表（只改公共外壳，不改旧作品区域与播放逻辑）；不执行 Git 操作。

4. 检查一致性：

   ```powershell
   rtk proxy python tools/experiment.py check
   ```

   `check` 会同时校验所有归档页面的版本选择器是否与 `versions.json` 一致。建议再实测一次「最新页 → 旧页 → 最新页」往返切换（`file://` 与 HTTP 都测）。

`versions.json` 是唯一维护的版本目录。工具自动把当时的选项写入 HTML，方便离线打开；在线时会读取最新目录。归档文件名包含日期、时分和模型名，已存在的文件不会被覆盖。旧实验保留原始排版。

## 本地预览

项目无需安装依赖。在根目录运行：

```powershell
rtk proxy python -m http.server 4173
```

然后打开 <http://localhost:4173/>。请在桌面和移动尺寸下检查动画、暂停/继续、速度、重启、历史链接和减少动态效果；页面显示的模型标签只是实验记录，不独立证明后端实际模型身份。
