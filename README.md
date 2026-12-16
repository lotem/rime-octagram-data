# 八股文（語法）

配方：℞ **`lotem/rime-octagram-data`**

[Rime](https://rime.im) 預設詞彙表配套的語言模型。

須裝配 Rime 插件 [`librime-octagram`](https://github.com/lotem/librime-octagram)。

## 安裝

使用 [東風破 `/plum/`](https://github.com/rime/plum) 安裝：

### 僅安裝語言模型

朙月拼音、地球拼音等部分方案已預設自動加載模型，無須額外裝配，按詞典字形安裝配置與對應模型即可生效：

```sh
# 傳統漢字詞典（hant 分支）
rime install octagram-config octagram-hant --deploy --frontend auto

# 簡化字詞典（hans 分支）
rime install octagram-config octagram-hans --deploy --frontend auto
```

### 裝配到其他輸入方案

以自然碼雙拼（`double_pinyin`）爲例，執行官方名錄提供的參數化配方 `:octagram`，會自動下載配置、對應模型並寫入補丁：

```sh
rime install :octagram schema=double_pinyin variant=hant --deploy --frontend auto
```

`variant` 視方案所用詞典字形取 `hant`（傳統漢字，默認）或 `hans`（簡化字）。

### 手動安裝與配置

亦可手動下載並放入 Rime [用戶文件夾](https://github.com/rime/home/wiki/UserData)：

- 本分支的配置文件 [`grammar.yaml`](grammar.yaml)
- [`hant`](https://github.com/lotem/rime-octagram-data/tree/hant) 分支的 `zh-hant-*.gram`（搭配傳統漢字爲主的詞典）
- [`hans`](https://github.com/lotem/rime-octagram-data/tree/hans) 分支的 `zh-hans-*.gram`（搭配簡化字爲主的詞典）

爲輸入方案（以自然碼雙拼爲例）手動掛載語言模型：

```yaml
# double_pinyin.custom.yaml
patch:
  __include: grammar:/hant
```

若詞典以簡化字爲主（如 `pinyin_simp`），採用補丁 `grammar:/hans`；
若輸入方案以打單字爲主（即通常習慣將詞組分成單字輸入），則使用補丁 `grammar:/hant_char` 或 `grammar:/hans_char`。

## 測試

各個國家有各個國家的國歌

充滿希望的跋涉比到達目的地更能給人樂趣

## 免責聲明

配方中的文件乃以開放的互聯網語料精煉而成，只供參考之用。
全程自動處理，絕無人工干預。內容如有不妥，製作者不承擔任何責任。

## 授權條款

見 [LICENSE](LICENSE)
