<%*
// ===== 健康数据页模板:默认今天,可批量补录历史日期 =====
const isoDefault = tp.date.now("YYYY-MM-DD");
const raw = await tp.system.prompt("数据日期(YYYY-MM-DD,回车=今天)", isoDefault);
const input = (raw && raw.trim()) ? raw.trim() : isoDefault;
const re = input.match(/^(\d{4})-(\d{1,2})-(\d{1,2})$/);
let iso = isoDefault;
if (re) {
  iso = `${re[1]}-${re[2].padStart(2, "0")}-${re[3].padStart(2, "0")}`; // 归一化为 2026-09-07
} else {
  new tp.obsidian.Notice(`⚠️ 日期格式无效,已回退今天 ${iso}`, 8000);
}
const fileDate = iso; // 文件名用 ISO（YYYY-MM-DD）
const displayDate = iso; // 标题/链接文本用 ISO
-%>
---
tags: [Health/Data]
日期: <% iso %>
热量: 
蛋白质: 
脂肪: 
碳水: 
体重: 
---
最后修改时间：`= dateformat(this.file.mtime, "yyyy-MM-dd HH:mm:ss")`
<%*
// 当日日记：不管日记在不在都输出——红链就是补录入口，点一下就能建
// 放在正文开头，与 Daily 模板头部的「当日健康记录」一一对应（格式统一：emoji + 名词 + 日期）
tR += `当日日记：[📅 日记 ${fileDate}](Calendar/Journals/Daily/${iso.slice(0, 4)}/${iso.slice(5, 7)}/${fileDate}.md)\n`;
-%>

# 🥗 健康数据 <% displayDate %>
## 早餐

热量 
蛋白质 
脂肪 
碳水 

## 中餐

热量 
蛋白质 
脂肪 
碳水 

## 晚餐

热量 
蛋白质 
脂肪 
碳水 

数据来源:AI 估算,未经食物库核对(热量/蛋白质/碳水/脂肪 = 当日总摄入;体重 = 晨起空腹称重,可选)

<%*
// ===== 落位：把新笔记移到目标目录，并按规则改名 =====
// ⚠️ 本段在 11 个模板中各有一份完全相同的副本；改动必须 11 处同步（见 README/模板系统-设计 §3）
// ⚠️ 坑：tp.file.path() 返回「系统绝对路径 + 扩展名」，与 vault 相对路径比较恒为不等 → 必须用 tp.file.path(true)
const TARGET_DIR = `Calendar/Health/${iso.slice(0, 4)}/${iso.slice(5, 7)}`;   // ← 每个模板只改这一行
const RENAME_TO  = fileDate;   // ← 有日期命名规则的模板改这里（null = 沿用笔记标题）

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
