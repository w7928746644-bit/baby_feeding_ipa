# 🍼 Feedly Baby

一款轻量、高颜值、支持 **iOS / Android / 网页端** 的宝宝喂养与护理记录应用。支持爸妈多端云同步、自定义快捷打卡按钮、锁屏通知中心提醒与科学喂养知识检索。

## ✨ 核心功能

- **🍼 日常喂养与护理打卡**
  - 内置母乳计时/左右侧记录、奶粉毫升数、换尿布、嘘嘘、便便性状记录。
  - 支持**自定义快捷按钮**，可自由设置按钮名称、图标、颜色与默认数值。
- **⏰ 锁屏通知与智能闹钟**
  - 支持**单次间隔倒计时**（打卡后自动顺延下一次提醒时间）与**每日固定时间闹钟**。
  - 集成 Capacitor 原生本地通知，支持 **iOS 通知中心/锁屏持续提醒** 与 **Android 8+ 高优先级锁屏通知通道**。
- **☁️ 家庭云双向同步（Supabase）**
  - 支持绑定独立的 **Supabase** 云端存储与自定义**家庭口令**（支持一键随机生成）。
  - 爸妈使用相同的 Supabase 配置与家庭口令，喂养记录、自定义按钮及闹钟设置实时互通。
- **📊 成长报告与数据安全**
  - 自动统计每日奶量、喂养次数与大小便趋势，支持历史归档按日查看。
  - 支持本地 JSON 导出备份与**智能去重合并恢复**。
- **📖 科学指南与知识搜索**
  - 内置离线宝宝喂养与护理常识库，支持关键词即时搜索与高亮定位。

---

## 📁 目录结构

```text
├── www/
│   ├── index.html               # 应用主程序（单文件完整版）
│   └── apple-touch-icon.png     # 网页桌面图标
├── assets/
│   └── icon-only.png            # 1024×1024 App 桌面图标
├── .github/workflows/
│   ├── build-ipa.yml            # GitHub Actions 自动打包 iOS (.ipa)
│   └── build-apk.yml            # GitHub Actions 自动打包 Android (.apk)
├── capacitor.config.json        # Capacitor 跨平台配置
├── package.json                 # 依赖与构建脚本
└── README.md
```

---

## ☁️ 配置家庭云同步（Supabase）

应用默认以**仅本地模式**运行。如需开启爸妈多端同步，按以下步骤配置一次即可：

1. 前往 [Supabase](https://supabase.com/) 免费创建一个新项目。
2. 打开左侧 **SQL Editor → New query**，粘贴并运行以下建表 SQL（也可以在 App 的「设置备份」页面点击**一键复制**）：

```sql
CREATE TABLE IF NOT EXISTS public.baby_records (
  id TEXT PRIMARY KEY,
  family_code TEXT NOT NULL,
  payload JSONB NOT NULL,
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX IF NOT EXISTS idx_baby_records_family_updated
  ON public.baby_records (family_code, updated_at DESC);

ALTER TABLE public.baby_records ENABLE ROW LEVEL SECURITY;

DROP POLICY IF EXISTS "Allow anon access to baby_records" ON public.baby_records;
CREATE POLICY "Allow anon access to baby_records"
  ON public.baby_records
  FOR ALL
  TO anon, authenticated
  USING (true)
  WITH CHECK (true);

GRANT USAGE ON SCHEMA public TO anon, authenticated;
GRANT ALL ON TABLE public.baby_records TO anon, authenticated;
```

3. 打开 Supabase 后台 **Project Settings → API**，复制 **Project URL** 与 **`anon` `public`** 密钥。
4. 在 App 中进入 **「⚙️ 设置备份 → 家庭云双向同步 → 配置 Supabase 云端存储」**，填入 URL 与 Key 并点击**「保存并连接云端」**，再设置一个**家庭口令**点击**「应用」**即可。

---

## 📱 云端自动打包（GitHub Actions）

将本仓库推送至 GitHub 的 `main` 或 `master` 分支后，可在仓库 **Actions** 页面自动构建双端安装包（也可手动点击 **Run workflow** 触发）：

- **iOS 安装包（`.ipa`）**
  - 工作流：`.github/workflows/build-ipa.yml`（运行于 `macos-latest`）
  - 构建产物：`Babyfeeding-unsigned-ipa`（未签名 `.ipa`，可使用爱思助手、TrollStore、AltStore 或自签工具安装）。
- **Android 安装包（`.apk`）**
  - 工作流：`.github/workflows/build-apk.yml`（运行于 `ubuntu-latest`）
  - 构建产物：`BabyFeeding-Android-apk`（解压后得到 `BabyFeeding-Android.apk`，安卓手机可直接安装）。

---

## 💻 本地开发与调试

如需在本地电脑运行 Capacitor 同步：

```bash
npm install
npx cap sync
```

也可直接用浏览器打开 `www/index.html` 体验完整网页版功能。
