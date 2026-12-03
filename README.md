# EAN-13, EAN-8 & UPC-A Barcode Generator

Excel だけで JAN（EAN-13 / EAN-8）と UPC-A バーコードを一括作成するツールです。生成は PC 上で完結し、外部にデータを送りません。

**English Windows — Buy Me a Coffee ($8):** [buymeacoffee.com/k_tech_studio/e/605204](https://buymeacoffee.com/k_tech_studio/e/605204)  
**English Mac — Buy Me a Coffee ($8):** [buymeacoffee.com/k_tech_studio/e/605228](https://buymeacoffee.com/k_tech_studio/e/605228)  
**日本語 Windows（note・¥1,000）:** [note.com/ktech_dev/n/nf2fc9e3e7bc0](https://note.com/ktech_dev/n/nf2fc9e3e7bc0)  
**日本語 Mac（note・¥1,000）:** [note.com/ktech_dev/n/n2de43b9c2950](https://note.com/ktech_dev/n/n2de43b9c2950)  
**見る（LP）:** [jancode-psi.vercel.app](https://jancode-psi.vercel.app/)

[English](#english) | [日本語](#japanese)

---

<a name="english"></a>
## English

Create scanner-ready EAN-13, EAN-8, and UPC-A barcodes in Excel. No web upload.

**Terminology:** EAN-13 carries a GTIN-13, EAN-8 carries a GTIN-8, and UPC-A carries a GTIN-12. In Japan, EAN-13 and EAN-8 are commonly called JAN codes.

**[Buy Windows — $8](https://buymeacoffee.com/k_tech_studio/e/605204)** · **[Buy Mac — $8](https://buymeacoffee.com/k_tech_studio/e/605228)** · **[Japanese Mac — note](https://note.com/ktech_dev/n/n2de43b9c2950)** · **[Landing page](https://jancode-psi.vercel.app/?lang=en)**

This GitHub repo is the landing page only. The workbook is **not** in this repository. English buyers get the zip from Buy Me a Coffee. Japanese buyers use [note Windows](https://note.com/ktech_dev/n/nf2fc9e3e7bc0) or [note Mac](https://note.com/ktech_dev/n/n2de43b9c2950) (¥1,000). There is no setup support; the User Manual sheet is the guide.

- Windows extra: Excel 2016 or later. Includes UPC-A (12-digit).
- Mac extra: Microsoft Excel for Mac. JAN / EAN-13 and EAN-8 only. No UPC-A.

### What you get

* `.xlsm` (current Excel) and `.xls` (legacy Excel)
* English and Japanese manuals
* Batch generation (about 1,000 items)
* 13-digit EAN-13, 12-digit UPC-A, 8-digit EAN-8
* Check digit verification
* Error highlighting for bad codes
* Fully offline VBA — no network calls

### Requirements

* Windows 10 / 11
* Excel 2016 or later (32-bit and 64-bit)
* **Not supported on this Windows extra:** Mac Excel, iPad, Google Sheets, LibreOffice. English Mac: [BMC extra](https://buymeacoffee.com/k_tech_studio/e/605228). Japanese Mac: [note](https://note.com/ktech_dev/n/n2de43b9c2950).

### Privacy

Barcodes are generated inside Excel on your PC. This site does not collect your barcode lists.

---

<a name="japanese"></a>
## 日本語

スキャナが迷わない JAN / EAN / UPC-A バーコードを、Excel だけで一括作成します。

**[note Windows — ¥1,000](https://note.com/ktech_dev/n/nf2fc9e3e7bc0)** · **[note Mac — ¥1,000](https://note.com/ktech_dev/n/n2de43b9c2950)** · **[紹介ページ](https://jancode-psi.vercel.app/)**

英語 Windows 版は [Buy Me a Coffee で販売中](https://buymeacoffee.com/k_tech_studio/e/605204) です（$8）。  
英語 Mac 版は [こちら](https://buymeacoffee.com/k_tech_studio/e/605228) です（$8）。

この GitHub は紹介サイト（LP）の置き場です。**Excel 本体はこのリポジトリに入っていません。** 日本語は note、英語は Buy Me a Coffee から zip を受け取ります。

### 届くもの

* `.xlsm`（現行 Excel）と `.xls`（旧形式）
* 英語・日本語マニュアル
* 一括作成（約 1,000 件）
* 13桁のJAN、12桁のUPC-A、8桁の短縮JAN
* チェックデジットの確認
* 誤りを青で検知
* 完全オフライン（外部通信なし）

### 動作環境

* Windows 10 / 11
* Excel 2016 以降（32bit / 64bit）
* **この Windows 向け案内の非対応:** Mac 版 Excel、iPad、スプレッドシート、LibreOffice。日本語 Mac は [note](https://note.com/ktech_dev/n/n2de43b9c2950)。英語 Mac は [BMC](https://buymeacoffee.com/k_tech_studio/e/605228)。

### プライバシー

生成は PC 上の Excel（VBA）内で完結します。この LP は商品番号リストを保存しません。

---

## このリポジトリ

静的な紹介ページです。

```
index.html
assets/barcode.mp4
images/ogp-main.jpg
```

技術メモ: [k-tech-jancode-docs](https://github.com/crossbeat461-a11y/k-tech-jancode-docs)  
Studio: [k-tech-lab.vercel.app](https://k-tech-lab.vercel.app/)  
英語 Windows: [Buy Me a Coffee](https://buymeacoffee.com/k_tech_studio/e/605204)  
英語 Mac: [Buy Me a Coffee](https://buymeacoffee.com/k_tech_studio/e/605228)  
日本語 Windows: [note](https://note.com/ktech_dev/n/nf2fc9e3e7bc0)  
日本語 Mac: [note](https://note.com/ktech_dev/n/n2de43b9c2950)  
寄付: [Buy Me a Coffee](https://buymeacoffee.com/k_tech_studio)

免責: 現状有姿です。利用は自己責任でお願いします。詳細は [LP](https://jancode-psi.vercel.app/) にもあります。

© K-Tech Studio
