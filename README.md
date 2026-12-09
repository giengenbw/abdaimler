<p align="center">
  <img src="assets/logo.png" alt="Daimler AB checker" width="128" />
</p>

<h1 align="center">Daimler AB checker</h1>

<p align="center">Internal local checker that compares a Daimler Truck Bestellunterlagen PDF with an Auftragsbestätigung (AB) PDF.</p>

<p align="center">
  <a href="#readme-en"><img alt="English" src="https://img.shields.io/badge/English-EN-0F766E?style=for-the-badge" /></a>
  <a href="#readme-de"><img alt="Deutsch" src="https://img.shields.io/badge/Deutsch-DE-0F766E?style=for-the-badge" /></a>
  <a href="#readme-zh"><img alt="中文" src="https://img.shields.io/badge/%E4%B8%AD%E6%96%87-ZH-0F766E?style=for-the-badge" /></a>
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img alt="version" src="https://img.shields.io/badge/version-n%2Fa-0F172A?style=flat-square" />
  <img alt="status" src="https://img.shields.io/badge/status-internal-B45309?style=flat-square" />
</p>

<a id="readme-en"></a>

## English

### Overview

This repository contains internal scripts that read two local PDFs — Daimler order documents (`Bestellunterlagen`) and the supplier order confirmation (`Auftragsbestätigung`, AB) — and write a code-by-code review. The scripts do not call SAP. A result without missing codes is not an approval of price, contract, delivery, or vehicle specification.

There is no `requirements.txt` and no `LICENSE` file. The `.txt` files are prompt notes, some with embedded source. They are not entry points.

### What it does

Three checkers share the same command shape. Defaults, if you omit paths, are `BESTELLUNG.pdf` and `AB.pdf`. `-o` / `--output` defaults to `Daimler_AB_Check_Report`.

- `daimler_ab_checker_v1.py` reads pages with pdfplumber `extract_text`.
- `daimler_ab_checker_v2.py` rebuilds lines from word coordinates instead of relying on `extract_text` line breaks.
- `daimler_ab_checker_v3.py` keeps the coordinate line grouping, starts page-1 code extraction at the vehicle-equipment section, and uses tighter rules for model, wheelbase, power, price, delivery, and order number. J-code / series-code alternatives stay `REVIEW`. The module docstring says OCR tolerance is kept; there is no `--no-ocr` flag.

For each Bestellunterlagen code the status is `OK` (present in the AB), `MISSING`, `REVIEW` (similar description, not a silent pass), or `IGNORED` (`Ohne`). Extra AB codes are listed and treated as allowed. Key fields compared as text are project, model, wheelbase, power, net price, and delivery (`OK` only when both sides are present and one normalized value contains the other; otherwise `REVIEW`). The AB order number is `INFO` and is not a pass/fail field.

Outputs next to the `-o` base name:

- `<base>.json`
- `<base>_Codes.xlsx` with sheets `Code Check` and `Key Fields`
- `<base>_ZH.html`
- `<base>_DE.html`

Overall Chinese text is `不正确，存在缺失Code` when any code is `MISSING`, else `需人工复核` when a code or key field is `REVIEW`, else `Code检查通过`. The German strings are `Nicht korrekt, Codes fehlen`, `Manuelle Prüfung erforderlich`, and `Code-Prüfung bestanden`. Exit code `2` if any code is `MISSING`, otherwise `0`. If the Excel file is open, writing raises an error asking you to close it or choose another `-o` name.

`cleanup_outputs.py` previews top-level files and deletes them only with `--yes`. It keeps Python, Markdown, dependency manifests, and Git metadata. It does not recurse and does not delete directories.

### Repository layout

- `daimler_ab_checker_v1.py`, `daimler_ab_checker_v2.py`, `daimler_ab_checker_v3.py` — successive checkers. V3 is the latest in this tree.
- `cleanup_outputs.py` — preview or delete generated files in one folder.
- `提示词v2.TXT`, `内嵌Python代码_中德文AB对比报告提示词.txt`, `unimogab.txt` — prompt notes, not executed by the checkers.

### Requirements

- Python 3 with `pdfplumber`, `pandas`, and `openpyxl`. The scripts exit immediately if `pdfplumber` or `pandas` cannot be imported, and they tell you to install with `python -m pip install pdfplumber` or `python -m pip install pandas openpyxl`.
- No Poppler or OCR command-line switch is implemented in these three files.
- No pinned requirements file is in the repository.

### Quick start

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install pdfplumber pandas openpyxl
python daimler_ab_checker_v3.py private_input/BESTELLUNG.pdf private_input/AB.pdf -o private_output/Daimler_AB_Check_Report
```

On Windows PowerShell, activate with `.\.venv\Scripts\Activate.ps1` and use backslashes in paths. With no arguments the script looks for `BESTELLUNG.pdf` and `AB.pdf` in the current directory.

```bash
python cleanup_outputs.py
python cleanup_outputs.py --yes
```

### Notes

- Use only approved company equipment. PDFs and the JSON, Excel, and HTML outputs can contain order numbers, codes, prices, and addresses. Do not commit them or send them to public storage, online OCR, or unapproved services.
- Code detection is a short alphanumeric token with stop-word filtering aimed at the current Daimler layout, including section titles such as `FAHRZEUGAUSSTATTUNG` and `FAHRGESTELLAUSFUEHRUNG`. A template change can break extraction. Multiple vehicles or prices are not split into separate cases.
- Text equality is not the same as commercial equality. Payment terms, plant address, and delivery wording are not a dedicated semantic review beyond the key-field string check.
- `cleanup_outputs.py --yes` deletes every non-kept file in the top level of the chosen directory. The docstring example path `C:\abman` is only an example; pass the directory you intend to clean.
- This repository has no `LICENSE` file.

<a id="readme-de"></a>

## Deutsch

### Überblick

Dieses Repository enthält interne Skripte, die zwei lokale PDFs lesen: Daimler-Bestellunterlagen und die Auftragsbestätigung (AB). Sie erzeugen eine Prüfung je Code. SAP wird nicht aufgerufen. Ein Lauf ohne fehlende Codes ist keine Freigabe von Preis, Vertrag, Liefertermin oder Fahrzeugspezifikation.

Eine `requirements.txt` und eine `LICENSE`-Datei fehlen. Die `.txt`-Dateien sind Prompt-Notizen, teilweise mit eingebettetem Quelltext, und keine Startpunkte.

### Funktionsumfang

Drei Checker haben dieselbe Aufrufform. Ohne Pfade gelten `BESTELLUNG.pdf` und `AB.pdf`. `-o` / `--output` ist standardmäßig `Daimler_AB_Check_Report`.

- `daimler_ab_checker_v1.py` liest Seiten mit pdfplumber `extract_text`.
- `daimler_ab_checker_v2.py` setzt Zeilen aus Wortkoordinaten neu zusammen und verlässt sich nicht auf die Zeilenumbrüche von `extract_text`.
- `daimler_ab_checker_v3.py` behält die Koordinatengruppierung, beginnt auf Seite 1 bei der Fahrzeugausstattung und verwendet engere Regeln für Modell, Radstand, Leistung, Preis, Liefertermin und Auftragsnummer. J-Code- / Seriencode-Alternativen bleiben `REVIEW`. Der Modulkommentar nennt OCR-Toleranz; ein Schalter `--no-ocr` existiert nicht.

Je Bestellunterlagen-Code: `OK` (in der AB vorhanden), `MISSING`, `REVIEW` (ähnliche Beschreibung, kein stilles Bestehen) oder `IGNORED` (`Ohne`). Zusätzliche AB-Codes werden gelistet und als zulässig behandelt. Als Text verglichen werden Projekt, Modell, Radstand, Leistung, Nettopreis und Liefertermin (`OK` nur, wenn beide Seiten vorhanden sind und ein normalisierter Wert den anderen enthält, sonst `REVIEW`). Die AB-Auftragsnummer ist `INFO` und kein Bestehen/Fehler-Feld.

Ausgaben zum `-o`-Basisnamen:

- `<base>.json`
- `<base>_Codes.xlsx` mit den Blättern `Code Check` und `Key Fields`
- `<base>_ZH.html`
- `<base>_DE.html`

Chinesischer Gesamttext: `不正确，存在缺失Code` bei einem `MISSING`-Code, sonst `需人工复核` bei `REVIEW` an Code oder Schlüsselfeld, sonst `Code检查通过`. Deutsch: `Nicht korrekt, Codes fehlen`, `Manuelle Prüfung erforderlich`, `Code-Prüfung bestanden`. Exit-Code `2`, wenn ein Code `MISSING` ist, sonst `0`. Ist die Excel-Datei geöffnet, bricht das Schreiben mit dem Hinweis ab, sie zu schließen oder einen anderen `-o`-Namen zu wählen.

`cleanup_outputs.py` zeigt Dateien der obersten Ebene und löscht sie nur mit `--yes`. Behalten werden Python, Markdown, Abhängigkeitsdateien und Git-Metadaten. Keine Rekursion, keine Verzeichnisse.

### Verzeichnisstruktur

- `daimler_ab_checker_v1.py`, `daimler_ab_checker_v2.py`, `daimler_ab_checker_v3.py` — aufeinanderfolgende Checker. V3 ist die neueste Datei in diesem Baum.
- `cleanup_outputs.py` — Vorschau oder Löschen erzeugter Dateien in einem Ordner.
- `提示词v2.TXT`, `内嵌Python代码_中德文AB对比报告提示词.txt`, `unimogab.txt` — Prompt-Notizen, von den Checkern nicht ausgeführt.

### Voraussetzungen

- Python 3 mit `pdfplumber`, `pandas` und `openpyxl`. Fehlt `pdfplumber` oder `pandas`, beenden die Skripte sofort und nennen `python -m pip install pdfplumber` bzw. `python -m pip install pandas openpyxl`.
- In diesen drei Dateien gibt es keinen Poppler- oder OCR-Schalter.
- Eine festgeschriebene Anforderungsdatei liegt nicht im Repository.

### Schnellstart

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install pdfplumber pandas openpyxl
python daimler_ab_checker_v3.py private_input/BESTELLUNG.pdf private_input/AB.pdf -o private_output/Daimler_AB_Check_Report
```

Unter Windows PowerShell mit `.\.venv\Scripts\Activate.ps1` aktivieren und Pfade mit umgekehrten Schrägstrichen angeben. Ohne Argumente sucht das Skript `BESTELLUNG.pdf` und `AB.pdf` im aktuellen Verzeichnis.

```bash
python cleanup_outputs.py
python cleanup_outputs.py --yes
```

### Hinweise

- Nur auf freigegebener Firmenhardware ausführen. PDFs sowie JSON-, Excel- und HTML-Ausgaben können Bestellnummern, Codes, Preise und Adressen enthalten. Nicht committen und nicht an öffentliche Speicher, Online-OCR oder nicht freigegebene Dienste senden.
- Die Code-Erkennung sucht kurze alphanumerische Token mit Stoppwortfilter für das aktuelle Daimler-Layout, einschließlich Abschnitten wie `FAHRZEUGAUSSTATTUNG` und `FAHRGESTELLAUSFUEHRUNG`. Eine Vorlagenänderung kann die Extraktion brechen. Mehrere Fahrzeuge oder Preise werden nicht in getrennte Fälle aufgeteilt.
- Gleicher Text ist nicht dasselbe wie gleiche kaufmännische Bedeutung. Zahlungsbedingungen, Werkadresse und Lieferformulierung haben über den Zeichenvergleich der Schlüsselfelder hinaus keine eigene semantische Prüfung.
- `cleanup_outputs.py --yes` löscht jede nicht behaltene Datei in der obersten Ebene des angegebenen Verzeichnisses. Der Beispielpfad `C:\abman` im Docstring ist nur ein Beispiel.
- Eine `LICENSE`-Datei ist nicht vorhanden.

<a id="readme-zh"></a>

## 中文

### 概述

本仓库是内部脚本，读取两份本地 PDF：Daimler 订购资料（Bestellunterlagen）与供应商订单确认书（Auftragsbestätigung，AB），并按配置码逐条复核。脚本不调用 SAP。没有缺失码不等于价格、合同、交期或车辆规格已获批准。

没有 `requirements.txt`，也没有 `LICENSE` 文件。`.txt` 文件是提示词笔记，部分内嵌源码，不是程序入口。

### 功能

三个检查器的命令形式相同。省略路径时默认 `BESTELLUNG.pdf` 与 `AB.pdf`。`-o` / `--output` 默认为 `Daimler_AB_Check_Report`。

- `daimler_ab_checker_v1.py` 用 pdfplumber 的 `extract_text` 读页。
- `daimler_ab_checker_v2.py` 按单词坐标重新组行，不依赖 `extract_text` 的换行。
- `daimler_ab_checker_v3.py` 保留坐标组行，第一页从车辆装备段落开始提码，并对车型、轴距、功率、价格、交期和订单号使用更紧的规则。J-Code / Seriencode 替代仍为 `REVIEW`，不会静默通过。模块说明写了 OCR 容错；没有 `--no-ocr` 参数。

订购资料中的每个码：AB 中存在为 `OK`，缺失为 `MISSING`，描述相似但不能静默通过为 `REVIEW`，`Ohne` 为 `IGNORED`。AB 多出的码会列出并视为允许。按文本比较的关键字段为项目号、车型、轴距、功率、净价和交期（两侧都有值且规范化后一方包含另一方才为 `OK`，否则 `REVIEW`）。AB 订单号为 `INFO`，不作为通过或失败项。

相对 `-o` 基础名的输出：

- `<base>.json`
- `<base>_Codes.xlsx`，工作表 `Code Check` 与 `Key Fields`
- `<base>_ZH.html`
- `<base>_DE.html`

任一码为 `MISSING` 时中文结论为 `不正确，存在缺失Code`；否则若码或关键字段为 `REVIEW` 则为 `需人工复核`；否则为 `Code检查通过`。德文为 `Nicht korrekt, Codes fehlen`、`Manuelle Prüfung erforderlich`、`Code-Prüfung bestanden`。有缺失码时退出码为 `2`，否则为 `0`。Excel 正被打开时，写入会报错，提示关闭文件或换一个 `-o` 名称。

`cleanup_outputs.py` 预览目录顶层文件，只有加上 `--yes` 才删除。保留 Python、Markdown、依赖清单和 Git 元数据。不递归，不删除目录。

### 目录结构

- `daimler_ab_checker_v1.py`、`daimler_ab_checker_v2.py`、`daimler_ab_checker_v3.py` — 相继版本。本目录中 V3 最新。
- `cleanup_outputs.py` — 预览或删除一个文件夹中的生成文件。
- `提示词v2.TXT`、`内嵌Python代码_中德文AB对比报告提示词.txt`、`unimogab.txt` — 提示词笔记，检查器不会执行。

### 运行环境

- Python 3，以及 `pdfplumber`、`pandas`、`openpyxl`。无法导入 `pdfplumber` 或 `pandas` 时脚本立即退出，并提示 `python -m pip install pdfplumber` 或 `python -m pip install pandas openpyxl`。
- 这三个文件没有 Poppler 或 OCR 命令行开关。
- 仓库没有锁定依赖的文件。

### 快速开始

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install pdfplumber pandas openpyxl
python daimler_ab_checker_v3.py private_input/BESTELLUNG.pdf private_input/AB.pdf -o private_output/Daimler_AB_Check_Report
```

Windows PowerShell 用 `.\.venv\Scripts\Activate.ps1` 激活，路径使用反斜杠。不带参数时，脚本在当前目录查找 `BESTELLUNG.pdf` 和 `AB.pdf`。

```bash
python cleanup_outputs.py
python cleanup_outputs.py --yes
```

### 说明

- 只在公司批准的设备上运行。PDF 以及 JSON、Excel、HTML 输出可能含订单号、配置码、价格和地址。不要提交，也不要发到公共存储、在线 OCR 或未批准的服务。
- 码识别针对当前 Daimler 版式，提取短字母数字记号并过滤停用词，章节名包括 `FAHRZEUGAUSSTATTUNG` 与 `FAHRGESTELLAUSFUEHRUNG`。模板变化可能导致提取失败。多车辆或多价格不会拆成独立案例。
- 文本相同不等于商务含义相同。付款条件、工厂地址和交期措辞，除关键字段的字符串比较外，没有单独的语义复核。
- `cleanup_outputs.py --yes` 会删除指定目录顶层所有未保留文件。文档字符串中的 `C:\abman` 只是示例路径。
- 本仓库没有 `LICENSE` 文件。
