<%*
// ===== 日记日期：默认今天，也可以补录历史日期 =====
const todayISO = tp.date.now("YYYY-MM-DD");
const dateInput = await tp.system.prompt("日记日期（YYYY-MM-DD，回车=今天）", todayISO);
const rawDate = (dateInput && dateInput.trim()) ? dateInput.trim() : todayISO;

// 统一成 YYYY-MM-DD；格式不对就回退今天
let dateISO = todayISO;
const dateMatch = rawDate.match(/^(\d{4})-(\d{1,2})-(\d{1,2})$/);
if (dateMatch) {
  dateISO = dateMatch[1] + "-" + String(dateMatch[2]).padStart(2, "0") + "-" + String(dateMatch[3]).padStart(2, "0");
} else {
  new tp.obsidian.Notice("⚠️ 日期格式无效，已回退今天 " + todayISO, 8000);
}

// 锚定日期：后面所有链接、文件名都从它派生
const anchor = moment(dateISO, "YYYY-MM-DD");
const isToday = (dateISO === todayISO);

// 补录历史日期时跳过三问（那天的天气/心情/地点多半已不记得）
let mood = "", weather = "", place = "";
if (isToday) {
  mood = await tp.system.suggester(["😊 开心", "😐 一般", "😔 低落", "😴 疲惫"], ["开心", "一般", "低落", "疲惫"]);
  weather = await tp.system.prompt("今日天气如何？");
  place = await tp.system.prompt("所在位置？");
}
-%>
---
创建日期: <% tp.file.creation_date("YYYY-MM-DD HH:mm") %>
心情: <% mood %>
天气: <% weather %>
地点: <% place %>
tags:
  - Daily
---
最后修改时间：`= dateformat(this.file.mtime, "yyyy-MM-dd HH:mm:ss")`
<%*
// 周期链接（月/周）：目标存在才输出，避免制造断链
// 健康链接例外：不管健康页在不在都输出——红链就是补录入口，点一下就能建
const _day = anchor.format("YYYY-MM-DD");
const _mPath = `Calendar/Journals/Monthly/${anchor.format("YYYY")}-${anchor.format("MM")}.md`;
const _wPath = `Calendar/Journals/Weekly/${anchor.format("GGGG")}/${anchor.format("GGGG")}-W${anchor.format("WW")}.md`;
const _has = p => !!tp.app.vault.getAbstractFileByPath(p);
if (_has(_mPath)) tR += `本月对应月记：[📅 本月月记](Calendar/Journals/Monthly/${anchor.format("YYYY")}-${anchor.format("MM")}.md)\n`;
if (_has(_wPath)) tR += `本周对应周记：[📅 本周周记](Calendar/Journals/Weekly/${anchor.format("GGGG")}/${anchor.format("GGGG")}-W${anchor.format("WW")}.md)\n`;
tR += `当日健康记录：[🥗 健康数据 ${_day}](Calendar/Health/${anchor.format("YYYY")}/${anchor.format("MM")}/${_day}.md)\n`;
-%>

---
# 📅 日期信息
**今日**: <% anchor.format("YYYY-MM-DD") %>
**周几**: <% anchor.format("dddd") %>

# 🎯 今日目标



# 📝 记录与反思
## 重要事件/学习收获/感恩时刻/改进思考




# 🔗 相关笔记

<%*
// ===== 落位：把新笔记移到目标目录，并按规则改名 =====
// ⚠️ 本段在 11 个模板中各有一份完全相同的副本；改动必须 11 处同步（见 README/模板系统-设计 §3）
// ⚠️ 坑：tp.file.path() 返回「系统绝对路径 + 扩展名」，与 vault 相对路径比较恒为不等 → 必须用 tp.file.path(true)
const TARGET_DIR = `Calendar/Journals/Daily/${anchor.format("YYYY")}/${anchor.format("MM")}`;   // ← 每个模板只改这一行
const RENAME_TO  = anchor.format("YYYY-MM-DD");   // ← 有日期命名规则的模板改这里（null = 沿用笔记标题）

const currentPath = tp.file.path(true);   // 当前文件在 vault 内的相对路径（含 .md）

// ① 决定最终文件名
let finalName = RENAME_TO;
if (!finalName) {
  finalName = tp.file.title;
  if (/^Untitled( \d+)?$/.test(finalName)) {   // 标题还是默认的 Untitled → 问用户
    const answer = await tp.system.prompt("这篇笔记叫什么？");
    finalName = (answer && answer.trim()) ? answer.trim() : "";   // 取消或留空 → 放弃落位
  }
}

if (!finalName) {
  new tp.obsidian.Notice("已取消落位，文件保持在当前位置", 5000);
} else {
  const targetPath = TARGET_DIR + "/" + finalName;   // 不含扩展名，给 tp.file.move 用
  const targetFile = targetPath + ".md";             // 含扩展名，给路径查询用

  // ② 已经在正确位置 → 不再移动，交给 Templater 写内容
  if (currentPath === targetFile) {
    // 什么都不做
  } else {
    // ⚠️ 用 getAbstractFileByPath 而不是 find_tfile：
    //    find_tfile 是「链接解析」语义（按文件名找候选再比对路径），
    //    存在性判断需要精确路径，避免同名文件造成误判。
    const existing = tp.app.vault.getAbstractFileByPath(targetFile);

    if (!existing) {
      // ③ 目标不存在 → 直接移入 + 改名
      await moveTo(targetPath);
    } else if (existing.stat && existing.stat.size === 0) {
      // ④ 目标是 0 字节空壳（上次模板中断留下的）→ 删掉空壳再落位
      //    0 字节没有内容可丢，直接永久删除，不制造 .trash 残骸
      try {
        await tp.app.vault.delete(existing);
        await moveTo(targetPath);
      } catch (e) {
        new tp.obsidian.Notice("⚠️ 空壳清理失败：" + e.message + "\n请手动删除 " + targetFile + " 后重试", 8000);
      }
    } else {
      // ⑤ 目标已有内容 → 提示 + 跳过去 + 把本次新建的文件丢进回收站
      new tp.obsidian.Notice("✅ " + finalName + " 已存在，已为你打开", 5000);
      const currentFile = tp.app.vault.getAbstractFileByPath(currentPath);
      const cleanup = async () => {
        try {
          await tp.app.workspace.getLeaf(false).openFile(existing);
          if (currentFile && currentFile.path !== existing.path) {
            await tp.app.vault.trash(currentFile, false);
          }
        } catch (e) {
          new tp.obsidian.Notice("已打开 " + finalName + "，但临时文件清理失败，请手动删除 " + currentPath, 8000);
        }
      };
      // 必须等模板渲染结束后再清理：要删的正是「当前正在渲染的文件」
      if (tp.hooks && tp.hooks.on_all_templates_executed) tp.hooks.on_all_templates_executed(cleanup);
      else setTimeout(cleanup, 500);
    }
  }
}

// 统一的落位动作：一步完成「移入目录 + 改名」
async function moveTo(destination) {
  try {
    await tp.file.move(destination);
  } catch (e) {
    new tp.obsidian.Notice("⚠️ 落位失败：" + e.message + "\n文件仍在 " + currentPath + "，请手动移动。", 8000);
  }
}
%>
