**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (번역 예정)

---
<a id="ko"></a>
# AI(인공지능) x 비즈니스 #1 인슈어테크_02_분류모델_실전

기계학습 과제 「여행자 보험금 청구(Claim) 예측」의 다섯 문항을 한 편에 한 문항씩 따라 푸는 인터랙티브 튜토리얼입니다. 청구 1.46%의 극단적 불균형 데이터에서, 데이터 증강 없이 5-Fold 교차검증으로 성능을 재고, 청구자만의 정확도를 정의하고, 그 숫자를 성능이라 부를 때의 함정을 고치고, 모델을 서버 없는 HTML 하나로 내보내고, 다른 산업의 같은 문제와 비교합니다. 앞 시리즈: [인슈어테크_01 분류모델](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- 글: 글 · 안상선 ((주)M-Robo 대표)
- 라이선스: CC BY-NC 4.0 (글·코드·그림). 데이터는 원 출처의 조건을 따릅니다.
- 공개 주소: https://adminmrobo.github.io/ai-biz-insurtech-02/ (저장소 이름은 작가가 정함)

## 언어

| 언어 | 폴더 | 상태 |
|---|---|---|
| 한국어 | `/` | 원본 |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | 번역 예정 |

## 과제 문항과 편

| 편 | 과제 | 파일 | 제목 | 유형 |
|---|---|---|---|---|
| 1 | 문항 1 | `1_kfold_cv.html` | 증강 없이 5-Fold로 성능 재기 | 해설형 · 확인 문제 4 |
| 2 | 문항 2 | `2_conditional_accuracy.html` | 청구자만, 미청구자만 맞힌 비율 | 해설형 · 확인 문제 3 |
| 3 | 문항 3 | `3_problems_fixes.html` | 그 숫자를 성능이라 부르면 생기는 일 | 방법형 · 확인 문제 4 |
| 4 | 문항 4 | `4_html_deploy.html` | 그 모델, HTML에 그대로 넣어도 될까 | 정리형 · 확인 문제 3 · 가이드라인 |
| 5 | 문항 5 | `5_similar_cases.html` | 희소 이벤트는 어디에나 있다 | 정리형 · 확인 문제 3 · 가이드라인 |

처음 화면 `index.html` · 교육자용 정답 `answers.html` (#a1 … #a5)

## 과제 공통 제약 (모든 편이 지킴)

- 데이터 증강 금지 (SMOTE · ADASYN · 오버샘플링 · 합성 · 복제). 불균형은 `class_weight='balanced'` 와 임계값으로만
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, fold 별 점수 5개 + 평균 ± 표준편차
- 전처리는 Pipeline 안에서 학습 fold 로만 fit, 임계값은 학습 데이터 교차검증 확률로만
- Accuracy 단독 보고 금지

## 폴더

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## 데이터

- 원 출처: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- 이 저장소의 `data/travel_insurance.csv` 는 위 파일과 **내용이 같은 사본**입니다(MD5 97b63f816e280e59165695868b734afd, 파일 이름의 공백만 밑줄로). 63,326행 × 11열, 청구 927건(1.46%).
- 코드(`common.load_raw`)는 저장소 안 파일 → 저장소 주소 → 원 출처 주소 순서로 읽습니다.
- 가상 데이터 생성·데이터 증강을 하지 않습니다. 정리 규칙(행 삭제 없음)은 인슈어테크_01 2편과 같습니다.

## 주의

교육용 예시이며 보험 가입·보험료·보상에 대한 조언이 아닙니다. 실제 보험 심사와 보험료 산정은 감독 규정과 계리 기준을 따릅니다. 특정 집단에 불리한 특성(예: 성별·나이)의 사용은 금지되거나 제한될 수 있습니다.

---

<a id="en"></a>

**[Korean](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (translation planned)

---
<a id="ko"></a>
# AI (Artificial Intelligence) x Business #1 InsurTech_02_Classification_Model_Hands-on

An interactive tutorial that walks through five problems from a machine learning assignment, "Predicting Travel Insurance Claims," one problem per episode. On data with an extreme imbalance of 1.46% claims, it measures performance with 5-fold cross-validation without data augmentation, defines accuracy among claimants alone, fixes the pitfalls of calling that number the performance, exports the model as a single HTML file with no server, and compares it with the same problem in other industries. Previous series: [Insurtech_01 Classification Model](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- Text: Text · Ahn Sangsun (CEO, M-Robo Inc.)
- License: CC BY-NC 4.0 (text, code, figures). Data follows the terms of the original source.
- Public URL: https://adminmrobo.github.io/ai-biz-insurtech-02/ (the repository name was chosen by the author)

## Language

| Language | Folder | Status |
|---|---|---|
| 한국어 | `/` | Original |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Translation planned |

## Assignment problems and episodes

| Episode | Assignment | Files | Title | Type |
|---|---|---|---|---|
| 1 | Item 1 | `1_kfold_cv.html` | Measuring performance with 5-Fold, without augmentation | Explanatory · 4 check questions |
| 2 | Item 2 | `2_conditional_accuracy.html` | Accuracy among those who claimed and those who did not | Explanatory · 3 check questions |
| 3 | Item 3 | `3_problems_fixes.html` | What happens when that number is called the performance | Method · 4 check questions |
| 4 | Item 4 | `4_html_deploy.html` | Can that model just be put into HTML as is? | Summary · 3 check questions · guidelines |
| 5 | Item 5 | `5_similar_cases.html` | Rare events are everywhere | Summary · 3 check questions · guidelines |

Start page `index.html` · Answers for educators `answers.html` (#a1 … #a5)

## Common constraints for the assignment (every episode follows them)

- No data augmentation (SMOTE · ADASYN · oversampling · synthesis · duplication). Imbalance is handled only with `class_weight='balanced'` and thresholds
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, 5 per-fold scores + mean ± standard deviation
- Preprocessing is fit only on the training folds inside a Pipeline; thresholds come only from cross-validated probabilities on the training data
- Never report accuracy alone

## Folder

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## Data

- Original source: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- The `data/travel_insurance.csv` in this repository is a **copy with the same contents** as the file above (MD5 97b63f816e280e59165695868b734afd; only the spaces in the file name were replaced with underscores). 63,326 rows × 11 columns, 927 claims (1.46%).
- The code (`common.load_raw`) reads in this order: the file in the repository → the repository URL → the original source URL.
- No synthetic data generation or data augmentation. The cleaning rules (no rows deleted) are the same as Insurtech_01 Episode 2.

## Caution

This is an educational example and not advice on buying insurance, insurance premiums, or claims payments. Real insurance underwriting and premium calculation follow regulatory rules and actuarial standards. Using traits that disadvantage specific groups (e.g., gender or age) may be prohibited or restricted.

---

<a id="zh"></a>

**[한국어](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (번역 예정)

---
<a id="ko"></a>
# AI（人工智能）x 商业 #1 保险科技_02_分类模型_实战

An interactive tutorial that walks through five problems of the machine-learning assignment “Predicting Travel Insurance Claims”, one problem per episode. On data with an extreme imbalance of 1.46% claims, it measures performance with 5-Fold cross-validation without data augmentation, defines accuracy for claimants alone, fixes the pitfalls of calling that number performance, exports the model as a single HTML file with no server, and compares the same problem in other industries. Previous series: [Insurtech_01 Classification Model](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- Text: Text · Ahn Sangsun (CEO, M-Robo Co., Ltd.)
- License: CC BY-NC 4.0 (text, code, figures). Data follows the terms of the original source.
- Public address: https://adminmrobo.github.io/ai-biz-insurtech-02/ (the repository name is chosen by the author)

## Language

| Language | Folder | Status |
|---|---|---|
| 한국어 | `/` | Original |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Translation planned |

## Assignment items and episodes

| Episode | Assignment | 文件 | Title | Type |
|---|---|---|---|---|
| 1 | Item 1 | `1_kfold_cv.html` | Measuring performance with 5-Fold and no augmentation | Explanation · 4 check questions |
| 2 | Item 2 | `2_conditional_accuracy.html` | 只在理赔者、只在未理赔者中猜对的比例 | Explanation · 3 check questions |
| 3 | Item 3 | `3_problems_fixes.html` | 把那个数字当成性能会发生什么 | Method · 4 check questions |
| 4 | Item 4 | `4_html_deploy.html` | 把模型放进 HTML，真的可以吗 | Summary · 3 check questions · guidelines |
| 5 | Item 5 | `5_similar_cases.html` | 稀有事件无处不在 | Summary · 3 check questions · guidelines |

Home page `index.html` · answers for educators `answers.html` (#a1 … #a5)

## Common constraints of the assignment (every episode follows them)

- No data augmentation (SMOTE · ADASYN · oversampling · synthesis · duplication). Imbalance is handled only with `class_weight='balanced'` and the threshold
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, five per-fold scores + mean ± standard deviation
- Preprocessing is fit only on the training folds inside a Pipeline; the threshold comes only from cross-validated probabilities on the training data
- Do not report Accuracy alone

## Folder

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## 数据

- Original source: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- 本仓库的 `data/travel_insurance.csv` 是与上述文件**内容相同的副本**（MD5 97b63f816e280e59165695868b734afd，仅将文件名中的空格改为下划线）。63,326行 × 11列，理赔927笔（1.46%）。
- The code (`common.load_raw`) reads in this order: file inside the repository → repository URL → original source URL.
- No synthetic data generation or data augmentation is performed. The cleaning rules (no rows deleted) are the same as in Insurtech_01 Episode 2.

## Caution

This is an educational example and is not advice on insurance enrollment, premiums, or compensation. Real insurance underwriting and premium calculation follow regulatory rules and actuarial standards. Use of characteristics that disadvantage particular groups (e.g., sex or age) may be prohibited or restricted.

---

<a id="ja"></a>

**[한국어](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (번역 예정)

---
<a id="ko"></a>
# AI(人工知能) x ビジネス #1 インシュアテック_02_分類モデル_実践

機械学習の課題「旅行者の保険金請求（Claim）予測」の5つの問題を、1編に1問ずつ追って解くインタラクティブなチュートリアルです。請求率1.46%という極端に偏ったデータで、データ拡張なしに 5-Fold 交差検証で性能を測り、請求者だけの正解率を定義し、その数字を性能と呼ぶときの落とし穴を直し、モデルをサーバーなしの HTML 1つに書き出し、別の業界の同じ問題と比べます。前シリーズ：[インシュアテック_01 分類モデル](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- 執筆：Ahn Sangsun（株式会社M-Robo 代表）
- ライセンス：CC BY-NC 4.0（文章・コード・図）。データは元の出典の条件に従います。
- 公開アドレス：https://adminmrobo.github.io/ai-biz-insurtech-02/（リポジトリ名は作者が決めたもの）

## 言語

| 言語 | フォルダ | 状態 |
|---|---|---|
| 한국어 | `/` | 原文 |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | 翻訳予定 |

## 課題の問題と編

| 編 | 課題 | ファイル | タイトル | タイプ |
|---|---|---|---|---|
| 1 | 問題 1 | `1_kfold_cv.html` | データ拡張なしで5-Foldにより性能を測り直す | 解説型・確認問題 4 |
| 2 | 問題 2 | `2_conditional_accuracy.html` | 請求者のみ、未請求者のみを正しく当てた割合 | 解説型・確認問題 3 |
| 3 | 問題 3 | `3_problems_fixes.html` | その数字を性能と呼ぶと起きること | 方法型・確認問題 4 |
| 4 | 問題 4 | `4_html_deploy.html` | そのモデル、HTMLにそのまま入れてもいい？ | 整理型・確認問題 3・ガイドライン |
| 5 | 問題 5 | `5_similar_cases.html` | 希少事象はどこにでもある | 整理型・確認問題 3・ガイドライン |

最初の画面 `index.html` ・教育者用の正解 `answers.html`（#a1 … #a5）

## 課題の共通の制約（すべての編が守る）

- データ拡張の禁止（SMOTE・ADASYN・オーバーサンプリング・合成・複製）。不均衡は `class_weight='balanced'` と閾値だけで扱う
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`、fold ごとのスコア5つ＋平均 ± 標準偏差
- 前処理は Pipeline の中で学習 fold だけに fit、閾値は学習データの交差検証確率だけで決める
- Accuracy 単独での報告は禁止

## フォルダ

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## データ

- 元の出典：https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- このリポジトリの `data/travel_insurance.csv` は上のファイルと**内容が同じコピー**です（MD5 97b63f816e280e59165695868b734afd、ファイル名の空白のみアンダースコアに）。63,326行 × 11列、請求927件（1.46%）。
- コード（`common.load_raw`）は、リポジトリ内のファイル → リポジトリのアドレス → 元の出典のアドレス の順に読みます。
- 仮想データの作成やデータ拡張は行いません。整理のルール（行の削除なし）はインシュアテック_01 の2編と同じです。

## 注意

教育用の例であり、保険加入・保険料・補償についての助言ではありません。実際の保険審査と保険料の算定は、監督規定と数理の基準に従います。特定の集団に不利になる特性（例：性別・年齢）の利用は、禁止または制限される場合があります。

---

<a id="uz"></a>

**[Koreyscha](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (tarjima kutilmoqda)

---
<a id="ko"></a>
# AI(sun'iy intellekt) x biznes #1 insurtech_02_tasnif_modeli_amaliyot

«Sayohatchi sug'urtasi to'lovi da'vosini (Claim) bashorat qilish» mashg'ulotining besh topshirig'ini har bir qismda bittadan bajarib boruvchi interaktiv qo'llanma. 1.46% da'vo bilan juda nomutanosib ma'lumotda, ma'lumot ko'paytirmasdan 5-Fold kross-validatsiya bilan samaradorlikni o'lchaymiz, faqat da'vo qiluvchilardagi aniqlikni aniqlaymiz, shu raqamni samaradorlik deb atashdagi xatoni tuzatamiz, modelni serversiz bitta HTML ga eksport qilamiz va boshqa sohadagi shu muammo bilan solishtiramiz. Oldingi seriya: [insurtech_01 tasnif modeli](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- Matn: matn · An Sangsun (M-Robo kompaniyasi rahbari)
- Litsenziya: CC BY-NC 4.0 (matn · kod · rasmlar). Ma'lumot asl manbaning shartlariga bo'ysunadi.
- Ochiq manzil: https://adminmrobo.github.io/ai-biz-insurtech-02/ (ombor nomini muallif belgilaydi)

## Til

| Til | Papka | Holat |
|---|---|---|
| 한국어 | `/` | Asl |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Tarjima kutilmoqda |

## Topshiriq va qismlar

| Qism | Topshiriq | Fayllar | Sarlavha | Turi |
|---|---|---|---|---|
| 1 | Topshiriq 1 | `1_kfold_cv.html` | Augmentatsiyasiz 5-Fold bilan samaradorlikni o'lchash | Izohli · nazorat savollari 4 |
| 2 | Topshiriq 2 | `2_conditional_accuracy.html` | Faqat da'vo qiluvchilar va faqat da'vosizlarni to'g'ri topish ulushi | Izohli · nazorat savollari 3 |
| 3 | Topshiriq 3 | `3_problems_fixes.html` | Bu raqamni samaradorlik deb atasak, nima bo'ladi | Usulli · nazorat savollari 4 |
| 4 | Topshiriq 4 | `4_html_deploy.html` | Bu modelni HTML'ga aynan joylasa bo'ladimi | Xulosaviy · nazorat savollari 3 · ko'rsatma |
| 5 | Topshiriq 5 | `5_similar_cases.html` | Kam uchraydigan hodisalar hamma joyda bor | Xulosaviy · nazorat savollari 3 · ko'rsatma |

Bosh sahifa `index.html` · o'qituvchi uchun javoblar `answers.html` (#a1 … #a5)

## Barcha topshiriqlar uchun umumiy cheklovlar (har bir qism ularga rioya qiladi)

- Ma'lumotni ko'paytirish taqiqlanadi (SMOTE · ADASYN · oversampling · sintez · nusxalash). Nomutanosiblik faqat `class_weight='balanced'` va chegara orqali hal qilinadi
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, har bir fold uchun 5 ball + o'rtacha ± standart og'ish
- Oldindan ishlov faqat Pipeline ichida o'quv foldiga fit qilinadi, chegara faqat o'quv ma'lumotidagi kross-validatsiya ehtimolliklari bilan tanlanadi
- Faqat Accuracy bilan hisobot berish taqiqlanadi

## Papka

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## Maʼlumot

- Asl manba: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- Ushbu repozitoriydagi `data/travel_insurance.csv` yuqoridagi fayl bilan **mazmuni bir xil nusxa** (MD5 97b63f816e280e59165695868b734afd, fayl nomidagi boʻshliqlar pastki chiziqqa almashtirilgan). 63 326 qator × 11 ustun, daʼvolar 927 ta (1,46%).
- Kod (`common.load_raw`) avval ombordagi faylni, so'ng ombor manzilini, keyin asl manba manzilini o'qiydi.
- Soxta ma'lumot yaratilmaydi va ma'lumot ko'paytirilmaydi. Tozalash qoidasi (qator o'chirilmaydi) insurtech_01 ning 2-qismidagi bilan bir xil.

## Ogohlantirish

Bu o'quv misoli, sug'urta olish, sug'urta to'lovi yoki kompensatsiya bo'yicha maslahat emas. Haqiqiy sug'urta ko'rib chiqish va sug'urta tarifini hisoblash nazorat qoidalari va aktuar mezonlariga amal qiladi. Ma'lum guruhga nisbatan noqulay xususiyatlar (masalan, jins yoki yosh) ishlatish taqiqlanishi yoki cheklanishi mumkin.

---

<a id="ru"></a>

**[한국어](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (번역 예정)

---
<a id="ko"></a>
# AI(искусственный интеллект) x бизнес #1 Insurtech_02_классификация_практика

Интерактивный учебник, в котором пять вопросов задания «Прогноз подачи иска по страхованию путешественников» разбираются по одному в каждой серии. На данных с крайне неравномерным распределением (иски 1,46%) без аугментации измеряем качество с помощью 5-Fold кросс-валидации, определяем точность только для заявителей, исправляем ошибку при выдаче этого числа за качество модели, экспортируем модель в один HTML без сервера и сравниваем с той же задачей в других отраслях. Предыдущая серия: [Insurtech_01 классификация](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- Текст: Ан Сансун (генеральный директор M-Robo)
- Лицензия: CC BY-NC 4.0 (текст, код, иллюстрации). Данные соответствуют условиям исходного источника.
- Публичный адрес: https://adminmrobo.github.io/ai-biz-insurtech-02/ (имя репозитория выбрано автором)

## Язык

| Язык | Папка | Статус |
|---|---|---|
| 한국어 | `/` | Оригинал |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Перевод ожидается |

## Задания и серии

| Серия | Задание | Файлы | Название | Тип |
|---|---|---|---|---|
| 1 | Задача 1 | `1_kfold_cv.html` | Оценка качества через 5-Fold без аугментации | Разбор · контрольных вопросов 4 |
| 2 | Задача 2 | `2_conditional_accuracy.html` | Доля верных прогнозов только для заявителей и только для незаявителей | Разбор · контрольных вопросов 3 |
| 3 | Задача 3 | `3_problems_fixes.html` | Что будет, если назвать это число качеством | Метод · контрольных вопросов 4 |
| 4 | Задача 4 | `4_html_deploy.html` | Можно ли просто вставить эту модель в HTML | Итоги · контрольных вопросов 3 · руководство |
| 5 | Задача 5 | `5_similar_cases.html` | Редкие события встречаются повсюду | Итоги · контрольных вопросов 3 · руководство |

Стартовая страница `index.html` · ответы для преподавателя `answers.html` (#a1 … #a5)

## Общие ограничения задания (соблюдаются во всех сериях)

- Запрет на аугментацию данных (SMOTE · ADASYN · оверсэмплинг · синтез · дублирование). Дисбаланс — только через `class_weight='balanced'` и порог
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, 5 оценок по fold + среднее ± стандартное отклонение
- Предобработка — только внутри Pipeline и только на обучающих fold; порог — только по вероятностям кросс-валидации на обучающих данных
- Точность (Accuracy) в одиночку не отчитываем

## Папка

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## данные

- Исходный источник: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- `data/travel_insurance.csv` в этом репозитории — **копия с тем же содержимым**, что и файл выше (MD5 97b63f816e280e59165695868b734afd, пробелы в имени файла заменены подчёркиванием). 63 326 строк × 11 столбцов, заявления 927 (1,46%).
- Код (`common.load_raw`) читает файл в таком порядке: файл в репозитории → адрес репозитория → адрес исходного источника.
- Искусственные данные не создаём и аугментацию не применяем. Правило очистки (удаление строк не выполняется) такое же, как в Insurtech_01 серии 2.

## Внимание

Это учебный пример, не совет по оформлению страховки, тарифам или выплатам. Реальная страховая оценка и расчёт тарифов ведутся по нормативам надзора и актуарным стандартам. Использование признаков, невыгодных для отдельных групп (например, пола или возраста), может быть запрещено или ограничено.

---

<a id="vi"></a>

**[Tiếng Hàn](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (sẽ dịch)

---
<a id="ko"></a>
# AI (Trí tuệ nhân tạo) x Kinh doanh #1 Insurtech_02_Mô hình phân loại_thực hành

Đây là hướng dẫn tương tác để giải từng câu trong năm câu hỏi của bài tập học máy “Dự đoán yêu cầu bồi thường (Claim) bảo hiểm du lịch”, mỗi tập một câu. Trên dữ liệu mất cân bằng cực độ với 1,46% yêu cầu bồi thường, không tăng cường dữ liệu, đo hiệu năng bằng kiểm định chéo 5-Fold, định nghĩa độ chính xác chỉ dành cho người yêu cầu bồi thường, sửa cái bẫy khi gọi con số đó là hiệu năng, xuất mô hình thành một tệp HTML không cần máy chủ, và so sánh với bài toán tương tự ở ngành khác. Series trước: [Insurtech_01 Bài toán phân loại](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- Bài viết: Bài viết · Ahn Sangsun (Giám đốc điều hành M-Robo)
- Giấy phép: CC BY-NC 4.0 (bài viết, mã nguồn, hình minh họa). Dữ liệu tuân theo điều kiện của nguồn gốc.
- Địa chỉ công khai: https://adminmrobo.github.io/ai-biz-insurtech-02/ (tên kho do tác giả quyết định)

## Ngôn ngữ

| Ngôn ngữ | Thư mục | Trạng thái |
|---|---|---|
| 한국어 | `/` | Bản gốc |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Dự kiến dịch |

## Câu hỏi và phần của bài tập

| Tập | Bài tập | Tệp | Tiêu đề | Loại |
|---|---|---|---|---|
| 1 | Câu 1 | `1_kfold_cv.html` | Đo lại hiệu năng bằng 5-Fold không tăng cường dữ liệu | Dạng giải thích · 4 câu kiểm tra |
| 2 | Câu 2 | `2_conditional_accuracy.html` | Tỷ lệ đúng chỉ với người yêu cầu và chỉ với người không yêu cầu | Dạng giải thích · 3 câu kiểm tra |
| 3 | Câu 3 | `3_problems_fixes.html` | Chuyện gì xảy ra khi gọi con số đó là hiệu năng | Dạng phương pháp · 4 câu kiểm tra |
| 4 | Câu 4 | `4_html_deploy.html` | Mô hình đó nhét vào HTML có được không | Dạng tổng kết · 3 câu kiểm tra · hướng dẫn |
| 5 | Câu 5 | `5_similar_cases.html` | Sự kiện hiếm có ở khắp nơi | Dạng tổng kết · 3 câu kiểm tra · hướng dẫn |

Trang đầu `index.html` · đáp án cho người dạy `answers.html` (#a1 … #a5)

## Ràng buộc chung của bài tập (mọi tập đều tuân thủ)

- Cấm tăng cường dữ liệu (SMOTE · ADASYN · oversampling · tổng hợp · nhân bản). Chỉ xử lý mất cân bằng bằng `class_weight='balanced'` và ngưỡng
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, 5 điểm theo fold + trung bình ± độ lệch chuẩn
- Tiền xử lý chỉ fit trên fold học bên trong Pipeline, ngưỡng chỉ lấy từ xác suất kiểm định chéo trên dữ liệu học
- Cấm báo cáo chỉ bằng Accuracy

## Thư mục

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## Dữ liệu

- Nguồn gốc: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- `data/travel_insurance.csv` trong kho này là **bản sao có nội dung giống** tệp trên (MD5 97b63f816e280e59165695868b734afd, chỉ đổi khoảng trắng trong tên tệp thành gạch dưới). 63.326 dòng × 11 cột, 927 yêu cầu bồi thường (1,46%).
- Mã (`common.load_raw`) đọc theo thứ tự: tệp trong kho → địa chỉ kho → địa chỉ nguồn gốc.
- Không tạo dữ liệu giả hay tăng cường dữ liệu. Quy tắc làm sạch (không xóa dòng nào) giống phần 2 của Insurtech_01.

## Lưu ý

Đây là ví dụ phục vụ giáo dục, không phải tư vấn về mua bảo hiểm, phí bảo hiểm hay bồi thường. Thẩm định bảo hiểm và tính phí thực tế tuân theo quy định giám sát và tiêu chuẩn tính toán bảo hiểm. Việc sử dụng các đặc điểm gây bất lợi cho một nhóm nhất định (ví dụ: giới tính, tuổi) có thể bị cấm hoặc hạn chế.

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[Korean](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (translation planned)

---
<a id="ko"></a>
# AI (Artificial Intelligence) x Business #1 InsurTech_02_Classification_Model_Hands-on

An interactive tutorial that walks through five problems from a machine learning assignment, "Predicting Travel Insurance Claims," one problem per episode. On data with an extreme imbalance of 1.46% claims, it measures performance with 5-fold cross-validation without data augmentation, defines accuracy among claimants alone, fixes the pitfalls of calling that number the performance, exports the model as a single HTML file with no server, and compares it with the same problem in other industries. Previous series: [Insurtech_01 Classification Model](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- Text: Text · Ahn Sangsun (CEO, M-Robo Inc.)
- License: CC BY-NC 4.0 (text, code, figures). Data follows the terms of the original source.
- Public URL: https://adminmrobo.github.io/ai-biz-insurtech-02/ (the repository name was chosen by the author)

## Language

| Language | Folder | Status |
|---|---|---|
| 한국어 | `/` | Original |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Translation planned |

## Assignment problems and episodes

| Episode | Assignment | Files | Title | Type |
|---|---|---|---|---|
| 1 | Item 1 | `1_kfold_cv.html` | Measuring performance with 5-Fold, without augmentation | Explanatory · 4 check questions |
| 2 | Item 2 | `2_conditional_accuracy.html` | Accuracy among those who claimed and those who did not | Explanatory · 3 check questions |
| 3 | Item 3 | `3_problems_fixes.html` | What happens when that number is called the performance | Method · 4 check questions |
| 4 | Item 4 | `4_html_deploy.html` | Can that model just be put into HTML as is? | Summary · 3 check questions · guidelines |
| 5 | Item 5 | `5_similar_cases.html` | Rare events are everywhere | Summary · 3 check questions · guidelines |

Start page `index.html` · Answers for educators `answers.html` (#a1 … #a5)

## Common constraints for the assignment (every episode follows them)

- No data augmentation (SMOTE · ADASYN · oversampling · synthesis · duplication). Imbalance is handled only with `class_weight='balanced'` and thresholds
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, 5 per-fold scores + mean ± standard deviation
- Preprocessing is fit only on the training folds inside a Pipeline; thresholds come only from cross-validated probabilities on the training data
- Never report accuracy alone

## Folder

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## Data

- Original source: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- The `data/travel_insurance.csv` in this repository is a **copy with the same contents** as the file above (MD5 97b63f816e280e59165695868b734afd; only the spaces in the file name were replaced with underscores). 63,326 rows × 11 columns, 927 claims (1.46%).
- The code (`common.load_raw`) reads in this order: the file in the repository → the repository URL → the original source URL.
- No synthetic data generation or data augmentation. The cleaning rules (no rows deleted) are the same as Insurtech_01 Episode 2.

## Caution

This is an educational example and not advice on buying insurance, insurance premiums, or claims payments. Real insurance underwriting and premium calculation follow regulatory rules and actuarial standards. Using traits that disadvantage specific groups (e.g., gender or age) may be prohibited or restricted.

---

<a id="en"></a>

**[Korean](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (translation planned)

---
<a id="ko"></a>
# AI (Artificial Intelligence) x Business #1 InsurTech_02_Classification_Model_Hands-on

An interactive tutorial that walks through five problems from a machine learning assignment, "Predicting Travel Insurance Claims," one problem per episode. On data with an extreme imbalance of 1.46% claims, it measures performance with 5-fold cross-validation without data augmentation, defines accuracy among claimants alone, fixes the pitfalls of calling that number the performance, exports the model as a single HTML file with no server, and compares it with the same problem in other industries. Previous series: [Insurtech_01 Classification Model](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- Text: Text · Ahn Sangsun (CEO, M-Robo Inc.)
- License: CC BY-NC 4.0 (text, code, figures). Data follows the terms of the original source.
- Public URL: https://adminmrobo.github.io/ai-biz-insurtech-02/ (the repository name was chosen by the author)

## Language

| Language | Folder | Status |
|---|---|---|
| 한국어 | `/` | Original |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Translation planned |

## Assignment problems and episodes

| Episode | Assignment | Files | Title | Type |
|---|---|---|---|---|
| 1 | Item 1 | `1_kfold_cv.html` | Measuring performance with 5-Fold, without augmentation | Explanatory · 4 check questions |
| 2 | Item 2 | `2_conditional_accuracy.html` | Accuracy among those who claimed and those who did not | Explanatory · 3 check questions |
| 3 | Item 3 | `3_problems_fixes.html` | What happens when that number is called the performance | Method · 4 check questions |
| 4 | Item 4 | `4_html_deploy.html` | Can that model just be put into HTML as is? | Summary · 3 check questions · guidelines |
| 5 | Item 5 | `5_similar_cases.html` | Rare events are everywhere | Summary · 3 check questions · guidelines |

Start page `index.html` · Answers for educators `answers.html` (#a1 … #a5)

## Common constraints for the assignment (every episode follows them)

- No data augmentation (SMOTE · ADASYN · oversampling · synthesis · duplication). Imbalance is handled only with `class_weight='balanced'` and thresholds
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, 5 per-fold scores + mean ± standard deviation
- Preprocessing is fit only on the training folds inside a Pipeline; thresholds come only from cross-validated probabilities on the training data
- Never report accuracy alone

## Folder

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## Data

- Original source: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- The `data/travel_insurance.csv` in this repository is a **copy with the same contents** as the file above (MD5 97b63f816e280e59165695868b734afd; only the spaces in the file name were replaced with underscores). 63,326 rows × 11 columns, 927 claims (1.46%).
- The code (`common.load_raw`) reads in this order: the file in the repository → the repository URL → the original source URL.
- No synthetic data generation or data augmentation. The cleaning rules (no rows deleted) are the same as Insurtech_01 Episode 2.

## Caution

This is an educational example and not advice on buying insurance, insurance premiums, or claims payments. Real insurance underwriting and premium calculation follow regulatory rules and actuarial standards. Using traits that disadvantage specific groups (e.g., gender or age) may be prohibited or restricted.

---

<a id="zh"></a>

**[Korean](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (translation planned)

---
<a id="ko"></a>
# AI（人工智能）x 商业 #1 保险科技_02_分类模型_实战

An interactive tutorial that walks through five problems of the machine-learning assignment “Predicting Travel Insurance Claims”, one problem per episode. On data with an extreme imbalance of 1.46% claims, it measures performance with 5-Fold cross-validation without data augmentation, defines accuracy for claimants alone, fixes the pitfalls of calling that number performance, exports the model as a single HTML file with no server, and compares the same problem in other industries. Previous series: [Insurtech_01 Classification Model](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- Text: Text · Ahn Sangsun (CEO, M-Robo Co., Ltd.)
- License: CC BY-NC 4.0 (text, code, figures). Data follows the terms of the original source.
- Public address: https://adminmrobo.github.io/ai-biz-insurtech-02/ (the repository name is chosen by the author)

## Language

| Language | Folder | Status |
|---|---|---|
| 한국어 | `/` | Original |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Translation planned |

## Assignment items and episodes

| Episode | Assignment | 文件 | Title | Type |
|---|---|---|---|---|
| 1 | Item 1 | `1_kfold_cv.html` | Measuring performance with 5-Fold and no augmentation | Explanation · 4 check questions |
| 2 | Item 2 | `2_conditional_accuracy.html` | 只在理赔者、只在未理赔者中猜对的比例 | Explanation · 3 check questions |
| 3 | Item 3 | `3_problems_fixes.html` | 把那个数字当成性能会发生什么 | Method · 4 check questions |
| 4 | Item 4 | `4_html_deploy.html` | 把模型放进 HTML，真的可以吗 | Summary · 3 check questions · guidelines |
| 5 | Item 5 | `5_similar_cases.html` | 稀有事件无处不在 | Summary · 3 check questions · guidelines |

Home page `index.html` · answers for educators `answers.html` (#a1 … #a5)

## Common constraints of the assignment (every episode follows them)

- No data augmentation (SMOTE · ADASYN · oversampling · synthesis · duplication). Imbalance is handled only with `class_weight='balanced'` and the threshold
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, five per-fold scores + mean ± standard deviation
- Preprocessing is fit only on the training folds inside a Pipeline; the threshold comes only from cross-validated probabilities on the training data
- Do not report Accuracy alone

## Folder

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## 数据

- Original source: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- 本仓库的 `data/travel_insurance.csv` 是与上述文件**内容相同的副本**（MD5 97b63f816e280e59165695868b734afd，仅将文件名中的空格改为下划线）。63,326行 × 11列，理赔927笔（1.46%）。
- The code (`common.load_raw`) reads in this order: file inside the repository → repository URL → original source URL.
- No synthetic data generation or data augmentation is performed. The cleaning rules (no rows deleted) are the same as in Insurtech_01 Episode 2.

## Caution

This is an educational example and is not advice on insurance enrollment, premiums, or compensation. Real insurance underwriting and premium calculation follow regulatory rules and actuarial standards. Use of characteristics that disadvantage particular groups (e.g., sex or age) may be prohibited or restricted.

---

<a id="ja"></a>

**[Korean](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (translation planned)

---
<a id="ko"></a>
# AI(人工知能) x ビジネス #1 インシュアテック_02_分類モデル_実践

機械学習の課題「旅行者の保険金請求（Claim）予測」の5つの問題を、1編に1問ずつ追って解くインタラクティブなチュートリアルです。請求率1.46%という極端に偏ったデータで、データ拡張なしに 5-Fold 交差検証で性能を測り、請求者だけの正解率を定義し、その数字を性能と呼ぶときの落とし穴を直し、モデルをサーバーなしの HTML 1つに書き出し、別の業界の同じ問題と比べます。前シリーズ：[インシュアテック_01 分類モデル](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- 執筆：Ahn Sangsun（株式会社M-Robo 代表）
- ライセンス：CC BY-NC 4.0（文章・コード・図）。データは元の出典の条件に従います。
- 公開アドレス：https://adminmrobo.github.io/ai-biz-insurtech-02/（リポジトリ名は作者が決めたもの）

## 言語

| 言語 | フォルダ | 状態 |
|---|---|---|
| 한국어 | `/` | 原文 |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | 翻訳予定 |

## 課題の問題と編

| 編 | 課題 | ファイル | タイトル | タイプ |
|---|---|---|---|---|
| 1 | 問題 1 | `1_kfold_cv.html` | データ拡張なしで5-Foldにより性能を測り直す | 解説型・確認問題 4 |
| 2 | 問題 2 | `2_conditional_accuracy.html` | 請求者のみ、未請求者のみを正しく当てた割合 | 解説型・確認問題 3 |
| 3 | 問題 3 | `3_problems_fixes.html` | その数字を性能と呼ぶと起きること | 方法型・確認問題 4 |
| 4 | 問題 4 | `4_html_deploy.html` | そのモデル、HTMLにそのまま入れてもいい？ | 整理型・確認問題 3・ガイドライン |
| 5 | 問題 5 | `5_similar_cases.html` | 希少事象はどこにでもある | 整理型・確認問題 3・ガイドライン |

最初の画面 `index.html` ・教育者用の正解 `answers.html`（#a1 … #a5）

## 課題の共通の制約（すべての編が守る）

- データ拡張の禁止（SMOTE・ADASYN・オーバーサンプリング・合成・複製）。不均衡は `class_weight='balanced'` と閾値だけで扱う
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`、fold ごとのスコア5つ＋平均 ± 標準偏差
- 前処理は Pipeline の中で学習 fold だけに fit、閾値は学習データの交差検証確率だけで決める
- Accuracy 単独での報告は禁止

## フォルダ

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## データ

- 元の出典：https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- このリポジトリの `data/travel_insurance.csv` は上のファイルと**内容が同じコピー**です（MD5 97b63f816e280e59165695868b734afd、ファイル名の空白のみアンダースコアに）。63,326行 × 11列、請求927件（1.46%）。
- コード（`common.load_raw`）は、リポジトリ内のファイル → リポジトリのアドレス → 元の出典のアドレス の順に読みます。
- 仮想データの作成やデータ拡張は行いません。整理のルール（行の削除なし）はインシュアテック_01 の2編と同じです。

## 注意

教育用の例であり、保険加入・保険料・補償についての助言ではありません。実際の保険審査と保険料の算定は、監督規定と数理の基準に従います。特定の集団に不利になる特性（例：性別・年齢）の利用は、禁止または制限される場合があります。

---

<a id="uz"></a>

**[Koreyscha](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (tarjima kutilmoqda)

---
<a id="ko"></a>
# AI(sun'iy intellekt) x biznes #1 insurtech_02_tasnif_modeli_amaliyot

«Sayohatchi sug'urtasi to'lovi da'vosini (Claim) bashorat qilish» mashg'ulotining besh topshirig'ini har bir qismda bittadan bajarib boruvchi interaktiv qo'llanma. 1.46% da'vo bilan juda nomutanosib ma'lumotda, ma'lumot ko'paytirmasdan 5-Fold kross-validatsiya bilan samaradorlikni o'lchaymiz, faqat da'vo qiluvchilardagi aniqlikni aniqlaymiz, shu raqamni samaradorlik deb atashdagi xatoni tuzatamiz, modelni serversiz bitta HTML ga eksport qilamiz va boshqa sohadagi shu muammo bilan solishtiramiz. Oldingi seriya: [insurtech_01 tasnif modeli](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- Matn: matn · An Sangsun (M-Robo kompaniyasi rahbari)
- Litsenziya: CC BY-NC 4.0 (matn · kod · rasmlar). Ma'lumot asl manbaning shartlariga bo'ysunadi.
- Ochiq manzil: https://adminmrobo.github.io/ai-biz-insurtech-02/ (ombor nomini muallif belgilaydi)

## Til

| Til | Papka | Holat |
|---|---|---|
| 한국어 | `/` | Asl |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Tarjima kutilmoqda |

## Topshiriq va qismlar

| Qism | Topshiriq | Fayllar | Sarlavha | Turi |
|---|---|---|---|---|
| 1 | Topshiriq 1 | `1_kfold_cv.html` | Augmentatsiyasiz 5-Fold bilan samaradorlikni o'lchash | Izohli · nazorat savollari 4 |
| 2 | Topshiriq 2 | `2_conditional_accuracy.html` | Faqat da'vo qiluvchilar va faqat da'vosizlarni to'g'ri topish ulushi | Izohli · nazorat savollari 3 |
| 3 | Topshiriq 3 | `3_problems_fixes.html` | Bu raqamni samaradorlik deb atasak, nima bo'ladi | Usulli · nazorat savollari 4 |
| 4 | Topshiriq 4 | `4_html_deploy.html` | Bu modelni HTML'ga aynan joylasa bo'ladimi | Xulosaviy · nazorat savollari 3 · ko'rsatma |
| 5 | Topshiriq 5 | `5_similar_cases.html` | Kam uchraydigan hodisalar hamma joyda bor | Xulosaviy · nazorat savollari 3 · ko'rsatma |

Bosh sahifa `index.html` · o'qituvchi uchun javoblar `answers.html` (#a1 … #a5)

## Barcha topshiriqlar uchun umumiy cheklovlar (har bir qism ularga rioya qiladi)

- Ma'lumotni ko'paytirish taqiqlanadi (SMOTE · ADASYN · oversampling · sintez · nusxalash). Nomutanosiblik faqat `class_weight='balanced'` va chegara orqali hal qilinadi
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, har bir fold uchun 5 ball + o'rtacha ± standart og'ish
- Oldindan ishlov faqat Pipeline ichida o'quv foldiga fit qilinadi, chegara faqat o'quv ma'lumotidagi kross-validatsiya ehtimolliklari bilan tanlanadi
- Faqat Accuracy bilan hisobot berish taqiqlanadi

## Papka

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## Maʼlumot

- Asl manba: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- Ushbu repozitoriydagi `data/travel_insurance.csv` yuqoridagi fayl bilan **mazmuni bir xil nusxa** (MD5 97b63f816e280e59165695868b734afd, fayl nomidagi boʻshliqlar pastki chiziqqa almashtirilgan). 63 326 qator × 11 ustun, daʼvolar 927 ta (1,46%).
- Kod (`common.load_raw`) avval ombordagi faylni, so'ng ombor manzilini, keyin asl manba manzilini o'qiydi.
- Soxta ma'lumot yaratilmaydi va ma'lumot ko'paytirilmaydi. Tozalash qoidasi (qator o'chirilmaydi) insurtech_01 ning 2-qismidagi bilan bir xil.

## Ogohlantirish

Bu o'quv misoli, sug'urta olish, sug'urta to'lovi yoki kompensatsiya bo'yicha maslahat emas. Haqiqiy sug'urta ko'rib chiqish va sug'urta tarifini hisoblash nazorat qoidalari va aktuar mezonlariga amal qiladi. Ma'lum guruhga nisbatan noqulay xususiyatlar (masalan, jins yoki yosh) ishlatish taqiqlanishi yoki cheklanishi mumkin.

---

<a id="ru"></a>

**[Korean](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (translation planned)

---
<a id="ko"></a>
# AI(искусственный интеллект) x бизнес #1 Insurtech_02_классификация_практика

Интерактивный учебник, в котором пять вопросов задания «Прогноз подачи иска по страхованию путешественников» разбираются по одному в каждой серии. На данных с крайне неравномерным распределением (иски 1,46%) без аугментации измеряем качество с помощью 5-Fold кросс-валидации, определяем точность только для заявителей, исправляем ошибку при выдаче этого числа за качество модели, экспортируем модель в один HTML без сервера и сравниваем с той же задачей в других отраслях. Предыдущая серия: [Insurtech_01 классификация](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- Текст: Ан Сансун (генеральный директор M-Robo)
- Лицензия: CC BY-NC 4.0 (текст, код, иллюстрации). Данные соответствуют условиям исходного источника.
- Публичный адрес: https://adminmrobo.github.io/ai-biz-insurtech-02/ (имя репозитория выбрано автором)

## Язык

| Язык | Папка | Статус |
|---|---|---|
| 한국어 | `/` | Оригинал |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Перевод ожидается |

## Задания и серии

| Серия | Задание | Файлы | Название | Тип |
|---|---|---|---|---|
| 1 | Задача 1 | `1_kfold_cv.html` | Оценка качества через 5-Fold без аугментации | Разбор · контрольных вопросов 4 |
| 2 | Задача 2 | `2_conditional_accuracy.html` | Доля верных прогнозов только для заявителей и только для незаявителей | Разбор · контрольных вопросов 3 |
| 3 | Задача 3 | `3_problems_fixes.html` | Что будет, если назвать это число качеством | Метод · контрольных вопросов 4 |
| 4 | Задача 4 | `4_html_deploy.html` | Можно ли просто вставить эту модель в HTML | Итоги · контрольных вопросов 3 · руководство |
| 5 | Задача 5 | `5_similar_cases.html` | Редкие события встречаются повсюду | Итоги · контрольных вопросов 3 · руководство |

Стартовая страница `index.html` · ответы для преподавателя `answers.html` (#a1 … #a5)

## Общие ограничения задания (соблюдаются во всех сериях)

- Запрет на аугментацию данных (SMOTE · ADASYN · оверсэмплинг · синтез · дублирование). Дисбаланс — только через `class_weight='balanced'` и порог
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, 5 оценок по fold + среднее ± стандартное отклонение
- Предобработка — только внутри Pipeline и только на обучающих fold; порог — только по вероятностям кросс-валидации на обучающих данных
- Точность (Accuracy) в одиночку не отчитываем

## Папка

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## данные

- Исходный источник: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- `data/travel_insurance.csv` в этом репозитории — **копия с тем же содержимым**, что и файл выше (MD5 97b63f816e280e59165695868b734afd, пробелы в имени файла заменены подчёркиванием). 63 326 строк × 11 столбцов, заявления 927 (1,46%).
- Код (`common.load_raw`) читает файл в таком порядке: файл в репозитории → адрес репозитория → адрес исходного источника.
- Искусственные данные не создаём и аугментацию не применяем. Правило очистки (удаление строк не выполняется) такое же, как в Insurtech_01 серии 2.

## Внимание

Это учебный пример, не совет по оформлению страховки, тарифам или выплатам. Реальная страховая оценка и расчёт тарифов ведутся по нормативам надзора и актуарным стандартам. Использование признаков, невыгодных для отдельных групп (например, пола или возраста), может быть запрещено или ограничено.

---

<a id="vi"></a>

**[Tiếng Hàn](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (sẽ dịch)

---
<a id="ko"></a>
# AI (Trí tuệ nhân tạo) x Kinh doanh #1 Insurtech_02_Mô hình phân loại_thực hành

Đây là hướng dẫn tương tác để giải từng câu trong năm câu hỏi của bài tập học máy “Dự đoán yêu cầu bồi thường (Claim) bảo hiểm du lịch”, mỗi tập một câu. Trên dữ liệu mất cân bằng cực độ với 1,46% yêu cầu bồi thường, không tăng cường dữ liệu, đo hiệu năng bằng kiểm định chéo 5-Fold, định nghĩa độ chính xác chỉ dành cho người yêu cầu bồi thường, sửa cái bẫy khi gọi con số đó là hiệu năng, xuất mô hình thành một tệp HTML không cần máy chủ, và so sánh với bài toán tương tự ở ngành khác. Series trước: [Insurtech_01 Bài toán phân loại](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- Bài viết: Bài viết · Ahn Sangsun (Giám đốc điều hành M-Robo)
- Giấy phép: CC BY-NC 4.0 (bài viết, mã nguồn, hình minh họa). Dữ liệu tuân theo điều kiện của nguồn gốc.
- Địa chỉ công khai: https://adminmrobo.github.io/ai-biz-insurtech-02/ (tên kho do tác giả quyết định)

## Ngôn ngữ

| Ngôn ngữ | Thư mục | Trạng thái |
|---|---|---|
| 한국어 | `/` | Bản gốc |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Dự kiến dịch |

## Câu hỏi và phần của bài tập

| Tập | Bài tập | Tệp | Tiêu đề | Loại |
|---|---|---|---|---|
| 1 | Câu 1 | `1_kfold_cv.html` | Đo lại hiệu năng bằng 5-Fold không tăng cường dữ liệu | Dạng giải thích · 4 câu kiểm tra |
| 2 | Câu 2 | `2_conditional_accuracy.html` | Tỷ lệ đúng chỉ với người yêu cầu và chỉ với người không yêu cầu | Dạng giải thích · 3 câu kiểm tra |
| 3 | Câu 3 | `3_problems_fixes.html` | Chuyện gì xảy ra khi gọi con số đó là hiệu năng | Dạng phương pháp · 4 câu kiểm tra |
| 4 | Câu 4 | `4_html_deploy.html` | Mô hình đó nhét vào HTML có được không | Dạng tổng kết · 3 câu kiểm tra · hướng dẫn |
| 5 | Câu 5 | `5_similar_cases.html` | Sự kiện hiếm có ở khắp nơi | Dạng tổng kết · 3 câu kiểm tra · hướng dẫn |

Trang đầu `index.html` · đáp án cho người dạy `answers.html` (#a1 … #a5)

## Ràng buộc chung của bài tập (mọi tập đều tuân thủ)

- Cấm tăng cường dữ liệu (SMOTE · ADASYN · oversampling · tổng hợp · nhân bản). Chỉ xử lý mất cân bằng bằng `class_weight='balanced'` và ngưỡng
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, 5 điểm theo fold + trung bình ± độ lệch chuẩn
- Tiền xử lý chỉ fit trên fold học bên trong Pipeline, ngưỡng chỉ lấy từ xác suất kiểm định chéo trên dữ liệu học
- Cấm báo cáo chỉ bằng Accuracy

## Thư mục

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## Dữ liệu

- Nguồn gốc: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- `data/travel_insurance.csv` trong kho này là **bản sao có nội dung giống** tệp trên (MD5 97b63f816e280e59165695868b734afd, chỉ đổi khoảng trắng trong tên tệp thành gạch dưới). 63.326 dòng × 11 cột, 927 yêu cầu bồi thường (1,46%).
- Mã (`common.load_raw`) đọc theo thứ tự: tệp trong kho → địa chỉ kho → địa chỉ nguồn gốc.
- Không tạo dữ liệu giả hay tăng cường dữ liệu. Quy tắc làm sạch (không xóa dòng nào) giống phần 2 của Insurtech_01.

## Lưu ý

Đây là ví dụ phục vụ giáo dục, không phải tư vấn về mua bảo hiểm, phí bảo hiểm hay bồi thường. Thẩm định bảo hiểm và tính phí thực tế tuân theo quy định giám sát và tiêu chuẩn tính toán bảo hiểm. Việc sử dụng các đặc điểm gây bất lợi cho một nhóm nhất định (ví dụ: giới tính, tuổi) có thể bị cấm hoặc hạn chế.

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский（翻译待定）

---
<a id="ko"></a>
# AI（人工智能）x 商业 #1 保险科技_02_分类模型_实战

An interactive tutorial that walks through five problems of the machine-learning assignment “Predicting Travel Insurance Claims”, one problem per episode. On data with an extreme imbalance of 1.46% claims, it measures performance with 5-Fold cross-validation without data augmentation, defines accuracy for claimants alone, fixes the pitfalls of calling that number performance, exports the model as a single HTML file with no server, and compares the same problem in other industries. Previous series: [Insurtech_01 Classification Model](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- Text: Text · Ahn Sangsun (CEO, M-Robo Co., Ltd.)
- License: CC BY-NC 4.0 (text, code, figures). Data follows the terms of the original source.
- Public address: https://adminmrobo.github.io/ai-biz-insurtech-02/ (the repository name is chosen by the author)

## Language

| Language | Folder | Status |
|---|---|---|
| 한국어 | `/` | Original |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Translation planned |

## Assignment items and episodes

| Episode | Assignment | 文件 | Title | Type |
|---|---|---|---|---|
| 1 | Item 1 | `1_kfold_cv.html` | Measuring performance with 5-Fold and no augmentation | Explanation · 4 check questions |
| 2 | Item 2 | `2_conditional_accuracy.html` | 只在理赔者、只在未理赔者中猜对的比例 | Explanation · 3 check questions |
| 3 | Item 3 | `3_problems_fixes.html` | 把那个数字当成性能会发生什么 | Method · 4 check questions |
| 4 | Item 4 | `4_html_deploy.html` | 把模型放进 HTML，真的可以吗 | Summary · 3 check questions · guidelines |
| 5 | Item 5 | `5_similar_cases.html` | 稀有事件无处不在 | Summary · 3 check questions · guidelines |

Home page `index.html` · answers for educators `answers.html` (#a1 … #a5)

## Common constraints of the assignment (every episode follows them)

- No data augmentation (SMOTE · ADASYN · oversampling · synthesis · duplication). Imbalance is handled only with `class_weight='balanced'` and the threshold
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, five per-fold scores + mean ± standard deviation
- Preprocessing is fit only on the training folds inside a Pipeline; the threshold comes only from cross-validated probabilities on the training data
- Do not report Accuracy alone

## Folder

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## 数据

- Original source: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- 本仓库的 `data/travel_insurance.csv` 是与上述文件**内容相同的副本**（MD5 97b63f816e280e59165695868b734afd，仅将文件名中的空格改为下划线）。63,326行 × 11列，理赔927笔（1.46%）。
- The code (`common.load_raw`) reads in this order: file inside the repository → repository URL → original source URL.
- No synthetic data generation or data augmentation is performed. The cleaning rules (no rows deleted) are the same as in Insurtech_01 Episode 2.

## Caution

This is an educational example and is not advice on insurance enrollment, premiums, or compensation. Real insurance underwriting and premium calculation follow regulatory rules and actuarial standards. Use of characteristics that disadvantage particular groups (e.g., sex or age) may be prohibited or restricted.

---

<a id="en"></a>

**[Korean](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (translation planned)

---
<a id="ko"></a>
# AI (Artificial Intelligence) x Business #1 InsurTech_02_Classification_Model_Hands-on

An interactive tutorial that walks through five problems from a machine learning assignment, "Predicting Travel Insurance Claims," one problem per episode. On data with an extreme imbalance of 1.46% claims, it measures performance with 5-fold cross-validation without data augmentation, defines accuracy among claimants alone, fixes the pitfalls of calling that number the performance, exports the model as a single HTML file with no server, and compares it with the same problem in other industries. Previous series: [Insurtech_01 Classification Model](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- Text: Text · Ahn Sangsun (CEO, M-Robo Inc.)
- License: CC BY-NC 4.0 (text, code, figures). Data follows the terms of the original source.
- Public URL: https://adminmrobo.github.io/ai-biz-insurtech-02/ (the repository name was chosen by the author)

## Language

| Language | Folder | Status |
|---|---|---|
| 한국어 | `/` | Original |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Translation planned |

## Assignment problems and episodes

| Episode | Assignment | Files | Title | Type |
|---|---|---|---|---|
| 1 | Item 1 | `1_kfold_cv.html` | Measuring performance with 5-Fold, without augmentation | Explanatory · 4 check questions |
| 2 | Item 2 | `2_conditional_accuracy.html` | Accuracy among those who claimed and those who did not | Explanatory · 3 check questions |
| 3 | Item 3 | `3_problems_fixes.html` | What happens when that number is called the performance | Method · 4 check questions |
| 4 | Item 4 | `4_html_deploy.html` | Can that model just be put into HTML as is? | Summary · 3 check questions · guidelines |
| 5 | Item 5 | `5_similar_cases.html` | Rare events are everywhere | Summary · 3 check questions · guidelines |

Start page `index.html` · Answers for educators `answers.html` (#a1 … #a5)

## Common constraints for the assignment (every episode follows them)

- No data augmentation (SMOTE · ADASYN · oversampling · synthesis · duplication). Imbalance is handled only with `class_weight='balanced'` and thresholds
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, 5 per-fold scores + mean ± standard deviation
- Preprocessing is fit only on the training folds inside a Pipeline; thresholds come only from cross-validated probabilities on the training data
- Never report accuracy alone

## Folder

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## Data

- Original source: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- The `data/travel_insurance.csv` in this repository is a **copy with the same contents** as the file above (MD5 97b63f816e280e59165695868b734afd; only the spaces in the file name were replaced with underscores). 63,326 rows × 11 columns, 927 claims (1.46%).
- The code (`common.load_raw`) reads in this order: the file in the repository → the repository URL → the original source URL.
- No synthetic data generation or data augmentation. The cleaning rules (no rows deleted) are the same as Insurtech_01 Episode 2.

## Caution

This is an educational example and not advice on buying insurance, insurance premiums, or claims payments. Real insurance underwriting and premium calculation follow regulatory rules and actuarial standards. Using traits that disadvantage specific groups (e.g., gender or age) may be prohibited or restricted.

---

<a id="zh"></a>

**[한국어](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский（翻译待定）

---
<a id="ko"></a>
# AI（人工智能）x 商业 #1 保险科技_02_分类模型_实战

An interactive tutorial that walks through five problems of the machine-learning assignment “Predicting Travel Insurance Claims”, one problem per episode. On data with an extreme imbalance of 1.46% claims, it measures performance with 5-Fold cross-validation without data augmentation, defines accuracy for claimants alone, fixes the pitfalls of calling that number performance, exports the model as a single HTML file with no server, and compares the same problem in other industries. Previous series: [Insurtech_01 Classification Model](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- Text: Text · Ahn Sangsun (CEO, M-Robo Co., Ltd.)
- License: CC BY-NC 4.0 (text, code, figures). Data follows the terms of the original source.
- Public address: https://adminmrobo.github.io/ai-biz-insurtech-02/ (the repository name is chosen by the author)

## Language

| Language | Folder | Status |
|---|---|---|
| 한국어 | `/` | Original |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Translation planned |

## Assignment items and episodes

| Episode | Assignment | 文件 | Title | Type |
|---|---|---|---|---|
| 1 | Item 1 | `1_kfold_cv.html` | Measuring performance with 5-Fold and no augmentation | Explanation · 4 check questions |
| 2 | Item 2 | `2_conditional_accuracy.html` | 只在理赔者、只在未理赔者中猜对的比例 | Explanation · 3 check questions |
| 3 | Item 3 | `3_problems_fixes.html` | 把那个数字当成性能会发生什么 | Method · 4 check questions |
| 4 | Item 4 | `4_html_deploy.html` | 把模型放进 HTML，真的可以吗 | Summary · 3 check questions · guidelines |
| 5 | Item 5 | `5_similar_cases.html` | 稀有事件无处不在 | Summary · 3 check questions · guidelines |

Home page `index.html` · answers for educators `answers.html` (#a1 … #a5)

## Common constraints of the assignment (every episode follows them)

- No data augmentation (SMOTE · ADASYN · oversampling · synthesis · duplication). Imbalance is handled only with `class_weight='balanced'` and the threshold
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, five per-fold scores + mean ± standard deviation
- Preprocessing is fit only on the training folds inside a Pipeline; the threshold comes only from cross-validated probabilities on the training data
- Do not report Accuracy alone

## Folder

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## 数据

- Original source: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- 本仓库的 `data/travel_insurance.csv` 是与上述文件**内容相同的副本**（MD5 97b63f816e280e59165695868b734afd，仅将文件名中的空格改为下划线）。63,326行 × 11列，理赔927笔（1.46%）。
- The code (`common.load_raw`) reads in this order: file inside the repository → repository URL → original source URL.
- No synthetic data generation or data augmentation is performed. The cleaning rules (no rows deleted) are the same as in Insurtech_01 Episode 2.

## Caution

This is an educational example and is not advice on insurance enrollment, premiums, or compensation. Real insurance underwriting and premium calculation follow regulatory rules and actuarial standards. Use of characteristics that disadvantage particular groups (e.g., sex or age) may be prohibited or restricted.

---

<a id="ja"></a>

**[한국어](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский（翻译待定）

---
<a id="ko"></a>
# AI(人工知能) x ビジネス #1 インシュアテック_02_分類モデル_実践

機械学習の課題「旅行者の保険金請求（Claim）予測」の5つの問題を、1編に1問ずつ追って解くインタラクティブなチュートリアルです。請求率1.46%という極端に偏ったデータで、データ拡張なしに 5-Fold 交差検証で性能を測り、請求者だけの正解率を定義し、その数字を性能と呼ぶときの落とし穴を直し、モデルをサーバーなしの HTML 1つに書き出し、別の業界の同じ問題と比べます。前シリーズ：[インシュアテック_01 分類モデル](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- 執筆：Ahn Sangsun（株式会社M-Robo 代表）
- ライセンス：CC BY-NC 4.0（文章・コード・図）。データは元の出典の条件に従います。
- 公開アドレス：https://adminmrobo.github.io/ai-biz-insurtech-02/（リポジトリ名は作者が決めたもの）

## 言語

| 言語 | フォルダ | 状態 |
|---|---|---|
| 한국어 | `/` | 原文 |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | 翻訳予定 |

## 課題の問題と編

| 編 | 課題 | ファイル | タイトル | タイプ |
|---|---|---|---|---|
| 1 | 問題 1 | `1_kfold_cv.html` | データ拡張なしで5-Foldにより性能を測り直す | 解説型・確認問題 4 |
| 2 | 問題 2 | `2_conditional_accuracy.html` | 請求者のみ、未請求者のみを正しく当てた割合 | 解説型・確認問題 3 |
| 3 | 問題 3 | `3_problems_fixes.html` | その数字を性能と呼ぶと起きること | 方法型・確認問題 4 |
| 4 | 問題 4 | `4_html_deploy.html` | そのモデル、HTMLにそのまま入れてもいい？ | 整理型・確認問題 3・ガイドライン |
| 5 | 問題 5 | `5_similar_cases.html` | 希少事象はどこにでもある | 整理型・確認問題 3・ガイドライン |

最初の画面 `index.html` ・教育者用の正解 `answers.html`（#a1 … #a5）

## 課題の共通の制約（すべての編が守る）

- データ拡張の禁止（SMOTE・ADASYN・オーバーサンプリング・合成・複製）。不均衡は `class_weight='balanced'` と閾値だけで扱う
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`、fold ごとのスコア5つ＋平均 ± 標準偏差
- 前処理は Pipeline の中で学習 fold だけに fit、閾値は学習データの交差検証確率だけで決める
- Accuracy 単独での報告は禁止

## フォルダ

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## データ

- 元の出典：https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- このリポジトリの `data/travel_insurance.csv` は上のファイルと**内容が同じコピー**です（MD5 97b63f816e280e59165695868b734afd、ファイル名の空白のみアンダースコアに）。63,326行 × 11列、請求927件（1.46%）。
- コード（`common.load_raw`）は、リポジトリ内のファイル → リポジトリのアドレス → 元の出典のアドレス の順に読みます。
- 仮想データの作成やデータ拡張は行いません。整理のルール（行の削除なし）はインシュアテック_01 の2編と同じです。

## 注意

教育用の例であり、保険加入・保険料・補償についての助言ではありません。実際の保険審査と保険料の算定は、監督規定と数理の基準に従います。特定の集団に不利になる特性（例：性別・年齢）の利用は、禁止または制限される場合があります。

---

<a id="uz"></a>

**[Koreyscha](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (tarjima kutilmoqda)

---
<a id="ko"></a>
# AI(sun'iy intellekt) x biznes #1 insurtech_02_tasnif_modeli_amaliyot

«Sayohatchi sug'urtasi to'lovi da'vosini (Claim) bashorat qilish» mashg'ulotining besh topshirig'ini har bir qismda bittadan bajarib boruvchi interaktiv qo'llanma. 1.46% da'vo bilan juda nomutanosib ma'lumotda, ma'lumot ko'paytirmasdan 5-Fold kross-validatsiya bilan samaradorlikni o'lchaymiz, faqat da'vo qiluvchilardagi aniqlikni aniqlaymiz, shu raqamni samaradorlik deb atashdagi xatoni tuzatamiz, modelni serversiz bitta HTML ga eksport qilamiz va boshqa sohadagi shu muammo bilan solishtiramiz. Oldingi seriya: [insurtech_01 tasnif modeli](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- Matn: matn · An Sangsun (M-Robo kompaniyasi rahbari)
- Litsenziya: CC BY-NC 4.0 (matn · kod · rasmlar). Ma'lumot asl manbaning shartlariga bo'ysunadi.
- Ochiq manzil: https://adminmrobo.github.io/ai-biz-insurtech-02/ (ombor nomini muallif belgilaydi)

## Til

| Til | Papka | Holat |
|---|---|---|
| 한국어 | `/` | Asl |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Tarjima kutilmoqda |

## Topshiriq va qismlar

| Qism | Topshiriq | Fayllar | Sarlavha | Turi |
|---|---|---|---|---|
| 1 | Topshiriq 1 | `1_kfold_cv.html` | Augmentatsiyasiz 5-Fold bilan samaradorlikni o'lchash | Izohli · nazorat savollari 4 |
| 2 | Topshiriq 2 | `2_conditional_accuracy.html` | Faqat da'vo qiluvchilar va faqat da'vosizlarni to'g'ri topish ulushi | Izohli · nazorat savollari 3 |
| 3 | Topshiriq 3 | `3_problems_fixes.html` | Bu raqamni samaradorlik deb atasak, nima bo'ladi | Usulli · nazorat savollari 4 |
| 4 | Topshiriq 4 | `4_html_deploy.html` | Bu modelni HTML'ga aynan joylasa bo'ladimi | Xulosaviy · nazorat savollari 3 · ko'rsatma |
| 5 | Topshiriq 5 | `5_similar_cases.html` | Kam uchraydigan hodisalar hamma joyda bor | Xulosaviy · nazorat savollari 3 · ko'rsatma |

Bosh sahifa `index.html` · o'qituvchi uchun javoblar `answers.html` (#a1 … #a5)

## Barcha topshiriqlar uchun umumiy cheklovlar (har bir qism ularga rioya qiladi)

- Ma'lumotni ko'paytirish taqiqlanadi (SMOTE · ADASYN · oversampling · sintez · nusxalash). Nomutanosiblik faqat `class_weight='balanced'` va chegara orqali hal qilinadi
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, har bir fold uchun 5 ball + o'rtacha ± standart og'ish
- Oldindan ishlov faqat Pipeline ichida o'quv foldiga fit qilinadi, chegara faqat o'quv ma'lumotidagi kross-validatsiya ehtimolliklari bilan tanlanadi
- Faqat Accuracy bilan hisobot berish taqiqlanadi

## Papka

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## Maʼlumot

- Asl manba: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- Ushbu repozitoriydagi `data/travel_insurance.csv` yuqoridagi fayl bilan **mazmuni bir xil nusxa** (MD5 97b63f816e280e59165695868b734afd, fayl nomidagi boʻshliqlar pastki chiziqqa almashtirilgan). 63 326 qator × 11 ustun, daʼvolar 927 ta (1,46%).
- Kod (`common.load_raw`) avval ombordagi faylni, so'ng ombor manzilini, keyin asl manba manzilini o'qiydi.
- Soxta ma'lumot yaratilmaydi va ma'lumot ko'paytirilmaydi. Tozalash qoidasi (qator o'chirilmaydi) insurtech_01 ning 2-qismidagi bilan bir xil.

## Ogohlantirish

Bu o'quv misoli, sug'urta olish, sug'urta to'lovi yoki kompensatsiya bo'yicha maslahat emas. Haqiqiy sug'urta ko'rib chiqish va sug'urta tarifini hisoblash nazorat qoidalari va aktuar mezonlariga amal qiladi. Ma'lum guruhga nisbatan noqulay xususiyatlar (masalan, jins yoki yosh) ishlatish taqiqlanishi yoki cheklanishi mumkin.

---

<a id="ru"></a>

**[한국어](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский（翻译待定）

---
<a id="ko"></a>
# AI(искусственный интеллект) x бизнес #1 Insurtech_02_классификация_практика

Интерактивный учебник, в котором пять вопросов задания «Прогноз подачи иска по страхованию путешественников» разбираются по одному в каждой серии. На данных с крайне неравномерным распределением (иски 1,46%) без аугментации измеряем качество с помощью 5-Fold кросс-валидации, определяем точность только для заявителей, исправляем ошибку при выдаче этого числа за качество модели, экспортируем модель в один HTML без сервера и сравниваем с той же задачей в других отраслях. Предыдущая серия: [Insurtech_01 классификация](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- Текст: Ан Сансун (генеральный директор M-Robo)
- Лицензия: CC BY-NC 4.0 (текст, код, иллюстрации). Данные соответствуют условиям исходного источника.
- Публичный адрес: https://adminmrobo.github.io/ai-biz-insurtech-02/ (имя репозитория выбрано автором)

## Язык

| Язык | Папка | Статус |
|---|---|---|
| 한국어 | `/` | Оригинал |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Перевод ожидается |

## Задания и серии

| Серия | Задание | Файлы | Название | Тип |
|---|---|---|---|---|
| 1 | Задача 1 | `1_kfold_cv.html` | Оценка качества через 5-Fold без аугментации | Разбор · контрольных вопросов 4 |
| 2 | Задача 2 | `2_conditional_accuracy.html` | Доля верных прогнозов только для заявителей и только для незаявителей | Разбор · контрольных вопросов 3 |
| 3 | Задача 3 | `3_problems_fixes.html` | Что будет, если назвать это число качеством | Метод · контрольных вопросов 4 |
| 4 | Задача 4 | `4_html_deploy.html` | Можно ли просто вставить эту модель в HTML | Итоги · контрольных вопросов 3 · руководство |
| 5 | Задача 5 | `5_similar_cases.html` | Редкие события встречаются повсюду | Итоги · контрольных вопросов 3 · руководство |

Стартовая страница `index.html` · ответы для преподавателя `answers.html` (#a1 … #a5)

## Общие ограничения задания (соблюдаются во всех сериях)

- Запрет на аугментацию данных (SMOTE · ADASYN · оверсэмплинг · синтез · дублирование). Дисбаланс — только через `class_weight='balanced'` и порог
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, 5 оценок по fold + среднее ± стандартное отклонение
- Предобработка — только внутри Pipeline и только на обучающих fold; порог — только по вероятностям кросс-валидации на обучающих данных
- Точность (Accuracy) в одиночку не отчитываем

## Папка

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## данные

- Исходный источник: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- `data/travel_insurance.csv` в этом репозитории — **копия с тем же содержимым**, что и файл выше (MD5 97b63f816e280e59165695868b734afd, пробелы в имени файла заменены подчёркиванием). 63 326 строк × 11 столбцов, заявления 927 (1,46%).
- Код (`common.load_raw`) читает файл в таком порядке: файл в репозитории → адрес репозитория → адрес исходного источника.
- Искусственные данные не создаём и аугментацию не применяем. Правило очистки (удаление строк не выполняется) такое же, как в Insurtech_01 серии 2.

## Внимание

Это учебный пример, не совет по оформлению страховки, тарифам или выплатам. Реальная страховая оценка и расчёт тарифов ведутся по нормативам надзора и актуарным стандартам. Использование признаков, невыгодных для отдельных групп (например, пола или возраста), может быть запрещено или ограничено.

---

<a id="vi"></a>

**[Tiếng Hàn](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (sẽ dịch)

---
<a id="ko"></a>
# AI (Trí tuệ nhân tạo) x Kinh doanh #1 Insurtech_02_Mô hình phân loại_thực hành

Đây là hướng dẫn tương tác để giải từng câu trong năm câu hỏi của bài tập học máy “Dự đoán yêu cầu bồi thường (Claim) bảo hiểm du lịch”, mỗi tập một câu. Trên dữ liệu mất cân bằng cực độ với 1,46% yêu cầu bồi thường, không tăng cường dữ liệu, đo hiệu năng bằng kiểm định chéo 5-Fold, định nghĩa độ chính xác chỉ dành cho người yêu cầu bồi thường, sửa cái bẫy khi gọi con số đó là hiệu năng, xuất mô hình thành một tệp HTML không cần máy chủ, và so sánh với bài toán tương tự ở ngành khác. Series trước: [Insurtech_01 Bài toán phân loại](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- Bài viết: Bài viết · Ahn Sangsun (Giám đốc điều hành M-Robo)
- Giấy phép: CC BY-NC 4.0 (bài viết, mã nguồn, hình minh họa). Dữ liệu tuân theo điều kiện của nguồn gốc.
- Địa chỉ công khai: https://adminmrobo.github.io/ai-biz-insurtech-02/ (tên kho do tác giả quyết định)

## Ngôn ngữ

| Ngôn ngữ | Thư mục | Trạng thái |
|---|---|---|
| 한국어 | `/` | Bản gốc |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Dự kiến dịch |

## Câu hỏi và phần của bài tập

| Tập | Bài tập | Tệp | Tiêu đề | Loại |
|---|---|---|---|---|
| 1 | Câu 1 | `1_kfold_cv.html` | Đo lại hiệu năng bằng 5-Fold không tăng cường dữ liệu | Dạng giải thích · 4 câu kiểm tra |
| 2 | Câu 2 | `2_conditional_accuracy.html` | Tỷ lệ đúng chỉ với người yêu cầu và chỉ với người không yêu cầu | Dạng giải thích · 3 câu kiểm tra |
| 3 | Câu 3 | `3_problems_fixes.html` | Chuyện gì xảy ra khi gọi con số đó là hiệu năng | Dạng phương pháp · 4 câu kiểm tra |
| 4 | Câu 4 | `4_html_deploy.html` | Mô hình đó nhét vào HTML có được không | Dạng tổng kết · 3 câu kiểm tra · hướng dẫn |
| 5 | Câu 5 | `5_similar_cases.html` | Sự kiện hiếm có ở khắp nơi | Dạng tổng kết · 3 câu kiểm tra · hướng dẫn |

Trang đầu `index.html` · đáp án cho người dạy `answers.html` (#a1 … #a5)

## Ràng buộc chung của bài tập (mọi tập đều tuân thủ)

- Cấm tăng cường dữ liệu (SMOTE · ADASYN · oversampling · tổng hợp · nhân bản). Chỉ xử lý mất cân bằng bằng `class_weight='balanced'` và ngưỡng
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, 5 điểm theo fold + trung bình ± độ lệch chuẩn
- Tiền xử lý chỉ fit trên fold học bên trong Pipeline, ngưỡng chỉ lấy từ xác suất kiểm định chéo trên dữ liệu học
- Cấm báo cáo chỉ bằng Accuracy

## Thư mục

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## Dữ liệu

- Nguồn gốc: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- `data/travel_insurance.csv` trong kho này là **bản sao có nội dung giống** tệp trên (MD5 97b63f816e280e59165695868b734afd, chỉ đổi khoảng trắng trong tên tệp thành gạch dưới). 63.326 dòng × 11 cột, 927 yêu cầu bồi thường (1,46%).
- Mã (`common.load_raw`) đọc theo thứ tự: tệp trong kho → địa chỉ kho → địa chỉ nguồn gốc.
- Không tạo dữ liệu giả hay tăng cường dữ liệu. Quy tắc làm sạch (không xóa dòng nào) giống phần 2 của Insurtech_01.

## Lưu ý

Đây là ví dụ phục vụ giáo dục, không phải tư vấn về mua bảo hiểm, phí bảo hiểm hay bồi thường. Thẩm định bảo hiểm và tính phí thực tế tuân theo quy định giám sát và tiêu chuẩn tính toán bảo hiểm. Việc sử dụng các đặc điểm gây bất lợi cho một nhóm nhất định (ví dụ: giới tính, tuổi) có thể bị cấm hoặc hạn chế.

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (번역 예정)

---
<a id="ko"></a>
# AI(人工知能) x ビジネス #1 インシュアテック_02_分類モデル_実践

機械学習の課題「旅行者の保険金請求（Claim）予測」の5つの問題を、1編に1問ずつ追って解くインタラクティブなチュートリアルです。請求率1.46%という極端に偏ったデータで、データ拡張なしに 5-Fold 交差検証で性能を測り、請求者だけの正解率を定義し、その数字を性能と呼ぶときの落とし穴を直し、モデルをサーバーなしの HTML 1つに書き出し、別の業界の同じ問題と比べます。前シリーズ：[インシュアテック_01 分類モデル](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- 執筆：Ahn Sangsun（株式会社M-Robo 代表）
- ライセンス：CC BY-NC 4.0（文章・コード・図）。データは元の出典の条件に従います。
- 公開アドレス：https://adminmrobo.github.io/ai-biz-insurtech-02/（リポジトリ名は作者が決めたもの）

## 言語

| 言語 | フォルダ | 状態 |
|---|---|---|
| 한국어 | `/` | 原文 |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | 翻訳予定 |

## 課題の問題と編

| 編 | 課題 | ファイル | タイトル | タイプ |
|---|---|---|---|---|
| 1 | 問題 1 | `1_kfold_cv.html` | データ拡張なしで5-Foldにより性能を測り直す | 解説型・確認問題 4 |
| 2 | 問題 2 | `2_conditional_accuracy.html` | 請求者のみ、未請求者のみを正しく当てた割合 | 解説型・確認問題 3 |
| 3 | 問題 3 | `3_problems_fixes.html` | その数字を性能と呼ぶと起きること | 方法型・確認問題 4 |
| 4 | 問題 4 | `4_html_deploy.html` | そのモデル、HTMLにそのまま入れてもいい？ | 整理型・確認問題 3・ガイドライン |
| 5 | 問題 5 | `5_similar_cases.html` | 希少事象はどこにでもある | 整理型・確認問題 3・ガイドライン |

最初の画面 `index.html` ・教育者用の正解 `answers.html`（#a1 … #a5）

## 課題の共通の制約（すべての編が守る）

- データ拡張の禁止（SMOTE・ADASYN・オーバーサンプリング・合成・複製）。不均衡は `class_weight='balanced'` と閾値だけで扱う
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`、fold ごとのスコア5つ＋平均 ± 標準偏差
- 前処理は Pipeline の中で学習 fold だけに fit、閾値は学習データの交差検証確率だけで決める
- Accuracy 単独での報告は禁止

## フォルダ

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## データ

- 元の出典：https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- このリポジトリの `data/travel_insurance.csv` は上のファイルと**内容が同じコピー**です（MD5 97b63f816e280e59165695868b734afd、ファイル名の空白のみアンダースコアに）。63,326行 × 11列、請求927件（1.46%）。
- コード（`common.load_raw`）は、リポジトリ内のファイル → リポジトリのアドレス → 元の出典のアドレス の順に読みます。
- 仮想データの作成やデータ拡張は行いません。整理のルール（行の削除なし）はインシュアテック_01 の2編と同じです。

## 注意

教育用の例であり、保険加入・保険料・補償についての助言ではありません。実際の保険審査と保険料の算定は、監督規定と数理の基準に従います。特定の集団に不利になる特性（例：性別・年齢）の利用は、禁止または制限される場合があります。

---

<a id="en"></a>

**[Korean](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (translation planned)

---
<a id="ko"></a>
# AI (Artificial Intelligence) x Business #1 InsurTech_02_Classification_Model_Hands-on

An interactive tutorial that walks through five problems from a machine learning assignment, "Predicting Travel Insurance Claims," one problem per episode. On data with an extreme imbalance of 1.46% claims, it measures performance with 5-fold cross-validation without data augmentation, defines accuracy among claimants alone, fixes the pitfalls of calling that number the performance, exports the model as a single HTML file with no server, and compares it with the same problem in other industries. Previous series: [Insurtech_01 Classification Model](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- Text: Text · Ahn Sangsun (CEO, M-Robo Inc.)
- License: CC BY-NC 4.0 (text, code, figures). Data follows the terms of the original source.
- Public URL: https://adminmrobo.github.io/ai-biz-insurtech-02/ (the repository name was chosen by the author)

## Language

| Language | Folder | Status |
|---|---|---|
| 한국어 | `/` | Original |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Translation planned |

## Assignment problems and episodes

| Episode | Assignment | Files | Title | Type |
|---|---|---|---|---|
| 1 | Item 1 | `1_kfold_cv.html` | Measuring performance with 5-Fold, without augmentation | Explanatory · 4 check questions |
| 2 | Item 2 | `2_conditional_accuracy.html` | Accuracy among those who claimed and those who did not | Explanatory · 3 check questions |
| 3 | Item 3 | `3_problems_fixes.html` | What happens when that number is called the performance | Method · 4 check questions |
| 4 | Item 4 | `4_html_deploy.html` | Can that model just be put into HTML as is? | Summary · 3 check questions · guidelines |
| 5 | Item 5 | `5_similar_cases.html` | Rare events are everywhere | Summary · 3 check questions · guidelines |

Start page `index.html` · Answers for educators `answers.html` (#a1 … #a5)

## Common constraints for the assignment (every episode follows them)

- No data augmentation (SMOTE · ADASYN · oversampling · synthesis · duplication). Imbalance is handled only with `class_weight='balanced'` and thresholds
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, 5 per-fold scores + mean ± standard deviation
- Preprocessing is fit only on the training folds inside a Pipeline; thresholds come only from cross-validated probabilities on the training data
- Never report accuracy alone

## Folder

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## Data

- Original source: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- The `data/travel_insurance.csv` in this repository is a **copy with the same contents** as the file above (MD5 97b63f816e280e59165695868b734afd; only the spaces in the file name were replaced with underscores). 63,326 rows × 11 columns, 927 claims (1.46%).
- The code (`common.load_raw`) reads in this order: the file in the repository → the repository URL → the original source URL.
- No synthetic data generation or data augmentation. The cleaning rules (no rows deleted) are the same as Insurtech_01 Episode 2.

## Caution

This is an educational example and not advice on buying insurance, insurance premiums, or claims payments. Real insurance underwriting and premium calculation follow regulatory rules and actuarial standards. Using traits that disadvantage specific groups (e.g., gender or age) may be prohibited or restricted.

---

<a id="zh"></a>

**[한국어](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (번역 예정)

---
<a id="ko"></a>
# AI（人工智能）x 商业 #1 保险科技_02_分类模型_实战

An interactive tutorial that walks through five problems of the machine-learning assignment “Predicting Travel Insurance Claims”, one problem per episode. On data with an extreme imbalance of 1.46% claims, it measures performance with 5-Fold cross-validation without data augmentation, defines accuracy for claimants alone, fixes the pitfalls of calling that number performance, exports the model as a single HTML file with no server, and compares the same problem in other industries. Previous series: [Insurtech_01 Classification Model](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- Text: Text · Ahn Sangsun (CEO, M-Robo Co., Ltd.)
- License: CC BY-NC 4.0 (text, code, figures). Data follows the terms of the original source.
- Public address: https://adminmrobo.github.io/ai-biz-insurtech-02/ (the repository name is chosen by the author)

## Language

| Language | Folder | Status |
|---|---|---|
| 한국어 | `/` | Original |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Translation planned |

## Assignment items and episodes

| Episode | Assignment | 文件 | Title | Type |
|---|---|---|---|---|
| 1 | Item 1 | `1_kfold_cv.html` | Measuring performance with 5-Fold and no augmentation | Explanation · 4 check questions |
| 2 | Item 2 | `2_conditional_accuracy.html` | 只在理赔者、只在未理赔者中猜对的比例 | Explanation · 3 check questions |
| 3 | Item 3 | `3_problems_fixes.html` | 把那个数字当成性能会发生什么 | Method · 4 check questions |
| 4 | Item 4 | `4_html_deploy.html` | 把模型放进 HTML，真的可以吗 | Summary · 3 check questions · guidelines |
| 5 | Item 5 | `5_similar_cases.html` | 稀有事件无处不在 | Summary · 3 check questions · guidelines |

Home page `index.html` · answers for educators `answers.html` (#a1 … #a5)

## Common constraints of the assignment (every episode follows them)

- No data augmentation (SMOTE · ADASYN · oversampling · synthesis · duplication). Imbalance is handled only with `class_weight='balanced'` and the threshold
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, five per-fold scores + mean ± standard deviation
- Preprocessing is fit only on the training folds inside a Pipeline; the threshold comes only from cross-validated probabilities on the training data
- Do not report Accuracy alone

## Folder

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## 数据

- Original source: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- 本仓库的 `data/travel_insurance.csv` 是与上述文件**内容相同的副本**（MD5 97b63f816e280e59165695868b734afd，仅将文件名中的空格改为下划线）。63,326行 × 11列，理赔927笔（1.46%）。
- The code (`common.load_raw`) reads in this order: file inside the repository → repository URL → original source URL.
- No synthetic data generation or data augmentation is performed. The cleaning rules (no rows deleted) are the same as in Insurtech_01 Episode 2.

## Caution

This is an educational example and is not advice on insurance enrollment, premiums, or compensation. Real insurance underwriting and premium calculation follow regulatory rules and actuarial standards. Use of characteristics that disadvantage particular groups (e.g., sex or age) may be prohibited or restricted.

---

<a id="ja"></a>

**[한국어](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (번역 예정)

---
<a id="ko"></a>
# AI(人工知能) x ビジネス #1 インシュアテック_02_分類モデル_実践

機械学習の課題「旅行者の保険金請求（Claim）予測」の5つの問題を、1編に1問ずつ追って解くインタラクティブなチュートリアルです。請求率1.46%という極端に偏ったデータで、データ拡張なしに 5-Fold 交差検証で性能を測り、請求者だけの正解率を定義し、その数字を性能と呼ぶときの落とし穴を直し、モデルをサーバーなしの HTML 1つに書き出し、別の業界の同じ問題と比べます。前シリーズ：[インシュアテック_01 分類モデル](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- 執筆：Ahn Sangsun（株式会社M-Robo 代表）
- ライセンス：CC BY-NC 4.0（文章・コード・図）。データは元の出典の条件に従います。
- 公開アドレス：https://adminmrobo.github.io/ai-biz-insurtech-02/（リポジトリ名は作者が決めたもの）

## 言語

| 言語 | フォルダ | 状態 |
|---|---|---|
| 한국어 | `/` | 原文 |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | 翻訳予定 |

## 課題の問題と編

| 編 | 課題 | ファイル | タイトル | タイプ |
|---|---|---|---|---|
| 1 | 問題 1 | `1_kfold_cv.html` | データ拡張なしで5-Foldにより性能を測り直す | 解説型・確認問題 4 |
| 2 | 問題 2 | `2_conditional_accuracy.html` | 請求者のみ、未請求者のみを正しく当てた割合 | 解説型・確認問題 3 |
| 3 | 問題 3 | `3_problems_fixes.html` | その数字を性能と呼ぶと起きること | 方法型・確認問題 4 |
| 4 | 問題 4 | `4_html_deploy.html` | そのモデル、HTMLにそのまま入れてもいい？ | 整理型・確認問題 3・ガイドライン |
| 5 | 問題 5 | `5_similar_cases.html` | 希少事象はどこにでもある | 整理型・確認問題 3・ガイドライン |

最初の画面 `index.html` ・教育者用の正解 `answers.html`（#a1 … #a5）

## 課題の共通の制約（すべての編が守る）

- データ拡張の禁止（SMOTE・ADASYN・オーバーサンプリング・合成・複製）。不均衡は `class_weight='balanced'` と閾値だけで扱う
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`、fold ごとのスコア5つ＋平均 ± 標準偏差
- 前処理は Pipeline の中で学習 fold だけに fit、閾値は学習データの交差検証確率だけで決める
- Accuracy 単独での報告は禁止

## フォルダ

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## データ

- 元の出典：https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- このリポジトリの `data/travel_insurance.csv` は上のファイルと**内容が同じコピー**です（MD5 97b63f816e280e59165695868b734afd、ファイル名の空白のみアンダースコアに）。63,326行 × 11列、請求927件（1.46%）。
- コード（`common.load_raw`）は、リポジトリ内のファイル → リポジトリのアドレス → 元の出典のアドレス の順に読みます。
- 仮想データの作成やデータ拡張は行いません。整理のルール（行の削除なし）はインシュアテック_01 の2編と同じです。

## 注意

教育用の例であり、保険加入・保険料・補償についての助言ではありません。実際の保険審査と保険料の算定は、監督規定と数理の基準に従います。特定の集団に不利になる特性（例：性別・年齢）の利用は、禁止または制限される場合があります。

---

<a id="uz"></a>

**[Koreyscha](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (tarjima kutilmoqda)

---
<a id="ko"></a>
# AI(sun'iy intellekt) x biznes #1 insurtech_02_tasnif_modeli_amaliyot

«Sayohatchi sug'urtasi to'lovi da'vosini (Claim) bashorat qilish» mashg'ulotining besh topshirig'ini har bir qismda bittadan bajarib boruvchi interaktiv qo'llanma. 1.46% da'vo bilan juda nomutanosib ma'lumotda, ma'lumot ko'paytirmasdan 5-Fold kross-validatsiya bilan samaradorlikni o'lchaymiz, faqat da'vo qiluvchilardagi aniqlikni aniqlaymiz, shu raqamni samaradorlik deb atashdagi xatoni tuzatamiz, modelni serversiz bitta HTML ga eksport qilamiz va boshqa sohadagi shu muammo bilan solishtiramiz. Oldingi seriya: [insurtech_01 tasnif modeli](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- Matn: matn · An Sangsun (M-Robo kompaniyasi rahbari)
- Litsenziya: CC BY-NC 4.0 (matn · kod · rasmlar). Ma'lumot asl manbaning shartlariga bo'ysunadi.
- Ochiq manzil: https://adminmrobo.github.io/ai-biz-insurtech-02/ (ombor nomini muallif belgilaydi)

## Til

| Til | Papka | Holat |
|---|---|---|
| 한국어 | `/` | Asl |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Tarjima kutilmoqda |

## Topshiriq va qismlar

| Qism | Topshiriq | Fayllar | Sarlavha | Turi |
|---|---|---|---|---|
| 1 | Topshiriq 1 | `1_kfold_cv.html` | Augmentatsiyasiz 5-Fold bilan samaradorlikni o'lchash | Izohli · nazorat savollari 4 |
| 2 | Topshiriq 2 | `2_conditional_accuracy.html` | Faqat da'vo qiluvchilar va faqat da'vosizlarni to'g'ri topish ulushi | Izohli · nazorat savollari 3 |
| 3 | Topshiriq 3 | `3_problems_fixes.html` | Bu raqamni samaradorlik deb atasak, nima bo'ladi | Usulli · nazorat savollari 4 |
| 4 | Topshiriq 4 | `4_html_deploy.html` | Bu modelni HTML'ga aynan joylasa bo'ladimi | Xulosaviy · nazorat savollari 3 · ko'rsatma |
| 5 | Topshiriq 5 | `5_similar_cases.html` | Kam uchraydigan hodisalar hamma joyda bor | Xulosaviy · nazorat savollari 3 · ko'rsatma |

Bosh sahifa `index.html` · o'qituvchi uchun javoblar `answers.html` (#a1 … #a5)

## Barcha topshiriqlar uchun umumiy cheklovlar (har bir qism ularga rioya qiladi)

- Ma'lumotni ko'paytirish taqiqlanadi (SMOTE · ADASYN · oversampling · sintez · nusxalash). Nomutanosiblik faqat `class_weight='balanced'` va chegara orqali hal qilinadi
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, har bir fold uchun 5 ball + o'rtacha ± standart og'ish
- Oldindan ishlov faqat Pipeline ichida o'quv foldiga fit qilinadi, chegara faqat o'quv ma'lumotidagi kross-validatsiya ehtimolliklari bilan tanlanadi
- Faqat Accuracy bilan hisobot berish taqiqlanadi

## Papka

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## Maʼlumot

- Asl manba: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- Ushbu repozitoriydagi `data/travel_insurance.csv` yuqoridagi fayl bilan **mazmuni bir xil nusxa** (MD5 97b63f816e280e59165695868b734afd, fayl nomidagi boʻshliqlar pastki chiziqqa almashtirilgan). 63 326 qator × 11 ustun, daʼvolar 927 ta (1,46%).
- Kod (`common.load_raw`) avval ombordagi faylni, so'ng ombor manzilini, keyin asl manba manzilini o'qiydi.
- Soxta ma'lumot yaratilmaydi va ma'lumot ko'paytirilmaydi. Tozalash qoidasi (qator o'chirilmaydi) insurtech_01 ning 2-qismidagi bilan bir xil.

## Ogohlantirish

Bu o'quv misoli, sug'urta olish, sug'urta to'lovi yoki kompensatsiya bo'yicha maslahat emas. Haqiqiy sug'urta ko'rib chiqish va sug'urta tarifini hisoblash nazorat qoidalari va aktuar mezonlariga amal qiladi. Ma'lum guruhga nisbatan noqulay xususiyatlar (masalan, jins yoki yosh) ishlatish taqiqlanishi yoki cheklanishi mumkin.

---

<a id="ru"></a>

**[한국어](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (번역 예정)

---
<a id="ko"></a>
# AI(искусственный интеллект) x бизнес #1 Insurtech_02_классификация_практика

Интерактивный учебник, в котором пять вопросов задания «Прогноз подачи иска по страхованию путешественников» разбираются по одному в каждой серии. На данных с крайне неравномерным распределением (иски 1,46%) без аугментации измеряем качество с помощью 5-Fold кросс-валидации, определяем точность только для заявителей, исправляем ошибку при выдаче этого числа за качество модели, экспортируем модель в один HTML без сервера и сравниваем с той же задачей в других отраслях. Предыдущая серия: [Insurtech_01 классификация](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- Текст: Ан Сансун (генеральный директор M-Robo)
- Лицензия: CC BY-NC 4.0 (текст, код, иллюстрации). Данные соответствуют условиям исходного источника.
- Публичный адрес: https://adminmrobo.github.io/ai-biz-insurtech-02/ (имя репозитория выбрано автором)

## Язык

| Язык | Папка | Статус |
|---|---|---|
| 한국어 | `/` | Оригинал |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Перевод ожидается |

## Задания и серии

| Серия | Задание | Файлы | Название | Тип |
|---|---|---|---|---|
| 1 | Задача 1 | `1_kfold_cv.html` | Оценка качества через 5-Fold без аугментации | Разбор · контрольных вопросов 4 |
| 2 | Задача 2 | `2_conditional_accuracy.html` | Доля верных прогнозов только для заявителей и только для незаявителей | Разбор · контрольных вопросов 3 |
| 3 | Задача 3 | `3_problems_fixes.html` | Что будет, если назвать это число качеством | Метод · контрольных вопросов 4 |
| 4 | Задача 4 | `4_html_deploy.html` | Можно ли просто вставить эту модель в HTML | Итоги · контрольных вопросов 3 · руководство |
| 5 | Задача 5 | `5_similar_cases.html` | Редкие события встречаются повсюду | Итоги · контрольных вопросов 3 · руководство |

Стартовая страница `index.html` · ответы для преподавателя `answers.html` (#a1 … #a5)

## Общие ограничения задания (соблюдаются во всех сериях)

- Запрет на аугментацию данных (SMOTE · ADASYN · оверсэмплинг · синтез · дублирование). Дисбаланс — только через `class_weight='balanced'` и порог
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, 5 оценок по fold + среднее ± стандартное отклонение
- Предобработка — только внутри Pipeline и только на обучающих fold; порог — только по вероятностям кросс-валидации на обучающих данных
- Точность (Accuracy) в одиночку не отчитываем

## Папка

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## данные

- Исходный источник: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- `data/travel_insurance.csv` в этом репозитории — **копия с тем же содержимым**, что и файл выше (MD5 97b63f816e280e59165695868b734afd, пробелы в имени файла заменены подчёркиванием). 63 326 строк × 11 столбцов, заявления 927 (1,46%).
- Код (`common.load_raw`) читает файл в таком порядке: файл в репозитории → адрес репозитория → адрес исходного источника.
- Искусственные данные не создаём и аугментацию не применяем. Правило очистки (удаление строк не выполняется) такое же, как в Insurtech_01 серии 2.

## Внимание

Это учебный пример, не совет по оформлению страховки, тарифам или выплатам. Реальная страховая оценка и расчёт тарифов ведутся по нормативам надзора и актуарным стандартам. Использование признаков, невыгодных для отдельных групп (например, пола или возраста), может быть запрещено или ограничено.

---

<a id="vi"></a>

**[Tiếng Hàn](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (sẽ dịch)

---
<a id="ko"></a>
# AI (Trí tuệ nhân tạo) x Kinh doanh #1 Insurtech_02_Mô hình phân loại_thực hành

Đây là hướng dẫn tương tác để giải từng câu trong năm câu hỏi của bài tập học máy “Dự đoán yêu cầu bồi thường (Claim) bảo hiểm du lịch”, mỗi tập một câu. Trên dữ liệu mất cân bằng cực độ với 1,46% yêu cầu bồi thường, không tăng cường dữ liệu, đo hiệu năng bằng kiểm định chéo 5-Fold, định nghĩa độ chính xác chỉ dành cho người yêu cầu bồi thường, sửa cái bẫy khi gọi con số đó là hiệu năng, xuất mô hình thành một tệp HTML không cần máy chủ, và so sánh với bài toán tương tự ở ngành khác. Series trước: [Insurtech_01 Bài toán phân loại](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- Bài viết: Bài viết · Ahn Sangsun (Giám đốc điều hành M-Robo)
- Giấy phép: CC BY-NC 4.0 (bài viết, mã nguồn, hình minh họa). Dữ liệu tuân theo điều kiện của nguồn gốc.
- Địa chỉ công khai: https://adminmrobo.github.io/ai-biz-insurtech-02/ (tên kho do tác giả quyết định)

## Ngôn ngữ

| Ngôn ngữ | Thư mục | Trạng thái |
|---|---|---|
| 한국어 | `/` | Bản gốc |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Dự kiến dịch |

## Câu hỏi và phần của bài tập

| Tập | Bài tập | Tệp | Tiêu đề | Loại |
|---|---|---|---|---|
| 1 | Câu 1 | `1_kfold_cv.html` | Đo lại hiệu năng bằng 5-Fold không tăng cường dữ liệu | Dạng giải thích · 4 câu kiểm tra |
| 2 | Câu 2 | `2_conditional_accuracy.html` | Tỷ lệ đúng chỉ với người yêu cầu và chỉ với người không yêu cầu | Dạng giải thích · 3 câu kiểm tra |
| 3 | Câu 3 | `3_problems_fixes.html` | Chuyện gì xảy ra khi gọi con số đó là hiệu năng | Dạng phương pháp · 4 câu kiểm tra |
| 4 | Câu 4 | `4_html_deploy.html` | Mô hình đó nhét vào HTML có được không | Dạng tổng kết · 3 câu kiểm tra · hướng dẫn |
| 5 | Câu 5 | `5_similar_cases.html` | Sự kiện hiếm có ở khắp nơi | Dạng tổng kết · 3 câu kiểm tra · hướng dẫn |

Trang đầu `index.html` · đáp án cho người dạy `answers.html` (#a1 … #a5)

## Ràng buộc chung của bài tập (mọi tập đều tuân thủ)

- Cấm tăng cường dữ liệu (SMOTE · ADASYN · oversampling · tổng hợp · nhân bản). Chỉ xử lý mất cân bằng bằng `class_weight='balanced'` và ngưỡng
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, 5 điểm theo fold + trung bình ± độ lệch chuẩn
- Tiền xử lý chỉ fit trên fold học bên trong Pipeline, ngưỡng chỉ lấy từ xác suất kiểm định chéo trên dữ liệu học
- Cấm báo cáo chỉ bằng Accuracy

## Thư mục

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## Dữ liệu

- Nguồn gốc: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- `data/travel_insurance.csv` trong kho này là **bản sao có nội dung giống** tệp trên (MD5 97b63f816e280e59165695868b734afd, chỉ đổi khoảng trắng trong tên tệp thành gạch dưới). 63.326 dòng × 11 cột, 927 yêu cầu bồi thường (1,46%).
- Mã (`common.load_raw`) đọc theo thứ tự: tệp trong kho → địa chỉ kho → địa chỉ nguồn gốc.
- Không tạo dữ liệu giả hay tăng cường dữ liệu. Quy tắc làm sạch (không xóa dòng nào) giống phần 2 của Insurtech_01.

## Lưu ý

Đây là ví dụ phục vụ giáo dục, không phải tư vấn về mua bảo hiểm, phí bảo hiểm hay bồi thường. Thẩm định bảo hiểm và tính phí thực tế tuân theo quy định giám sát và tiêu chuẩn tính toán bảo hiểm. Việc sử dụng các đặc điểm gây bất lợi cho một nhóm nhất định (ví dụ: giới tính, tuổi) có thể bị cấm hoặc hạn chế.

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[Koreyscha](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (tarjima kutilmoqda)

---
<a id="ko"></a>
# AI(sun'iy intellekt) x biznes #1 insurtech_02_tasnif_modeli_amaliyot

«Sayohatchi sug'urtasi to'lovi da'vosini (Claim) bashorat qilish» mashg'ulotining besh topshirig'ini har bir qismda bittadan bajarib boruvchi interaktiv qo'llanma. 1.46% da'vo bilan juda nomutanosib ma'lumotda, ma'lumot ko'paytirmasdan 5-Fold kross-validatsiya bilan samaradorlikni o'lchaymiz, faqat da'vo qiluvchilardagi aniqlikni aniqlaymiz, shu raqamni samaradorlik deb atashdagi xatoni tuzatamiz, modelni serversiz bitta HTML ga eksport qilamiz va boshqa sohadagi shu muammo bilan solishtiramiz. Oldingi seriya: [insurtech_01 tasnif modeli](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- Matn: matn · An Sangsun (M-Robo kompaniyasi rahbari)
- Litsenziya: CC BY-NC 4.0 (matn · kod · rasmlar). Ma'lumot asl manbaning shartlariga bo'ysunadi.
- Ochiq manzil: https://adminmrobo.github.io/ai-biz-insurtech-02/ (ombor nomini muallif belgilaydi)

## Til

| Til | Papka | Holat |
|---|---|---|
| 한국어 | `/` | Asl |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Tarjima kutilmoqda |

## Topshiriq va qismlar

| Qism | Topshiriq | Fayllar | Sarlavha | Turi |
|---|---|---|---|---|
| 1 | Topshiriq 1 | `1_kfold_cv.html` | Augmentatsiyasiz 5-Fold bilan samaradorlikni o'lchash | Izohli · nazorat savollari 4 |
| 2 | Topshiriq 2 | `2_conditional_accuracy.html` | Faqat da'vo qiluvchilar va faqat da'vosizlarni to'g'ri topish ulushi | Izohli · nazorat savollari 3 |
| 3 | Topshiriq 3 | `3_problems_fixes.html` | Bu raqamni samaradorlik deb atasak, nima bo'ladi | Usulli · nazorat savollari 4 |
| 4 | Topshiriq 4 | `4_html_deploy.html` | Bu modelni HTML'ga aynan joylasa bo'ladimi | Xulosaviy · nazorat savollari 3 · ko'rsatma |
| 5 | Topshiriq 5 | `5_similar_cases.html` | Kam uchraydigan hodisalar hamma joyda bor | Xulosaviy · nazorat savollari 3 · ko'rsatma |

Bosh sahifa `index.html` · o'qituvchi uchun javoblar `answers.html` (#a1 … #a5)

## Barcha topshiriqlar uchun umumiy cheklovlar (har bir qism ularga rioya qiladi)

- Ma'lumotni ko'paytirish taqiqlanadi (SMOTE · ADASYN · oversampling · sintez · nusxalash). Nomutanosiblik faqat `class_weight='balanced'` va chegara orqali hal qilinadi
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, har bir fold uchun 5 ball + o'rtacha ± standart og'ish
- Oldindan ishlov faqat Pipeline ichida o'quv foldiga fit qilinadi, chegara faqat o'quv ma'lumotidagi kross-validatsiya ehtimolliklari bilan tanlanadi
- Faqat Accuracy bilan hisobot berish taqiqlanadi

## Papka

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## Maʼlumot

- Asl manba: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- Ushbu repozitoriydagi `data/travel_insurance.csv` yuqoridagi fayl bilan **mazmuni bir xil nusxa** (MD5 97b63f816e280e59165695868b734afd, fayl nomidagi boʻshliqlar pastki chiziqqa almashtirilgan). 63 326 qator × 11 ustun, daʼvolar 927 ta (1,46%).
- Kod (`common.load_raw`) avval ombordagi faylni, so'ng ombor manzilini, keyin asl manba manzilini o'qiydi.
- Soxta ma'lumot yaratilmaydi va ma'lumot ko'paytirilmaydi. Tozalash qoidasi (qator o'chirilmaydi) insurtech_01 ning 2-qismidagi bilan bir xil.

## Ogohlantirish

Bu o'quv misoli, sug'urta olish, sug'urta to'lovi yoki kompensatsiya bo'yicha maslahat emas. Haqiqiy sug'urta ko'rib chiqish va sug'urta tarifini hisoblash nazorat qoidalari va aktuar mezonlariga amal qiladi. Ma'lum guruhga nisbatan noqulay xususiyatlar (masalan, jins yoki yosh) ishlatish taqiqlanishi yoki cheklanishi mumkin.

---

<a id="en"></a>

**[Korean](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (translation planned)

---
<a id="ko"></a>
# AI (Artificial Intelligence) x Business #1 InsurTech_02_Classification_Model_Hands-on

An interactive tutorial that walks through five problems from a machine learning assignment, "Predicting Travel Insurance Claims," one problem per episode. On data with an extreme imbalance of 1.46% claims, it measures performance with 5-fold cross-validation without data augmentation, defines accuracy among claimants alone, fixes the pitfalls of calling that number the performance, exports the model as a single HTML file with no server, and compares it with the same problem in other industries. Previous series: [Insurtech_01 Classification Model](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- Text: Text · Ahn Sangsun (CEO, M-Robo Inc.)
- License: CC BY-NC 4.0 (text, code, figures). Data follows the terms of the original source.
- Public URL: https://adminmrobo.github.io/ai-biz-insurtech-02/ (the repository name was chosen by the author)

## Language

| Language | Folder | Status |
|---|---|---|
| 한국어 | `/` | Original |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Translation planned |

## Assignment problems and episodes

| Episode | Assignment | Files | Title | Type |
|---|---|---|---|---|
| 1 | Item 1 | `1_kfold_cv.html` | Measuring performance with 5-Fold, without augmentation | Explanatory · 4 check questions |
| 2 | Item 2 | `2_conditional_accuracy.html` | Accuracy among those who claimed and those who did not | Explanatory · 3 check questions |
| 3 | Item 3 | `3_problems_fixes.html` | What happens when that number is called the performance | Method · 4 check questions |
| 4 | Item 4 | `4_html_deploy.html` | Can that model just be put into HTML as is? | Summary · 3 check questions · guidelines |
| 5 | Item 5 | `5_similar_cases.html` | Rare events are everywhere | Summary · 3 check questions · guidelines |

Start page `index.html` · Answers for educators `answers.html` (#a1 … #a5)

## Common constraints for the assignment (every episode follows them)

- No data augmentation (SMOTE · ADASYN · oversampling · synthesis · duplication). Imbalance is handled only with `class_weight='balanced'` and thresholds
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, 5 per-fold scores + mean ± standard deviation
- Preprocessing is fit only on the training folds inside a Pipeline; thresholds come only from cross-validated probabilities on the training data
- Never report accuracy alone

## Folder

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## Data

- Original source: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- The `data/travel_insurance.csv` in this repository is a **copy with the same contents** as the file above (MD5 97b63f816e280e59165695868b734afd; only the spaces in the file name were replaced with underscores). 63,326 rows × 11 columns, 927 claims (1.46%).
- The code (`common.load_raw`) reads in this order: the file in the repository → the repository URL → the original source URL.
- No synthetic data generation or data augmentation. The cleaning rules (no rows deleted) are the same as Insurtech_01 Episode 2.

## Caution

This is an educational example and not advice on buying insurance, insurance premiums, or claims payments. Real insurance underwriting and premium calculation follow regulatory rules and actuarial standards. Using traits that disadvantage specific groups (e.g., gender or age) may be prohibited or restricted.

---

<a id="zh"></a>

**[Koreyscha](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (tarjima kutilmoqda)

---
<a id="ko"></a>
# AI（人工智能）x 商业 #1 保险科技_02_分类模型_实战

An interactive tutorial that walks through five problems of the machine-learning assignment “Predicting Travel Insurance Claims”, one problem per episode. On data with an extreme imbalance of 1.46% claims, it measures performance with 5-Fold cross-validation without data augmentation, defines accuracy for claimants alone, fixes the pitfalls of calling that number performance, exports the model as a single HTML file with no server, and compares the same problem in other industries. Previous series: [Insurtech_01 Classification Model](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- Text: Text · Ahn Sangsun (CEO, M-Robo Co., Ltd.)
- License: CC BY-NC 4.0 (text, code, figures). Data follows the terms of the original source.
- Public address: https://adminmrobo.github.io/ai-biz-insurtech-02/ (the repository name is chosen by the author)

## Language

| Language | Folder | Status |
|---|---|---|
| 한국어 | `/` | Original |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Translation planned |

## Assignment items and episodes

| Episode | Assignment | 文件 | Title | Type |
|---|---|---|---|---|
| 1 | Item 1 | `1_kfold_cv.html` | Measuring performance with 5-Fold and no augmentation | Explanation · 4 check questions |
| 2 | Item 2 | `2_conditional_accuracy.html` | 只在理赔者、只在未理赔者中猜对的比例 | Explanation · 3 check questions |
| 3 | Item 3 | `3_problems_fixes.html` | 把那个数字当成性能会发生什么 | Method · 4 check questions |
| 4 | Item 4 | `4_html_deploy.html` | 把模型放进 HTML，真的可以吗 | Summary · 3 check questions · guidelines |
| 5 | Item 5 | `5_similar_cases.html` | 稀有事件无处不在 | Summary · 3 check questions · guidelines |

Home page `index.html` · answers for educators `answers.html` (#a1 … #a5)

## Common constraints of the assignment (every episode follows them)

- No data augmentation (SMOTE · ADASYN · oversampling · synthesis · duplication). Imbalance is handled only with `class_weight='balanced'` and the threshold
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, five per-fold scores + mean ± standard deviation
- Preprocessing is fit only on the training folds inside a Pipeline; the threshold comes only from cross-validated probabilities on the training data
- Do not report Accuracy alone

## Folder

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## 数据

- Original source: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- 本仓库的 `data/travel_insurance.csv` 是与上述文件**内容相同的副本**（MD5 97b63f816e280e59165695868b734afd，仅将文件名中的空格改为下划线）。63,326行 × 11列，理赔927笔（1.46%）。
- The code (`common.load_raw`) reads in this order: file inside the repository → repository URL → original source URL.
- No synthetic data generation or data augmentation is performed. The cleaning rules (no rows deleted) are the same as in Insurtech_01 Episode 2.

## Caution

This is an educational example and is not advice on insurance enrollment, premiums, or compensation. Real insurance underwriting and premium calculation follow regulatory rules and actuarial standards. Use of characteristics that disadvantage particular groups (e.g., sex or age) may be prohibited or restricted.

---

<a id="ja"></a>

**[Koreyscha](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (tarjima kutilmoqda)

---
<a id="ko"></a>
# AI(人工知能) x ビジネス #1 インシュアテック_02_分類モデル_実践

機械学習の課題「旅行者の保険金請求（Claim）予測」の5つの問題を、1編に1問ずつ追って解くインタラクティブなチュートリアルです。請求率1.46%という極端に偏ったデータで、データ拡張なしに 5-Fold 交差検証で性能を測り、請求者だけの正解率を定義し、その数字を性能と呼ぶときの落とし穴を直し、モデルをサーバーなしの HTML 1つに書き出し、別の業界の同じ問題と比べます。前シリーズ：[インシュアテック_01 分類モデル](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- 執筆：Ahn Sangsun（株式会社M-Robo 代表）
- ライセンス：CC BY-NC 4.0（文章・コード・図）。データは元の出典の条件に従います。
- 公開アドレス：https://adminmrobo.github.io/ai-biz-insurtech-02/（リポジトリ名は作者が決めたもの）

## 言語

| 言語 | フォルダ | 状態 |
|---|---|---|
| 한국어 | `/` | 原文 |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | 翻訳予定 |

## 課題の問題と編

| 編 | 課題 | ファイル | タイトル | タイプ |
|---|---|---|---|---|
| 1 | 問題 1 | `1_kfold_cv.html` | データ拡張なしで5-Foldにより性能を測り直す | 解説型・確認問題 4 |
| 2 | 問題 2 | `2_conditional_accuracy.html` | 請求者のみ、未請求者のみを正しく当てた割合 | 解説型・確認問題 3 |
| 3 | 問題 3 | `3_problems_fixes.html` | その数字を性能と呼ぶと起きること | 方法型・確認問題 4 |
| 4 | 問題 4 | `4_html_deploy.html` | そのモデル、HTMLにそのまま入れてもいい？ | 整理型・確認問題 3・ガイドライン |
| 5 | 問題 5 | `5_similar_cases.html` | 希少事象はどこにでもある | 整理型・確認問題 3・ガイドライン |

最初の画面 `index.html` ・教育者用の正解 `answers.html`（#a1 … #a5）

## 課題の共通の制約（すべての編が守る）

- データ拡張の禁止（SMOTE・ADASYN・オーバーサンプリング・合成・複製）。不均衡は `class_weight='balanced'` と閾値だけで扱う
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`、fold ごとのスコア5つ＋平均 ± 標準偏差
- 前処理は Pipeline の中で学習 fold だけに fit、閾値は学習データの交差検証確率だけで決める
- Accuracy 単独での報告は禁止

## フォルダ

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## データ

- 元の出典：https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- このリポジトリの `data/travel_insurance.csv` は上のファイルと**内容が同じコピー**です（MD5 97b63f816e280e59165695868b734afd、ファイル名の空白のみアンダースコアに）。63,326行 × 11列、請求927件（1.46%）。
- コード（`common.load_raw`）は、リポジトリ内のファイル → リポジトリのアドレス → 元の出典のアドレス の順に読みます。
- 仮想データの作成やデータ拡張は行いません。整理のルール（行の削除なし）はインシュアテック_01 の2編と同じです。

## 注意

教育用の例であり、保険加入・保険料・補償についての助言ではありません。実際の保険審査と保険料の算定は、監督規定と数理の基準に従います。特定の集団に不利になる特性（例：性別・年齢）の利用は、禁止または制限される場合があります。

---

<a id="uz"></a>

**[Koreyscha](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (tarjima kutilmoqda)

---
<a id="ko"></a>
# AI(sun'iy intellekt) x biznes #1 insurtech_02_tasnif_modeli_amaliyot

«Sayohatchi sug'urtasi to'lovi da'vosini (Claim) bashorat qilish» mashg'ulotining besh topshirig'ini har bir qismda bittadan bajarib boruvchi interaktiv qo'llanma. 1.46% da'vo bilan juda nomutanosib ma'lumotda, ma'lumot ko'paytirmasdan 5-Fold kross-validatsiya bilan samaradorlikni o'lchaymiz, faqat da'vo qiluvchilardagi aniqlikni aniqlaymiz, shu raqamni samaradorlik deb atashdagi xatoni tuzatamiz, modelni serversiz bitta HTML ga eksport qilamiz va boshqa sohadagi shu muammo bilan solishtiramiz. Oldingi seriya: [insurtech_01 tasnif modeli](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- Matn: matn · An Sangsun (M-Robo kompaniyasi rahbari)
- Litsenziya: CC BY-NC 4.0 (matn · kod · rasmlar). Ma'lumot asl manbaning shartlariga bo'ysunadi.
- Ochiq manzil: https://adminmrobo.github.io/ai-biz-insurtech-02/ (ombor nomini muallif belgilaydi)

## Til

| Til | Papka | Holat |
|---|---|---|
| 한국어 | `/` | Asl |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Tarjima kutilmoqda |

## Topshiriq va qismlar

| Qism | Topshiriq | Fayllar | Sarlavha | Turi |
|---|---|---|---|---|
| 1 | Topshiriq 1 | `1_kfold_cv.html` | Augmentatsiyasiz 5-Fold bilan samaradorlikni o'lchash | Izohli · nazorat savollari 4 |
| 2 | Topshiriq 2 | `2_conditional_accuracy.html` | Faqat da'vo qiluvchilar va faqat da'vosizlarni to'g'ri topish ulushi | Izohli · nazorat savollari 3 |
| 3 | Topshiriq 3 | `3_problems_fixes.html` | Bu raqamni samaradorlik deb atasak, nima bo'ladi | Usulli · nazorat savollari 4 |
| 4 | Topshiriq 4 | `4_html_deploy.html` | Bu modelni HTML'ga aynan joylasa bo'ladimi | Xulosaviy · nazorat savollari 3 · ko'rsatma |
| 5 | Topshiriq 5 | `5_similar_cases.html` | Kam uchraydigan hodisalar hamma joyda bor | Xulosaviy · nazorat savollari 3 · ko'rsatma |

Bosh sahifa `index.html` · o'qituvchi uchun javoblar `answers.html` (#a1 … #a5)

## Barcha topshiriqlar uchun umumiy cheklovlar (har bir qism ularga rioya qiladi)

- Ma'lumotni ko'paytirish taqiqlanadi (SMOTE · ADASYN · oversampling · sintez · nusxalash). Nomutanosiblik faqat `class_weight='balanced'` va chegara orqali hal qilinadi
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, har bir fold uchun 5 ball + o'rtacha ± standart og'ish
- Oldindan ishlov faqat Pipeline ichida o'quv foldiga fit qilinadi, chegara faqat o'quv ma'lumotidagi kross-validatsiya ehtimolliklari bilan tanlanadi
- Faqat Accuracy bilan hisobot berish taqiqlanadi

## Papka

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## Maʼlumot

- Asl manba: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- Ushbu repozitoriydagi `data/travel_insurance.csv` yuqoridagi fayl bilan **mazmuni bir xil nusxa** (MD5 97b63f816e280e59165695868b734afd, fayl nomidagi boʻshliqlar pastki chiziqqa almashtirilgan). 63 326 qator × 11 ustun, daʼvolar 927 ta (1,46%).
- Kod (`common.load_raw`) avval ombordagi faylni, so'ng ombor manzilini, keyin asl manba manzilini o'qiydi.
- Soxta ma'lumot yaratilmaydi va ma'lumot ko'paytirilmaydi. Tozalash qoidasi (qator o'chirilmaydi) insurtech_01 ning 2-qismidagi bilan bir xil.

## Ogohlantirish

Bu o'quv misoli, sug'urta olish, sug'urta to'lovi yoki kompensatsiya bo'yicha maslahat emas. Haqiqiy sug'urta ko'rib chiqish va sug'urta tarifini hisoblash nazorat qoidalari va aktuar mezonlariga amal qiladi. Ma'lum guruhga nisbatan noqulay xususiyatlar (masalan, jins yoki yosh) ishlatish taqiqlanishi yoki cheklanishi mumkin.

---

<a id="ru"></a>

**[Koreyscha](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (tarjima kutilmoqda)

---
<a id="ko"></a>
# AI(искусственный интеллект) x бизнес #1 Insurtech_02_классификация_практика

Интерактивный учебник, в котором пять вопросов задания «Прогноз подачи иска по страхованию путешественников» разбираются по одному в каждой серии. На данных с крайне неравномерным распределением (иски 1,46%) без аугментации измеряем качество с помощью 5-Fold кросс-валидации, определяем точность только для заявителей, исправляем ошибку при выдаче этого числа за качество модели, экспортируем модель в один HTML без сервера и сравниваем с той же задачей в других отраслях. Предыдущая серия: [Insurtech_01 классификация](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- Текст: Ан Сансун (генеральный директор M-Robo)
- Лицензия: CC BY-NC 4.0 (текст, код, иллюстрации). Данные соответствуют условиям исходного источника.
- Публичный адрес: https://adminmrobo.github.io/ai-biz-insurtech-02/ (имя репозитория выбрано автором)

## Язык

| Язык | Папка | Статус |
|---|---|---|
| 한국어 | `/` | Оригинал |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Перевод ожидается |

## Задания и серии

| Серия | Задание | Файлы | Название | Тип |
|---|---|---|---|---|
| 1 | Задача 1 | `1_kfold_cv.html` | Оценка качества через 5-Fold без аугментации | Разбор · контрольных вопросов 4 |
| 2 | Задача 2 | `2_conditional_accuracy.html` | Доля верных прогнозов только для заявителей и только для незаявителей | Разбор · контрольных вопросов 3 |
| 3 | Задача 3 | `3_problems_fixes.html` | Что будет, если назвать это число качеством | Метод · контрольных вопросов 4 |
| 4 | Задача 4 | `4_html_deploy.html` | Можно ли просто вставить эту модель в HTML | Итоги · контрольных вопросов 3 · руководство |
| 5 | Задача 5 | `5_similar_cases.html` | Редкие события встречаются повсюду | Итоги · контрольных вопросов 3 · руководство |

Стартовая страница `index.html` · ответы для преподавателя `answers.html` (#a1 … #a5)

## Общие ограничения задания (соблюдаются во всех сериях)

- Запрет на аугментацию данных (SMOTE · ADASYN · оверсэмплинг · синтез · дублирование). Дисбаланс — только через `class_weight='balanced'` и порог
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, 5 оценок по fold + среднее ± стандартное отклонение
- Предобработка — только внутри Pipeline и только на обучающих fold; порог — только по вероятностям кросс-валидации на обучающих данных
- Точность (Accuracy) в одиночку не отчитываем

## Папка

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## данные

- Исходный источник: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- `data/travel_insurance.csv` в этом репозитории — **копия с тем же содержимым**, что и файл выше (MD5 97b63f816e280e59165695868b734afd, пробелы в имени файла заменены подчёркиванием). 63 326 строк × 11 столбцов, заявления 927 (1,46%).
- Код (`common.load_raw`) читает файл в таком порядке: файл в репозитории → адрес репозитория → адрес исходного источника.
- Искусственные данные не создаём и аугментацию не применяем. Правило очистки (удаление строк не выполняется) такое же, как в Insurtech_01 серии 2.

## Внимание

Это учебный пример, не совет по оформлению страховки, тарифам или выплатам. Реальная страховая оценка и расчёт тарифов ведутся по нормативам надзора и актуарным стандартам. Использование признаков, невыгодных для отдельных групп (например, пола или возраста), может быть запрещено или ограничено.

---

<a id="vi"></a>

**[Tiếng Hàn](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (sẽ dịch)

---
<a id="ko"></a>
# AI (Trí tuệ nhân tạo) x Kinh doanh #1 Insurtech_02_Mô hình phân loại_thực hành

Đây là hướng dẫn tương tác để giải từng câu trong năm câu hỏi của bài tập học máy “Dự đoán yêu cầu bồi thường (Claim) bảo hiểm du lịch”, mỗi tập một câu. Trên dữ liệu mất cân bằng cực độ với 1,46% yêu cầu bồi thường, không tăng cường dữ liệu, đo hiệu năng bằng kiểm định chéo 5-Fold, định nghĩa độ chính xác chỉ dành cho người yêu cầu bồi thường, sửa cái bẫy khi gọi con số đó là hiệu năng, xuất mô hình thành một tệp HTML không cần máy chủ, và so sánh với bài toán tương tự ở ngành khác. Series trước: [Insurtech_01 Bài toán phân loại](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- Bài viết: Bài viết · Ahn Sangsun (Giám đốc điều hành M-Robo)
- Giấy phép: CC BY-NC 4.0 (bài viết, mã nguồn, hình minh họa). Dữ liệu tuân theo điều kiện của nguồn gốc.
- Địa chỉ công khai: https://adminmrobo.github.io/ai-biz-insurtech-02/ (tên kho do tác giả quyết định)

## Ngôn ngữ

| Ngôn ngữ | Thư mục | Trạng thái |
|---|---|---|
| 한국어 | `/` | Bản gốc |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Dự kiến dịch |

## Câu hỏi và phần của bài tập

| Tập | Bài tập | Tệp | Tiêu đề | Loại |
|---|---|---|---|---|
| 1 | Câu 1 | `1_kfold_cv.html` | Đo lại hiệu năng bằng 5-Fold không tăng cường dữ liệu | Dạng giải thích · 4 câu kiểm tra |
| 2 | Câu 2 | `2_conditional_accuracy.html` | Tỷ lệ đúng chỉ với người yêu cầu và chỉ với người không yêu cầu | Dạng giải thích · 3 câu kiểm tra |
| 3 | Câu 3 | `3_problems_fixes.html` | Chuyện gì xảy ra khi gọi con số đó là hiệu năng | Dạng phương pháp · 4 câu kiểm tra |
| 4 | Câu 4 | `4_html_deploy.html` | Mô hình đó nhét vào HTML có được không | Dạng tổng kết · 3 câu kiểm tra · hướng dẫn |
| 5 | Câu 5 | `5_similar_cases.html` | Sự kiện hiếm có ở khắp nơi | Dạng tổng kết · 3 câu kiểm tra · hướng dẫn |

Trang đầu `index.html` · đáp án cho người dạy `answers.html` (#a1 … #a5)

## Ràng buộc chung của bài tập (mọi tập đều tuân thủ)

- Cấm tăng cường dữ liệu (SMOTE · ADASYN · oversampling · tổng hợp · nhân bản). Chỉ xử lý mất cân bằng bằng `class_weight='balanced'` và ngưỡng
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, 5 điểm theo fold + trung bình ± độ lệch chuẩn
- Tiền xử lý chỉ fit trên fold học bên trong Pipeline, ngưỡng chỉ lấy từ xác suất kiểm định chéo trên dữ liệu học
- Cấm báo cáo chỉ bằng Accuracy

## Thư mục

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## Dữ liệu

- Nguồn gốc: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- `data/travel_insurance.csv` trong kho này là **bản sao có nội dung giống** tệp trên (MD5 97b63f816e280e59165695868b734afd, chỉ đổi khoảng trắng trong tên tệp thành gạch dưới). 63.326 dòng × 11 cột, 927 yêu cầu bồi thường (1,46%).
- Mã (`common.load_raw`) đọc theo thứ tự: tệp trong kho → địa chỉ kho → địa chỉ nguồn gốc.
- Không tạo dữ liệu giả hay tăng cường dữ liệu. Quy tắc làm sạch (không xóa dòng nào) giống phần 2 của Insurtech_01.

## Lưu ý

Đây là ví dụ phục vụ giáo dục, không phải tư vấn về mua bảo hiểm, phí bảo hiểm hay bồi thường. Thẩm định bảo hiểm và tính phí thực tế tuân theo quy định giám sát và tiêu chuẩn tính toán bảo hiểm. Việc sử dụng các đặc điểm gây bất lợi cho một nhóm nhất định (ví dụ: giới tính, tuổi) có thể bị cấm hoặc hạn chế.

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko)** · English · 中文 · 日本語 · O'zbekcha · **Русский**

---
<a id="ko"></a>
# AI(искусственный интеллект) x бизнес #1 Insurtech_02_классификация_практика

Интерактивный учебник, в котором пять вопросов задания «Прогноз подачи иска по страхованию путешественников» разбираются по одному в каждой серии. На данных с крайне неравномерным распределением (иски 1,46%) без аугментации измеряем качество с помощью 5-Fold кросс-валидации, определяем точность только для заявителей, исправляем ошибку при выдаче этого числа за качество модели, экспортируем модель в один HTML без сервера и сравниваем с той же задачей в других отраслях. Предыдущая серия: [Insurtech_01 классификация](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- Текст: Ан Сансун (генеральный директор M-Robo)
- Лицензия: CC BY-NC 4.0 (текст, код, иллюстрации). Данные соответствуют условиям исходного источника.
- Публичный адрес: https://adminmrobo.github.io/ai-biz-insurtech-02/ (имя репозитория выбрано автором)

## Язык

| Язык | Папка | Статус |
|---|---|---|
| 한국어 | `/` | Оригинал |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Перевод ожидается |

## Задания и серии

| Серия | Задание | Файлы | Название | Тип |
|---|---|---|---|---|
| 1 | Задача 1 | `1_kfold_cv.html` | Оценка качества через 5-Fold без аугментации | Разбор · контрольных вопросов 4 |
| 2 | Задача 2 | `2_conditional_accuracy.html` | Доля верных прогнозов только для заявителей и только для незаявителей | Разбор · контрольных вопросов 3 |
| 3 | Задача 3 | `3_problems_fixes.html` | Что будет, если назвать это число качеством | Метод · контрольных вопросов 4 |
| 4 | Задача 4 | `4_html_deploy.html` | Можно ли просто вставить эту модель в HTML | Итоги · контрольных вопросов 3 · руководство |
| 5 | Задача 5 | `5_similar_cases.html` | Редкие события встречаются повсюду | Итоги · контрольных вопросов 3 · руководство |

Стартовая страница `index.html` · ответы для преподавателя `answers.html` (#a1 … #a5)

## Общие ограничения задания (соблюдаются во всех сериях)

- Запрет на аугментацию данных (SMOTE · ADASYN · оверсэмплинг · синтез · дублирование). Дисбаланс — только через `class_weight='balanced'` и порог
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, 5 оценок по fold + среднее ± стандартное отклонение
- Предобработка — только внутри Pipeline и только на обучающих fold; порог — только по вероятностям кросс-валидации на обучающих данных
- Точность (Accuracy) в одиночку не отчитываем

## Папка

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## данные

- Исходный источник: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- `data/travel_insurance.csv` в этом репозитории — **копия с тем же содержимым**, что и файл выше (MD5 97b63f816e280e59165695868b734afd, пробелы в имени файла заменены подчёркиванием). 63 326 строк × 11 столбцов, заявления 927 (1,46%).
- Код (`common.load_raw`) читает файл в таком порядке: файл в репозитории → адрес репозитория → адрес исходного источника.
- Искусственные данные не создаём и аугментацию не применяем. Правило очистки (удаление строк не выполняется) такое же, как в Insurtech_01 серии 2.

## Внимание

Это учебный пример, не совет по оформлению страховки, тарифам или выплатам. Реальная страховая оценка и расчёт тарифов ведутся по нормативам надзора и актуарным стандартам. Использование признаков, невыгодных для отдельных групп (например, пола или возраста), может быть запрещено или ограничено.

---

<a id="en"></a>

**[Korean](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (translation planned)

---
<a id="ko"></a>
# AI (Artificial Intelligence) x Business #1 InsurTech_02_Classification_Model_Hands-on

An interactive tutorial that walks through five problems from a machine learning assignment, "Predicting Travel Insurance Claims," one problem per episode. On data with an extreme imbalance of 1.46% claims, it measures performance with 5-fold cross-validation without data augmentation, defines accuracy among claimants alone, fixes the pitfalls of calling that number the performance, exports the model as a single HTML file with no server, and compares it with the same problem in other industries. Previous series: [Insurtech_01 Classification Model](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- Text: Text · Ahn Sangsun (CEO, M-Robo Inc.)
- License: CC BY-NC 4.0 (text, code, figures). Data follows the terms of the original source.
- Public URL: https://adminmrobo.github.io/ai-biz-insurtech-02/ (the repository name was chosen by the author)

## Language

| Language | Folder | Status |
|---|---|---|
| 한국어 | `/` | Original |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Translation planned |

## Assignment problems and episodes

| Episode | Assignment | Files | Title | Type |
|---|---|---|---|---|
| 1 | Item 1 | `1_kfold_cv.html` | Measuring performance with 5-Fold, without augmentation | Explanatory · 4 check questions |
| 2 | Item 2 | `2_conditional_accuracy.html` | Accuracy among those who claimed and those who did not | Explanatory · 3 check questions |
| 3 | Item 3 | `3_problems_fixes.html` | What happens when that number is called the performance | Method · 4 check questions |
| 4 | Item 4 | `4_html_deploy.html` | Can that model just be put into HTML as is? | Summary · 3 check questions · guidelines |
| 5 | Item 5 | `5_similar_cases.html` | Rare events are everywhere | Summary · 3 check questions · guidelines |

Start page `index.html` · Answers for educators `answers.html` (#a1 … #a5)

## Common constraints for the assignment (every episode follows them)

- No data augmentation (SMOTE · ADASYN · oversampling · synthesis · duplication). Imbalance is handled only with `class_weight='balanced'` and thresholds
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, 5 per-fold scores + mean ± standard deviation
- Preprocessing is fit only on the training folds inside a Pipeline; thresholds come only from cross-validated probabilities on the training data
- Never report accuracy alone

## Folder

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## Data

- Original source: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- The `data/travel_insurance.csv` in this repository is a **copy with the same contents** as the file above (MD5 97b63f816e280e59165695868b734afd; only the spaces in the file name were replaced with underscores). 63,326 rows × 11 columns, 927 claims (1.46%).
- The code (`common.load_raw`) reads in this order: the file in the repository → the repository URL → the original source URL.
- No synthetic data generation or data augmentation. The cleaning rules (no rows deleted) are the same as Insurtech_01 Episode 2.

## Caution

This is an educational example and not advice on buying insurance, insurance premiums, or claims payments. Real insurance underwriting and premium calculation follow regulatory rules and actuarial standards. Using traits that disadvantage specific groups (e.g., gender or age) may be prohibited or restricted.

---

<a id="zh"></a>

**[한국어](#ko)** · English · 中文 · 日本語 · O'zbekcha · **Русский**

---
<a id="ko"></a>
# AI（人工智能）x 商业 #1 保险科技_02_分类模型_实战

An interactive tutorial that walks through five problems of the machine-learning assignment “Predicting Travel Insurance Claims”, one problem per episode. On data with an extreme imbalance of 1.46% claims, it measures performance with 5-Fold cross-validation without data augmentation, defines accuracy for claimants alone, fixes the pitfalls of calling that number performance, exports the model as a single HTML file with no server, and compares the same problem in other industries. Previous series: [Insurtech_01 Classification Model](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- Text: Text · Ahn Sangsun (CEO, M-Robo Co., Ltd.)
- License: CC BY-NC 4.0 (text, code, figures). Data follows the terms of the original source.
- Public address: https://adminmrobo.github.io/ai-biz-insurtech-02/ (the repository name is chosen by the author)

## Language

| Language | Folder | Status |
|---|---|---|
| 한국어 | `/` | Original |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Translation planned |

## Assignment items and episodes

| Episode | Assignment | 文件 | Title | Type |
|---|---|---|---|---|
| 1 | Item 1 | `1_kfold_cv.html` | Measuring performance with 5-Fold and no augmentation | Explanation · 4 check questions |
| 2 | Item 2 | `2_conditional_accuracy.html` | 只在理赔者、只在未理赔者中猜对的比例 | Explanation · 3 check questions |
| 3 | Item 3 | `3_problems_fixes.html` | 把那个数字当成性能会发生什么 | Method · 4 check questions |
| 4 | Item 4 | `4_html_deploy.html` | 把模型放进 HTML，真的可以吗 | Summary · 3 check questions · guidelines |
| 5 | Item 5 | `5_similar_cases.html` | 稀有事件无处不在 | Summary · 3 check questions · guidelines |

Home page `index.html` · answers for educators `answers.html` (#a1 … #a5)

## Common constraints of the assignment (every episode follows them)

- No data augmentation (SMOTE · ADASYN · oversampling · synthesis · duplication). Imbalance is handled only with `class_weight='balanced'` and the threshold
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, five per-fold scores + mean ± standard deviation
- Preprocessing is fit only on the training folds inside a Pipeline; the threshold comes only from cross-validated probabilities on the training data
- Do not report Accuracy alone

## Folder

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## 数据

- Original source: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- 本仓库的 `data/travel_insurance.csv` 是与上述文件**内容相同的副本**（MD5 97b63f816e280e59165695868b734afd，仅将文件名中的空格改为下划线）。63,326行 × 11列，理赔927笔（1.46%）。
- The code (`common.load_raw`) reads in this order: file inside the repository → repository URL → original source URL.
- No synthetic data generation or data augmentation is performed. The cleaning rules (no rows deleted) are the same as in Insurtech_01 Episode 2.

## Caution

This is an educational example and is not advice on insurance enrollment, premiums, or compensation. Real insurance underwriting and premium calculation follow regulatory rules and actuarial standards. Use of characteristics that disadvantage particular groups (e.g., sex or age) may be prohibited or restricted.

---

<a id="ja"></a>

**[한국어](#ko)** · English · 中文 · 日本語 · O'zbekcha · **Русский**

---
<a id="ko"></a>
# AI(人工知能) x ビジネス #1 インシュアテック_02_分類モデル_実践

機械学習の課題「旅行者の保険金請求（Claim）予測」の5つの問題を、1編に1問ずつ追って解くインタラクティブなチュートリアルです。請求率1.46%という極端に偏ったデータで、データ拡張なしに 5-Fold 交差検証で性能を測り、請求者だけの正解率を定義し、その数字を性能と呼ぶときの落とし穴を直し、モデルをサーバーなしの HTML 1つに書き出し、別の業界の同じ問題と比べます。前シリーズ：[インシュアテック_01 分類モデル](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- 執筆：Ahn Sangsun（株式会社M-Robo 代表）
- ライセンス：CC BY-NC 4.0（文章・コード・図）。データは元の出典の条件に従います。
- 公開アドレス：https://adminmrobo.github.io/ai-biz-insurtech-02/（リポジトリ名は作者が決めたもの）

## 言語

| 言語 | フォルダ | 状態 |
|---|---|---|
| 한국어 | `/` | 原文 |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | 翻訳予定 |

## 課題の問題と編

| 編 | 課題 | ファイル | タイトル | タイプ |
|---|---|---|---|---|
| 1 | 問題 1 | `1_kfold_cv.html` | データ拡張なしで5-Foldにより性能を測り直す | 解説型・確認問題 4 |
| 2 | 問題 2 | `2_conditional_accuracy.html` | 請求者のみ、未請求者のみを正しく当てた割合 | 解説型・確認問題 3 |
| 3 | 問題 3 | `3_problems_fixes.html` | その数字を性能と呼ぶと起きること | 方法型・確認問題 4 |
| 4 | 問題 4 | `4_html_deploy.html` | そのモデル、HTMLにそのまま入れてもいい？ | 整理型・確認問題 3・ガイドライン |
| 5 | 問題 5 | `5_similar_cases.html` | 希少事象はどこにでもある | 整理型・確認問題 3・ガイドライン |

最初の画面 `index.html` ・教育者用の正解 `answers.html`（#a1 … #a5）

## 課題の共通の制約（すべての編が守る）

- データ拡張の禁止（SMOTE・ADASYN・オーバーサンプリング・合成・複製）。不均衡は `class_weight='balanced'` と閾値だけで扱う
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`、fold ごとのスコア5つ＋平均 ± 標準偏差
- 前処理は Pipeline の中で学習 fold だけに fit、閾値は学習データの交差検証確率だけで決める
- Accuracy 単独での報告は禁止

## フォルダ

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## データ

- 元の出典：https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- このリポジトリの `data/travel_insurance.csv` は上のファイルと**内容が同じコピー**です（MD5 97b63f816e280e59165695868b734afd、ファイル名の空白のみアンダースコアに）。63,326行 × 11列、請求927件（1.46%）。
- コード（`common.load_raw`）は、リポジトリ内のファイル → リポジトリのアドレス → 元の出典のアドレス の順に読みます。
- 仮想データの作成やデータ拡張は行いません。整理のルール（行の削除なし）はインシュアテック_01 の2編と同じです。

## 注意

教育用の例であり、保険加入・保険料・補償についての助言ではありません。実際の保険審査と保険料の算定は、監督規定と数理の基準に従います。特定の集団に不利になる特性（例：性別・年齢）の利用は、禁止または制限される場合があります。

---

<a id="uz"></a>

**[Koreyscha](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (tarjima kutilmoqda)

---
<a id="ko"></a>
# AI(sun'iy intellekt) x biznes #1 insurtech_02_tasnif_modeli_amaliyot

«Sayohatchi sug'urtasi to'lovi da'vosini (Claim) bashorat qilish» mashg'ulotining besh topshirig'ini har bir qismda bittadan bajarib boruvchi interaktiv qo'llanma. 1.46% da'vo bilan juda nomutanosib ma'lumotda, ma'lumot ko'paytirmasdan 5-Fold kross-validatsiya bilan samaradorlikni o'lchaymiz, faqat da'vo qiluvchilardagi aniqlikni aniqlaymiz, shu raqamni samaradorlik deb atashdagi xatoni tuzatamiz, modelni serversiz bitta HTML ga eksport qilamiz va boshqa sohadagi shu muammo bilan solishtiramiz. Oldingi seriya: [insurtech_01 tasnif modeli](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- Matn: matn · An Sangsun (M-Robo kompaniyasi rahbari)
- Litsenziya: CC BY-NC 4.0 (matn · kod · rasmlar). Ma'lumot asl manbaning shartlariga bo'ysunadi.
- Ochiq manzil: https://adminmrobo.github.io/ai-biz-insurtech-02/ (ombor nomini muallif belgilaydi)

## Til

| Til | Papka | Holat |
|---|---|---|
| 한국어 | `/` | Asl |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Tarjima kutilmoqda |

## Topshiriq va qismlar

| Qism | Topshiriq | Fayllar | Sarlavha | Turi |
|---|---|---|---|---|
| 1 | Topshiriq 1 | `1_kfold_cv.html` | Augmentatsiyasiz 5-Fold bilan samaradorlikni o'lchash | Izohli · nazorat savollari 4 |
| 2 | Topshiriq 2 | `2_conditional_accuracy.html` | Faqat da'vo qiluvchilar va faqat da'vosizlarni to'g'ri topish ulushi | Izohli · nazorat savollari 3 |
| 3 | Topshiriq 3 | `3_problems_fixes.html` | Bu raqamni samaradorlik deb atasak, nima bo'ladi | Usulli · nazorat savollari 4 |
| 4 | Topshiriq 4 | `4_html_deploy.html` | Bu modelni HTML'ga aynan joylasa bo'ladimi | Xulosaviy · nazorat savollari 3 · ko'rsatma |
| 5 | Topshiriq 5 | `5_similar_cases.html` | Kam uchraydigan hodisalar hamma joyda bor | Xulosaviy · nazorat savollari 3 · ko'rsatma |

Bosh sahifa `index.html` · o'qituvchi uchun javoblar `answers.html` (#a1 … #a5)

## Barcha topshiriqlar uchun umumiy cheklovlar (har bir qism ularga rioya qiladi)

- Ma'lumotni ko'paytirish taqiqlanadi (SMOTE · ADASYN · oversampling · sintez · nusxalash). Nomutanosiblik faqat `class_weight='balanced'` va chegara orqali hal qilinadi
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, har bir fold uchun 5 ball + o'rtacha ± standart og'ish
- Oldindan ishlov faqat Pipeline ichida o'quv foldiga fit qilinadi, chegara faqat o'quv ma'lumotidagi kross-validatsiya ehtimolliklari bilan tanlanadi
- Faqat Accuracy bilan hisobot berish taqiqlanadi

## Papka

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## Maʼlumot

- Asl manba: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- Ushbu repozitoriydagi `data/travel_insurance.csv` yuqoridagi fayl bilan **mazmuni bir xil nusxa** (MD5 97b63f816e280e59165695868b734afd, fayl nomidagi boʻshliqlar pastki chiziqqa almashtirilgan). 63 326 qator × 11 ustun, daʼvolar 927 ta (1,46%).
- Kod (`common.load_raw`) avval ombordagi faylni, so'ng ombor manzilini, keyin asl manba manzilini o'qiydi.
- Soxta ma'lumot yaratilmaydi va ma'lumot ko'paytirilmaydi. Tozalash qoidasi (qator o'chirilmaydi) insurtech_01 ning 2-qismidagi bilan bir xil.

## Ogohlantirish

Bu o'quv misoli, sug'urta olish, sug'urta to'lovi yoki kompensatsiya bo'yicha maslahat emas. Haqiqiy sug'urta ko'rib chiqish va sug'urta tarifini hisoblash nazorat qoidalari va aktuar mezonlariga amal qiladi. Ma'lum guruhga nisbatan noqulay xususiyatlar (masalan, jins yoki yosh) ishlatish taqiqlanishi yoki cheklanishi mumkin.

---

<a id="ru"></a>

**[한국어](#ko)** · English · 中文 · 日本語 · O'zbekcha · **Русский**

---
<a id="ko"></a>
# AI(искусственный интеллект) x бизнес #1 Insurtech_02_классификация_практика

Интерактивный учебник, в котором пять вопросов задания «Прогноз подачи иска по страхованию путешественников» разбираются по одному в каждой серии. На данных с крайне неравномерным распределением (иски 1,46%) без аугментации измеряем качество с помощью 5-Fold кросс-валидации, определяем точность только для заявителей, исправляем ошибку при выдаче этого числа за качество модели, экспортируем модель в один HTML без сервера и сравниваем с той же задачей в других отраслях. Предыдущая серия: [Insurtech_01 классификация](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- Текст: Ан Сансун (генеральный директор M-Robo)
- Лицензия: CC BY-NC 4.0 (текст, код, иллюстрации). Данные соответствуют условиям исходного источника.
- Публичный адрес: https://adminmrobo.github.io/ai-biz-insurtech-02/ (имя репозитория выбрано автором)

## Язык

| Язык | Папка | Статус |
|---|---|---|
| 한국어 | `/` | Оригинал |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Перевод ожидается |

## Задания и серии

| Серия | Задание | Файлы | Название | Тип |
|---|---|---|---|---|
| 1 | Задача 1 | `1_kfold_cv.html` | Оценка качества через 5-Fold без аугментации | Разбор · контрольных вопросов 4 |
| 2 | Задача 2 | `2_conditional_accuracy.html` | Доля верных прогнозов только для заявителей и только для незаявителей | Разбор · контрольных вопросов 3 |
| 3 | Задача 3 | `3_problems_fixes.html` | Что будет, если назвать это число качеством | Метод · контрольных вопросов 4 |
| 4 | Задача 4 | `4_html_deploy.html` | Можно ли просто вставить эту модель в HTML | Итоги · контрольных вопросов 3 · руководство |
| 5 | Задача 5 | `5_similar_cases.html` | Редкие события встречаются повсюду | Итоги · контрольных вопросов 3 · руководство |

Стартовая страница `index.html` · ответы для преподавателя `answers.html` (#a1 … #a5)

## Общие ограничения задания (соблюдаются во всех сериях)

- Запрет на аугментацию данных (SMOTE · ADASYN · оверсэмплинг · синтез · дублирование). Дисбаланс — только через `class_weight='balanced'` и порог
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, 5 оценок по fold + среднее ± стандартное отклонение
- Предобработка — только внутри Pipeline и только на обучающих fold; порог — только по вероятностям кросс-валидации на обучающих данных
- Точность (Accuracy) в одиночку не отчитываем

## Папка

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## данные

- Исходный источник: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- `data/travel_insurance.csv` в этом репозитории — **копия с тем же содержимым**, что и файл выше (MD5 97b63f816e280e59165695868b734afd, пробелы в имени файла заменены подчёркиванием). 63 326 строк × 11 столбцов, заявления 927 (1,46%).
- Код (`common.load_raw`) читает файл в таком порядке: файл в репозитории → адрес репозитория → адрес исходного источника.
- Искусственные данные не создаём и аугментацию не применяем. Правило очистки (удаление строк не выполняется) такое же, как в Insurtech_01 серии 2.

## Внимание

Это учебный пример, не совет по оформлению страховки, тарифам или выплатам. Реальная страховая оценка и расчёт тарифов ведутся по нормативам надзора и актуарным стандартам. Использование признаков, невыгодных для отдельных групп (например, пола или возраста), может быть запрещено или ограничено.

---

<a id="vi"></a>

**[Tiếng Hàn](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (sẽ dịch)

---
<a id="ko"></a>
# AI (Trí tuệ nhân tạo) x Kinh doanh #1 Insurtech_02_Mô hình phân loại_thực hành

Đây là hướng dẫn tương tác để giải từng câu trong năm câu hỏi của bài tập học máy “Dự đoán yêu cầu bồi thường (Claim) bảo hiểm du lịch”, mỗi tập một câu. Trên dữ liệu mất cân bằng cực độ với 1,46% yêu cầu bồi thường, không tăng cường dữ liệu, đo hiệu năng bằng kiểm định chéo 5-Fold, định nghĩa độ chính xác chỉ dành cho người yêu cầu bồi thường, sửa cái bẫy khi gọi con số đó là hiệu năng, xuất mô hình thành một tệp HTML không cần máy chủ, và so sánh với bài toán tương tự ở ngành khác. Series trước: [Insurtech_01 Bài toán phân loại](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- Bài viết: Bài viết · Ahn Sangsun (Giám đốc điều hành M-Robo)
- Giấy phép: CC BY-NC 4.0 (bài viết, mã nguồn, hình minh họa). Dữ liệu tuân theo điều kiện của nguồn gốc.
- Địa chỉ công khai: https://adminmrobo.github.io/ai-biz-insurtech-02/ (tên kho do tác giả quyết định)

## Ngôn ngữ

| Ngôn ngữ | Thư mục | Trạng thái |
|---|---|---|
| 한국어 | `/` | Bản gốc |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Dự kiến dịch |

## Câu hỏi và phần của bài tập

| Tập | Bài tập | Tệp | Tiêu đề | Loại |
|---|---|---|---|---|
| 1 | Câu 1 | `1_kfold_cv.html` | Đo lại hiệu năng bằng 5-Fold không tăng cường dữ liệu | Dạng giải thích · 4 câu kiểm tra |
| 2 | Câu 2 | `2_conditional_accuracy.html` | Tỷ lệ đúng chỉ với người yêu cầu và chỉ với người không yêu cầu | Dạng giải thích · 3 câu kiểm tra |
| 3 | Câu 3 | `3_problems_fixes.html` | Chuyện gì xảy ra khi gọi con số đó là hiệu năng | Dạng phương pháp · 4 câu kiểm tra |
| 4 | Câu 4 | `4_html_deploy.html` | Mô hình đó nhét vào HTML có được không | Dạng tổng kết · 3 câu kiểm tra · hướng dẫn |
| 5 | Câu 5 | `5_similar_cases.html` | Sự kiện hiếm có ở khắp nơi | Dạng tổng kết · 3 câu kiểm tra · hướng dẫn |

Trang đầu `index.html` · đáp án cho người dạy `answers.html` (#a1 … #a5)

## Ràng buộc chung của bài tập (mọi tập đều tuân thủ)

- Cấm tăng cường dữ liệu (SMOTE · ADASYN · oversampling · tổng hợp · nhân bản). Chỉ xử lý mất cân bằng bằng `class_weight='balanced'` và ngưỡng
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, 5 điểm theo fold + trung bình ± độ lệch chuẩn
- Tiền xử lý chỉ fit trên fold học bên trong Pipeline, ngưỡng chỉ lấy từ xác suất kiểm định chéo trên dữ liệu học
- Cấm báo cáo chỉ bằng Accuracy

## Thư mục

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## Dữ liệu

- Nguồn gốc: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- `data/travel_insurance.csv` trong kho này là **bản sao có nội dung giống** tệp trên (MD5 97b63f816e280e59165695868b734afd, chỉ đổi khoảng trắng trong tên tệp thành gạch dưới). 63.326 dòng × 11 cột, 927 yêu cầu bồi thường (1,46%).
- Mã (`common.load_raw`) đọc theo thứ tự: tệp trong kho → địa chỉ kho → địa chỉ nguồn gốc.
- Không tạo dữ liệu giả hay tăng cường dữ liệu. Quy tắc làm sạch (không xóa dòng nào) giống phần 2 của Insurtech_01.

## Lưu ý

Đây là ví dụ phục vụ giáo dục, không phải tư vấn về mua bảo hiểm, phí bảo hiểm hay bồi thường. Thẩm định bảo hiểm và tính phí thực tế tuân theo quy định giám sát và tiêu chuẩn tính toán bảo hiểm. Việc sử dụng các đặc điểm gây bất lợi cho một nhóm nhất định (ví dụ: giới tính, tuổi) có thể bị cấm hoặc hạn chế.

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[Tiếng Hàn](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (sẽ dịch)

---
<a id="ko"></a>
# AI (Trí tuệ nhân tạo) x Kinh doanh #1 Insurtech_02_Mô hình phân loại_thực hành

Đây là hướng dẫn tương tác để giải từng câu trong năm câu hỏi của bài tập học máy “Dự đoán yêu cầu bồi thường (Claim) bảo hiểm du lịch”, mỗi tập một câu. Trên dữ liệu mất cân bằng cực độ với 1,46% yêu cầu bồi thường, không tăng cường dữ liệu, đo hiệu năng bằng kiểm định chéo 5-Fold, định nghĩa độ chính xác chỉ dành cho người yêu cầu bồi thường, sửa cái bẫy khi gọi con số đó là hiệu năng, xuất mô hình thành một tệp HTML không cần máy chủ, và so sánh với bài toán tương tự ở ngành khác. Series trước: [Insurtech_01 Bài toán phân loại](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- Bài viết: Bài viết · Ahn Sangsun (Giám đốc điều hành M-Robo)
- Giấy phép: CC BY-NC 4.0 (bài viết, mã nguồn, hình minh họa). Dữ liệu tuân theo điều kiện của nguồn gốc.
- Địa chỉ công khai: https://adminmrobo.github.io/ai-biz-insurtech-02/ (tên kho do tác giả quyết định)

## Ngôn ngữ

| Ngôn ngữ | Thư mục | Trạng thái |
|---|---|---|
| 한국어 | `/` | Bản gốc |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Dự kiến dịch |

## Câu hỏi và phần của bài tập

| Tập | Bài tập | Tệp | Tiêu đề | Loại |
|---|---|---|---|---|
| 1 | Câu 1 | `1_kfold_cv.html` | Đo lại hiệu năng bằng 5-Fold không tăng cường dữ liệu | Dạng giải thích · 4 câu kiểm tra |
| 2 | Câu 2 | `2_conditional_accuracy.html` | Tỷ lệ đúng chỉ với người yêu cầu và chỉ với người không yêu cầu | Dạng giải thích · 3 câu kiểm tra |
| 3 | Câu 3 | `3_problems_fixes.html` | Chuyện gì xảy ra khi gọi con số đó là hiệu năng | Dạng phương pháp · 4 câu kiểm tra |
| 4 | Câu 4 | `4_html_deploy.html` | Mô hình đó nhét vào HTML có được không | Dạng tổng kết · 3 câu kiểm tra · hướng dẫn |
| 5 | Câu 5 | `5_similar_cases.html` | Sự kiện hiếm có ở khắp nơi | Dạng tổng kết · 3 câu kiểm tra · hướng dẫn |

Trang đầu `index.html` · đáp án cho người dạy `answers.html` (#a1 … #a5)

## Ràng buộc chung của bài tập (mọi tập đều tuân thủ)

- Cấm tăng cường dữ liệu (SMOTE · ADASYN · oversampling · tổng hợp · nhân bản). Chỉ xử lý mất cân bằng bằng `class_weight='balanced'` và ngưỡng
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, 5 điểm theo fold + trung bình ± độ lệch chuẩn
- Tiền xử lý chỉ fit trên fold học bên trong Pipeline, ngưỡng chỉ lấy từ xác suất kiểm định chéo trên dữ liệu học
- Cấm báo cáo chỉ bằng Accuracy

## Thư mục

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## Dữ liệu

- Nguồn gốc: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- `data/travel_insurance.csv` trong kho này là **bản sao có nội dung giống** tệp trên (MD5 97b63f816e280e59165695868b734afd, chỉ đổi khoảng trắng trong tên tệp thành gạch dưới). 63.326 dòng × 11 cột, 927 yêu cầu bồi thường (1,46%).
- Mã (`common.load_raw`) đọc theo thứ tự: tệp trong kho → địa chỉ kho → địa chỉ nguồn gốc.
- Không tạo dữ liệu giả hay tăng cường dữ liệu. Quy tắc làm sạch (không xóa dòng nào) giống phần 2 của Insurtech_01.

## Lưu ý

Đây là ví dụ phục vụ giáo dục, không phải tư vấn về mua bảo hiểm, phí bảo hiểm hay bồi thường. Thẩm định bảo hiểm và tính phí thực tế tuân theo quy định giám sát và tiêu chuẩn tính toán bảo hiểm. Việc sử dụng các đặc điểm gây bất lợi cho một nhóm nhất định (ví dụ: giới tính, tuổi) có thể bị cấm hoặc hạn chế.

---

<a id="en"></a>

**[Korean](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (translation planned)

---
<a id="ko"></a>
# AI (Artificial Intelligence) x Business #1 InsurTech_02_Classification_Model_Hands-on

An interactive tutorial that walks through five problems from a machine learning assignment, "Predicting Travel Insurance Claims," one problem per episode. On data with an extreme imbalance of 1.46% claims, it measures performance with 5-fold cross-validation without data augmentation, defines accuracy among claimants alone, fixes the pitfalls of calling that number the performance, exports the model as a single HTML file with no server, and compares it with the same problem in other industries. Previous series: [Insurtech_01 Classification Model](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- Text: Text · Ahn Sangsun (CEO, M-Robo Inc.)
- License: CC BY-NC 4.0 (text, code, figures). Data follows the terms of the original source.
- Public URL: https://adminmrobo.github.io/ai-biz-insurtech-02/ (the repository name was chosen by the author)

## Language

| Language | Folder | Status |
|---|---|---|
| 한국어 | `/` | Original |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Translation planned |

## Assignment problems and episodes

| Episode | Assignment | Files | Title | Type |
|---|---|---|---|---|
| 1 | Item 1 | `1_kfold_cv.html` | Measuring performance with 5-Fold, without augmentation | Explanatory · 4 check questions |
| 2 | Item 2 | `2_conditional_accuracy.html` | Accuracy among those who claimed and those who did not | Explanatory · 3 check questions |
| 3 | Item 3 | `3_problems_fixes.html` | What happens when that number is called the performance | Method · 4 check questions |
| 4 | Item 4 | `4_html_deploy.html` | Can that model just be put into HTML as is? | Summary · 3 check questions · guidelines |
| 5 | Item 5 | `5_similar_cases.html` | Rare events are everywhere | Summary · 3 check questions · guidelines |

Start page `index.html` · Answers for educators `answers.html` (#a1 … #a5)

## Common constraints for the assignment (every episode follows them)

- No data augmentation (SMOTE · ADASYN · oversampling · synthesis · duplication). Imbalance is handled only with `class_weight='balanced'` and thresholds
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, 5 per-fold scores + mean ± standard deviation
- Preprocessing is fit only on the training folds inside a Pipeline; thresholds come only from cross-validated probabilities on the training data
- Never report accuracy alone

## Folder

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## Data

- Original source: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- The `data/travel_insurance.csv` in this repository is a **copy with the same contents** as the file above (MD5 97b63f816e280e59165695868b734afd; only the spaces in the file name were replaced with underscores). 63,326 rows × 11 columns, 927 claims (1.46%).
- The code (`common.load_raw`) reads in this order: the file in the repository → the repository URL → the original source URL.
- No synthetic data generation or data augmentation. The cleaning rules (no rows deleted) are the same as Insurtech_01 Episode 2.

## Caution

This is an educational example and not advice on buying insurance, insurance premiums, or claims payments. Real insurance underwriting and premium calculation follow regulatory rules and actuarial standards. Using traits that disadvantage specific groups (e.g., gender or age) may be prohibited or restricted.

---

<a id="zh"></a>

**[Tiếng Hàn](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (sẽ dịch)

---
<a id="ko"></a>
# AI（人工智能）x 商业 #1 保险科技_02_分类模型_实战

An interactive tutorial that walks through five problems of the machine-learning assignment “Predicting Travel Insurance Claims”, one problem per episode. On data with an extreme imbalance of 1.46% claims, it measures performance with 5-Fold cross-validation without data augmentation, defines accuracy for claimants alone, fixes the pitfalls of calling that number performance, exports the model as a single HTML file with no server, and compares the same problem in other industries. Previous series: [Insurtech_01 Classification Model](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- Text: Text · Ahn Sangsun (CEO, M-Robo Co., Ltd.)
- License: CC BY-NC 4.0 (text, code, figures). Data follows the terms of the original source.
- Public address: https://adminmrobo.github.io/ai-biz-insurtech-02/ (the repository name is chosen by the author)

## Language

| Language | Folder | Status |
|---|---|---|
| 한국어 | `/` | Original |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Translation planned |

## Assignment items and episodes

| Episode | Assignment | 文件 | Title | Type |
|---|---|---|---|---|
| 1 | Item 1 | `1_kfold_cv.html` | Measuring performance with 5-Fold and no augmentation | Explanation · 4 check questions |
| 2 | Item 2 | `2_conditional_accuracy.html` | 只在理赔者、只在未理赔者中猜对的比例 | Explanation · 3 check questions |
| 3 | Item 3 | `3_problems_fixes.html` | 把那个数字当成性能会发生什么 | Method · 4 check questions |
| 4 | Item 4 | `4_html_deploy.html` | 把模型放进 HTML，真的可以吗 | Summary · 3 check questions · guidelines |
| 5 | Item 5 | `5_similar_cases.html` | 稀有事件无处不在 | Summary · 3 check questions · guidelines |

Home page `index.html` · answers for educators `answers.html` (#a1 … #a5)

## Common constraints of the assignment (every episode follows them)

- No data augmentation (SMOTE · ADASYN · oversampling · synthesis · duplication). Imbalance is handled only with `class_weight='balanced'` and the threshold
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, five per-fold scores + mean ± standard deviation
- Preprocessing is fit only on the training folds inside a Pipeline; the threshold comes only from cross-validated probabilities on the training data
- Do not report Accuracy alone

## Folder

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## 数据

- Original source: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- 本仓库的 `data/travel_insurance.csv` 是与上述文件**内容相同的副本**（MD5 97b63f816e280e59165695868b734afd，仅将文件名中的空格改为下划线）。63,326行 × 11列，理赔927笔（1.46%）。
- The code (`common.load_raw`) reads in this order: file inside the repository → repository URL → original source URL.
- No synthetic data generation or data augmentation is performed. The cleaning rules (no rows deleted) are the same as in Insurtech_01 Episode 2.

## Caution

This is an educational example and is not advice on insurance enrollment, premiums, or compensation. Real insurance underwriting and premium calculation follow regulatory rules and actuarial standards. Use of characteristics that disadvantage particular groups (e.g., sex or age) may be prohibited or restricted.

---

<a id="ja"></a>

**[Tiếng Hàn](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (sẽ dịch)

---
<a id="ko"></a>
# AI(人工知能) x ビジネス #1 インシュアテック_02_分類モデル_実践

機械学習の課題「旅行者の保険金請求（Claim）予測」の5つの問題を、1編に1問ずつ追って解くインタラクティブなチュートリアルです。請求率1.46%という極端に偏ったデータで、データ拡張なしに 5-Fold 交差検証で性能を測り、請求者だけの正解率を定義し、その数字を性能と呼ぶときの落とし穴を直し、モデルをサーバーなしの HTML 1つに書き出し、別の業界の同じ問題と比べます。前シリーズ：[インシュアテック_01 分類モデル](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- 執筆：Ahn Sangsun（株式会社M-Robo 代表）
- ライセンス：CC BY-NC 4.0（文章・コード・図）。データは元の出典の条件に従います。
- 公開アドレス：https://adminmrobo.github.io/ai-biz-insurtech-02/（リポジトリ名は作者が決めたもの）

## 言語

| 言語 | フォルダ | 状態 |
|---|---|---|
| 한국어 | `/` | 原文 |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | 翻訳予定 |

## 課題の問題と編

| 編 | 課題 | ファイル | タイトル | タイプ |
|---|---|---|---|---|
| 1 | 問題 1 | `1_kfold_cv.html` | データ拡張なしで5-Foldにより性能を測り直す | 解説型・確認問題 4 |
| 2 | 問題 2 | `2_conditional_accuracy.html` | 請求者のみ、未請求者のみを正しく当てた割合 | 解説型・確認問題 3 |
| 3 | 問題 3 | `3_problems_fixes.html` | その数字を性能と呼ぶと起きること | 方法型・確認問題 4 |
| 4 | 問題 4 | `4_html_deploy.html` | そのモデル、HTMLにそのまま入れてもいい？ | 整理型・確認問題 3・ガイドライン |
| 5 | 問題 5 | `5_similar_cases.html` | 希少事象はどこにでもある | 整理型・確認問題 3・ガイドライン |

最初の画面 `index.html` ・教育者用の正解 `answers.html`（#a1 … #a5）

## 課題の共通の制約（すべての編が守る）

- データ拡張の禁止（SMOTE・ADASYN・オーバーサンプリング・合成・複製）。不均衡は `class_weight='balanced'` と閾値だけで扱う
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`、fold ごとのスコア5つ＋平均 ± 標準偏差
- 前処理は Pipeline の中で学習 fold だけに fit、閾値は学習データの交差検証確率だけで決める
- Accuracy 単独での報告は禁止

## フォルダ

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## データ

- 元の出典：https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- このリポジトリの `data/travel_insurance.csv` は上のファイルと**内容が同じコピー**です（MD5 97b63f816e280e59165695868b734afd、ファイル名の空白のみアンダースコアに）。63,326行 × 11列、請求927件（1.46%）。
- コード（`common.load_raw`）は、リポジトリ内のファイル → リポジトリのアドレス → 元の出典のアドレス の順に読みます。
- 仮想データの作成やデータ拡張は行いません。整理のルール（行の削除なし）はインシュアテック_01 の2編と同じです。

## 注意

教育用の例であり、保険加入・保険料・補償についての助言ではありません。実際の保険審査と保険料の算定は、監督規定と数理の基準に従います。特定の集団に不利になる特性（例：性別・年齢）の利用は、禁止または制限される場合があります。

---

<a id="uz"></a>

**[Koreyscha](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (tarjima kutilmoqda)

---
<a id="ko"></a>
# AI(sun'iy intellekt) x biznes #1 insurtech_02_tasnif_modeli_amaliyot

«Sayohatchi sug'urtasi to'lovi da'vosini (Claim) bashorat qilish» mashg'ulotining besh topshirig'ini har bir qismda bittadan bajarib boruvchi interaktiv qo'llanma. 1.46% da'vo bilan juda nomutanosib ma'lumotda, ma'lumot ko'paytirmasdan 5-Fold kross-validatsiya bilan samaradorlikni o'lchaymiz, faqat da'vo qiluvchilardagi aniqlikni aniqlaymiz, shu raqamni samaradorlik deb atashdagi xatoni tuzatamiz, modelni serversiz bitta HTML ga eksport qilamiz va boshqa sohadagi shu muammo bilan solishtiramiz. Oldingi seriya: [insurtech_01 tasnif modeli](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- Matn: matn · An Sangsun (M-Robo kompaniyasi rahbari)
- Litsenziya: CC BY-NC 4.0 (matn · kod · rasmlar). Ma'lumot asl manbaning shartlariga bo'ysunadi.
- Ochiq manzil: https://adminmrobo.github.io/ai-biz-insurtech-02/ (ombor nomini muallif belgilaydi)

## Til

| Til | Papka | Holat |
|---|---|---|
| 한국어 | `/` | Asl |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Tarjima kutilmoqda |

## Topshiriq va qismlar

| Qism | Topshiriq | Fayllar | Sarlavha | Turi |
|---|---|---|---|---|
| 1 | Topshiriq 1 | `1_kfold_cv.html` | Augmentatsiyasiz 5-Fold bilan samaradorlikni o'lchash | Izohli · nazorat savollari 4 |
| 2 | Topshiriq 2 | `2_conditional_accuracy.html` | Faqat da'vo qiluvchilar va faqat da'vosizlarni to'g'ri topish ulushi | Izohli · nazorat savollari 3 |
| 3 | Topshiriq 3 | `3_problems_fixes.html` | Bu raqamni samaradorlik deb atasak, nima bo'ladi | Usulli · nazorat savollari 4 |
| 4 | Topshiriq 4 | `4_html_deploy.html` | Bu modelni HTML'ga aynan joylasa bo'ladimi | Xulosaviy · nazorat savollari 3 · ko'rsatma |
| 5 | Topshiriq 5 | `5_similar_cases.html` | Kam uchraydigan hodisalar hamma joyda bor | Xulosaviy · nazorat savollari 3 · ko'rsatma |

Bosh sahifa `index.html` · o'qituvchi uchun javoblar `answers.html` (#a1 … #a5)

## Barcha topshiriqlar uchun umumiy cheklovlar (har bir qism ularga rioya qiladi)

- Ma'lumotni ko'paytirish taqiqlanadi (SMOTE · ADASYN · oversampling · sintez · nusxalash). Nomutanosiblik faqat `class_weight='balanced'` va chegara orqali hal qilinadi
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, har bir fold uchun 5 ball + o'rtacha ± standart og'ish
- Oldindan ishlov faqat Pipeline ichida o'quv foldiga fit qilinadi, chegara faqat o'quv ma'lumotidagi kross-validatsiya ehtimolliklari bilan tanlanadi
- Faqat Accuracy bilan hisobot berish taqiqlanadi

## Papka

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## Maʼlumot

- Asl manba: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- Ushbu repozitoriydagi `data/travel_insurance.csv` yuqoridagi fayl bilan **mazmuni bir xil nusxa** (MD5 97b63f816e280e59165695868b734afd, fayl nomidagi boʻshliqlar pastki chiziqqa almashtirilgan). 63 326 qator × 11 ustun, daʼvolar 927 ta (1,46%).
- Kod (`common.load_raw`) avval ombordagi faylni, so'ng ombor manzilini, keyin asl manba manzilini o'qiydi.
- Soxta ma'lumot yaratilmaydi va ma'lumot ko'paytirilmaydi. Tozalash qoidasi (qator o'chirilmaydi) insurtech_01 ning 2-qismidagi bilan bir xil.

## Ogohlantirish

Bu o'quv misoli, sug'urta olish, sug'urta to'lovi yoki kompensatsiya bo'yicha maslahat emas. Haqiqiy sug'urta ko'rib chiqish va sug'urta tarifini hisoblash nazorat qoidalari va aktuar mezonlariga amal qiladi. Ma'lum guruhga nisbatan noqulay xususiyatlar (masalan, jins yoki yosh) ishlatish taqiqlanishi yoki cheklanishi mumkin.

---

<a id="ru"></a>

**[Tiếng Hàn](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (sẽ dịch)

---
<a id="ko"></a>
# AI(искусственный интеллект) x бизнес #1 Insurtech_02_классификация_практика

Интерактивный учебник, в котором пять вопросов задания «Прогноз подачи иска по страхованию путешественников» разбираются по одному в каждой серии. На данных с крайне неравномерным распределением (иски 1,46%) без аугментации измеряем качество с помощью 5-Fold кросс-валидации, определяем точность только для заявителей, исправляем ошибку при выдаче этого числа за качество модели, экспортируем модель в один HTML без сервера и сравниваем с той же задачей в других отраслях. Предыдущая серия: [Insurtech_01 классификация](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- Текст: Ан Сансун (генеральный директор M-Robo)
- Лицензия: CC BY-NC 4.0 (текст, код, иллюстрации). Данные соответствуют условиям исходного источника.
- Публичный адрес: https://adminmrobo.github.io/ai-biz-insurtech-02/ (имя репозитория выбрано автором)

## Язык

| Язык | Папка | Статус |
|---|---|---|
| 한국어 | `/` | Оригинал |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Перевод ожидается |

## Задания и серии

| Серия | Задание | Файлы | Название | Тип |
|---|---|---|---|---|
| 1 | Задача 1 | `1_kfold_cv.html` | Оценка качества через 5-Fold без аугментации | Разбор · контрольных вопросов 4 |
| 2 | Задача 2 | `2_conditional_accuracy.html` | Доля верных прогнозов только для заявителей и только для незаявителей | Разбор · контрольных вопросов 3 |
| 3 | Задача 3 | `3_problems_fixes.html` | Что будет, если назвать это число качеством | Метод · контрольных вопросов 4 |
| 4 | Задача 4 | `4_html_deploy.html` | Можно ли просто вставить эту модель в HTML | Итоги · контрольных вопросов 3 · руководство |
| 5 | Задача 5 | `5_similar_cases.html` | Редкие события встречаются повсюду | Итоги · контрольных вопросов 3 · руководство |

Стартовая страница `index.html` · ответы для преподавателя `answers.html` (#a1 … #a5)

## Общие ограничения задания (соблюдаются во всех сериях)

- Запрет на аугментацию данных (SMOTE · ADASYN · оверсэмплинг · синтез · дублирование). Дисбаланс — только через `class_weight='balanced'` и порог
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, 5 оценок по fold + среднее ± стандартное отклонение
- Предобработка — только внутри Pipeline и только на обучающих fold; порог — только по вероятностям кросс-валидации на обучающих данных
- Точность (Accuracy) в одиночку не отчитываем

## Папка

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## данные

- Исходный источник: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- `data/travel_insurance.csv` в этом репозитории — **копия с тем же содержимым**, что и файл выше (MD5 97b63f816e280e59165695868b734afd, пробелы в имени файла заменены подчёркиванием). 63 326 строк × 11 столбцов, заявления 927 (1,46%).
- Код (`common.load_raw`) читает файл в таком порядке: файл в репозитории → адрес репозитория → адрес исходного источника.
- Искусственные данные не создаём и аугментацию не применяем. Правило очистки (удаление строк не выполняется) такое же, как в Insurtech_01 серии 2.

## Внимание

Это учебный пример, не совет по оформлению страховки, тарифам или выплатам. Реальная страховая оценка и расчёт тарифов ведутся по нормативам надзора и актуарным стандартам. Использование признаков, невыгодных для отдельных групп (например, пола или возраста), может быть запрещено или ограничено.

---

<a id="vi"></a>

**[Tiếng Hàn](#ko)** · English · 中文 · 日本語 · O'zbekcha · Русский (sẽ dịch)

---
<a id="ko"></a>
# AI (Trí tuệ nhân tạo) x Kinh doanh #1 Insurtech_02_Mô hình phân loại_thực hành

Đây là hướng dẫn tương tác để giải từng câu trong năm câu hỏi của bài tập học máy “Dự đoán yêu cầu bồi thường (Claim) bảo hiểm du lịch”, mỗi tập một câu. Trên dữ liệu mất cân bằng cực độ với 1,46% yêu cầu bồi thường, không tăng cường dữ liệu, đo hiệu năng bằng kiểm định chéo 5-Fold, định nghĩa độ chính xác chỉ dành cho người yêu cầu bồi thường, sửa cái bẫy khi gọi con số đó là hiệu năng, xuất mô hình thành một tệp HTML không cần máy chủ, và so sánh với bài toán tương tự ở ngành khác. Series trước: [Insurtech_01 Bài toán phân loại](https://adminmrobo.github.io/ai-biz-insurtech-01/)

- Bài viết: Bài viết · Ahn Sangsun (Giám đốc điều hành M-Robo)
- Giấy phép: CC BY-NC 4.0 (bài viết, mã nguồn, hình minh họa). Dữ liệu tuân theo điều kiện của nguồn gốc.
- Địa chỉ công khai: https://adminmrobo.github.io/ai-biz-insurtech-02/ (tên kho do tác giả quyết định)

## Ngôn ngữ

| Ngôn ngữ | Thư mục | Trạng thái |
|---|---|---|
| 한국어 | `/` | Bản gốc |
| English · 中文 · 日本語 · O'zbekcha · Русский | `en/` `zh/` `ja/` `uz/` `ru/` | Dự kiến dịch |

## Câu hỏi và phần của bài tập

| Tập | Bài tập | Tệp | Tiêu đề | Loại |
|---|---|---|---|---|
| 1 | Câu 1 | `1_kfold_cv.html` | Đo lại hiệu năng bằng 5-Fold không tăng cường dữ liệu | Dạng giải thích · 4 câu kiểm tra |
| 2 | Câu 2 | `2_conditional_accuracy.html` | Tỷ lệ đúng chỉ với người yêu cầu và chỉ với người không yêu cầu | Dạng giải thích · 3 câu kiểm tra |
| 3 | Câu 3 | `3_problems_fixes.html` | Chuyện gì xảy ra khi gọi con số đó là hiệu năng | Dạng phương pháp · 4 câu kiểm tra |
| 4 | Câu 4 | `4_html_deploy.html` | Mô hình đó nhét vào HTML có được không | Dạng tổng kết · 3 câu kiểm tra · hướng dẫn |
| 5 | Câu 5 | `5_similar_cases.html` | Sự kiện hiếm có ở khắp nơi | Dạng tổng kết · 3 câu kiểm tra · hướng dẫn |

Trang đầu `index.html` · đáp án cho người dạy `answers.html` (#a1 … #a5)

## Ràng buộc chung của bài tập (mọi tập đều tuân thủ)

- Cấm tăng cường dữ liệu (SMOTE · ADASYN · oversampling · tổng hợp · nhân bản). Chỉ xử lý mất cân bằng bằng `class_weight='balanced'` và ngưỡng
- `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)`, 5 điểm theo fold + trung bình ± độ lệch chuẩn
- Tiền xử lý chỉ fit trên fold học bên trong Pipeline, ngưỡng chỉ lấy từ xác suất kiểm định chéo trên dữ liệu học
- Cấm báo cáo chỉ bằng Accuracy

## Thư mục

```
├── index.html                처음 화면 (과제-편 대응 · 식구 · 데이터 · 연구 지도 · 보는 법)
├── 1_kfold_cv.html … 5_similar_cases.html
├── answers.html              교육자용 정답
├── 404.html
├── code/                     정식 코드: common.py, f1.py ~ f5.py (f2·f3 는 f1 이 만드는 oof_predictions.csv 사용)
│   └── easy/                 초보용 코드: e1.py ~ e5.py (def·for·lambda·들여쓰기 없음)
├── data/                     travel_insurance.csv (원본 사본), split.csv, logistic_model.json
├── prompts/                  AI 튜터 프롬프트 ai_prompt_1.md ~ ai_prompt_5.md
├── README.md · LICENSE.md · .nojekyll
```

## Dữ liệu

- Nguồn gốc: https://raw.githubusercontent.com/fintech-data/Revolution/main/data/travel%20insurance.csv
- `data/travel_insurance.csv` trong kho này là **bản sao có nội dung giống** tệp trên (MD5 97b63f816e280e59165695868b734afd, chỉ đổi khoảng trắng trong tên tệp thành gạch dưới). 63.326 dòng × 11 cột, 927 yêu cầu bồi thường (1,46%).
- Mã (`common.load_raw`) đọc theo thứ tự: tệp trong kho → địa chỉ kho → địa chỉ nguồn gốc.
- Không tạo dữ liệu giả hay tăng cường dữ liệu. Quy tắc làm sạch (không xóa dòng nào) giống phần 2 của Insurtech_01.

## Lưu ý

Đây là ví dụ phục vụ giáo dục, không phải tư vấn về mua bảo hiểm, phí bảo hiểm hay bồi thường. Thẩm định bảo hiểm và tính phí thực tế tuân theo quy định giám sát và tiêu chuẩn tính toán bảo hiểm. Việc sử dụng các đặc điểm gây bất lợi cho một nhóm nhất định (ví dụ: giới tính, tuổi) có thể bị cấm hoặc hạn chế.
