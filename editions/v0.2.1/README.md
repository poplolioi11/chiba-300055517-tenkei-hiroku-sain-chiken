# 《天刑秘録／鎖陰治験》一冊（千葉大學附屬圖書館亥鼻分館 81869，國書 300055517） / Tenkei hiroku and Sain chiken — A Japanese medical manuscript in classical Chinese and Japanese

**0.2.1 定點補校**　[補校表](ERRATA.md)　·　[逐項紀錄](errata.json)　·　[前版](https://doi.org/10.5281/zenodo.25416571)

本版由 AI 參照原圖補校 1 處。前版裁定保留在原校訂紀錄，請併讀補校表。未經真人全文複核。

This release updates the locations listed in the errata after targeted AI image review. The previous review history is preserved. No human verification has been performed.

《天刑秘録／鎖陰治験》是千葉大學附屬圖書館亥鼻分館所藏的日本醫學合抄本（81869）。前篇題青洲華岡先生著，從皮膚與肢體病徵寫到方名，後篇內題《鎖陰治法記》，記述婦科醫案，末署文政七年（1824）。兩篇合讀，可比較日本醫書如何編排病證與個案。

涵蓋館方全部 11 幅影像，提供原欄與連讀文字、原圖連結、疑讀定位、JSON 及 TEI XML。兩份 AI 讀稿回圖後另作定點補校，未經人工審定。未經人工全文校訂。

Tenkei hiroku and Sain chiken share a manuscript at Chiba University Library, Inohana Library (81869). The first text, attributed in the manuscript to Hanaoka Seishū, describes changes in the skin and limbs and lists named remedies. The second, headed Sain chihō ki, presents a gynecological case with a closing date of 1824. Together they document different ways of recording illness in classical Chinese and Japanese in Japan.

All 11 frames are indexed. The edition includes column and reading texts, image links, locations of uncertain readings, JSON and TEI XML. Two independent AI readings were checked against each image. A change list is included. No full human collation.

**v0.2.1** · [本版 GitHub](https://github.com/poplolioi11/chiba-300055517-tenkei-hiroku-sain-chiken/releases/tag/v0.2.1) · [系列 DOI](https://doi.org/10.5281/zenodo.25416386) · [書誌](https://kokusho.nijl.ac.jp/biblio/300055517) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300055517/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300055517-tenkei-hiroku-sain-chiken)

## 閱讀與查證 · Reading and verification

[閱讀 PDF](reading.pdf)　[純文字](reading.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

第 1 幅為攝製卡，第 2 幅是書衣。第 3 幅左面起為前篇，第 7 幅右面篇末，左面另起《鎖陰治法記》，第 10 幅末記，第 11 幅封底。末記的紀年不作抄本年代。館目題名、書衣與內題分開保留。歷史用語與病名照錄，不能直接等同現代診斷或用作醫療建議。

〖 〗表示暫讀，□ 表示未辨，〔 〕內為小字，｜隔開小字的右、左行。連讀版按段合欄，未增補現代句讀。 閱讀 PDF 以〈氏形〉替代字型缺少的「𪜈」(U+2A708)，TXT、JSON 和 TEI 留存碼位。逐欄本共 175 欄原書內文，另存書衣與攝製卡。例「007L01」指第七幅左面由右起第一欄。全形空格表示可見分隔，未按距離等比重現。原幅交界可能在句中，分段、幅號和定位碼為編輯所加。

Columns run top to bottom, right to left. R and L identify the two halves. Frame 001 is a modern card. Frame 002 carries the cover titles. The second text begins at 007L01 and ends in frame 010. In the PDF, 〈氏形〉 stands for U+2A708. The reading edition omits the card and covers. It preserves tentative readings 〖 〗, illegible positions □ and small script 〔 〕 with ｜ between parallel lines. Paragraphs are editorial. The date in the closing note does not establish a copying date.

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄、hi 標小字、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 68 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 69 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the 3000-pixel image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。起點從零起算，定位字串不含〖〗。 [初錄版](../v0.1.0/README.md)

## Methods

<p>各自據全幅影像獨立讀錄，固定兩稿後比對欄序、留疑與異讀，再逐幅回查影像。保留可辨原字及小字，藏印和透背另記。閱讀版合併欄界，逐欄版可回查原位置。</p><p>Separate AI readings were frozen before comparison and image review. Column IDs locate manuscript readings. Notes describe seals and show-through. The reading text joins columns.</p>

## Notes

<p>「天刑秘録／鎖陰治験」（千葉大学附属図書館所蔵・提供）を翻刻・編集。 館藏影像未附。文末紀年不等於抄寫年代，抄年未定。僅供醫學史研究。</p><p>Source DOI 10.20730/300055517. Transcribed and edited from images provided by Chiba University Library. Images excluded. Copy date undetermined. Historical material only.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu）整理。Chu, Chen-Yu (2026). *《天刑秘録／鎖陰治験》一冊（千葉大學附屬圖書館亥鼻分館 81869，國書 300055517） / Tenkei hiroku and Sain chiken — A Japanese medical manuscript in classical Chinese and Japanese*. v0.2.1. GitHub. https://github.com/poplolioi11/chiba-300055517-tenkei-hiroku-sain-chiken/releases/tag/v0.2.1

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300055517-tenkei-hiroku-sain-chiken/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version DOI and column ID to report a correction. See [rights](LICENSE.md).
