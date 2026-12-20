# 2026-12-20 20:30 Generation Prompt Record

此檔保存可供編輯查核的創作規格、候選摘要與輸入提示；不是已測得的成效報告。候選評分皆為主觀編輯假設，不代表觀眾表現。

## Final production specification

- Run: `2026-12-20_2030`
- Account: `@roberto_joke`
- Content mode: `life_dialogue`
- Mood: `comic`
- Topic: 媽媽已飽仍添飯，只為少洗一個保鮮盒。
- Deliverable: exactly five colorful 1080×1350 PNG pages, one continuous full-page scene per image, one Traditional Chinese dialogue beat per page.
- Style: 原創台灣迷你小丑編輯插畫；暖白留白、清楚黑色標題、深色輪廓、少量酒紅與灰藍重點色。
- Character: Roberto 的指定照片身份；黑色旁分髮、圓潤年輕臉、略睏眼、炭黑短外套、灰色門襟、小紅領結、細微原創臉彩。
- Scene partner: 同一隻黑白賓士貓；白鼻口、胸口與襪子、黑耳與背、琥珀色半睜眼。
- Supporting mother: 灰藍外套、米色內搭、短深色髮；平靜且明確地表達已飽，笑點不指向她。
- Setting: 同一個家庭餐桌，木桌、灰藍椅、酒紅電鍋、白飯匙、藍邊飯碗。

## Final five beats
1. 我：媽飽了，照盛。
2. 我：她把碗推開，我再拉回來。
3. 貓：你還怕她餓？
4. 我：剩這一口，懶得再洗保鮮盒。
5. 貓：媽還兼差當免洗保鮮盒。

## editorial_decision

- Assigned topic pillar: 家庭：關心與替別人做決定的界線。
- Experiment: `organic_v5_short_opening_20261218_explore`；首格短台詞（免費探索，非優勝）。
- Assigned hook arm and actual selection: Roberto 先自曝，`detail`。三種試寫只存於 manifest 的 `reel_factory`，此檔不另行重印未採用開場。
- Audience dilemma: 飯桌上勸人多吃一口，看起來像照顧，也可能只是自己不想收拾；對方說飽後，仍替對方決定。
- Visible first-frame action: 媽媽抬掌拒絕、另一手扶飽足的肚子；Roberto 左手把碗拉回、右手飯匙仍準備添飯；貓盯著他的手。
- Payoff mechanism: 第四頁坦承省洗保鮮盒，第五頁把前面的殷勤重新命名為讓媽媽兼任免洗容器；是 Roberto 自己的方便被揭露。
- Specific sharing hypothesis: 觀眾可能想到聚餐收尾時，總把「剩一點吃完啦」交給家人的手足。這是對傳送對象的創作假設，未經 Insights 驗證。
- Difference from latest 20: 從資訊刪除、怕拒絕、送禮期待或陪伴焦慮，移到飯桌上把收拾成本轉給家人的具體動作；不是另一篇為取得認同而控制家人。
- Editorial selection: 12 個非職場候選中，盛飯故事為唯一最高分 19/20。動作能直接讀懂；五頁依序增加行為、質疑、動機與反轉。
- Caption treatment: 日常短敘述、四個相關標籤，最後一句完全沿用第五頁；不索取留言、按讚、分享或收藏。

## Concrete-scene quality gate

- 首句含說話者與標點共 9 字，不計空白；低於 10 字上限。
- 已核對 `dialogue[0] == reel_factory.hooks[reel_factory.selected]`；採用 `detail`。
- 第一頁無需 caption 解釋：明確說出「媽飽了」卻繼續盛，人物手勢同步呈現。
- 第二頁新增碗被推開又拉回的行為證據，不重述第一頁感受。
- 第三頁由貓短問，讓「怕她餓」這個表面理由接受檢查。
- 第四頁首次出現保鮮盒和偷懶動機，不能在前兩頁提前揭露。
- 第五頁的容器比喻建立在添飯、剩飯、洗盒子的同一件事上；無法任意換成其他名詞而保持完整笑點。
- 身體表演依序是添飯、拉碗、貓擋手、展示鍋底與盒子、貓推盒子；不用只有鏡頭縮放的重複畫面。
- 媽媽維持人物尊嚴，不畫成實際容器，不使用年齡刻板印象。
- 全篇不使用心理診斷、泛用勵志句、醫療或財務主張。

## Candidate inventory

評分順序：共鳴／對話自然／洞見／收藏分享；每項 0–5。以下 12 個皆為非職場題目；分數只是編輯篩選，不是表現證據。

| # | Candidate | Want / action / cost | Scores | Total | Disposition |
| --- | --- | --- | --- | --- | --- |
| 1 | 盛飯省保鮮盒 | 想省收拾；媽已飽仍添；讓媽媽承擔剩飯 | 5/5/4/5 | 19 | 選用，具體矛盾與動機反轉最完整 |
| 2 | 替媽媽的歌聲消音 | 想避免媽媽被笑；影片換原唱；刪掉她親唱的聲音 | 4/5/4/4 | 17 | 未選，接近近期刪除紀錄的損失機制 |
| 3 | 姊姊婚宴的高跟鞋 | 想家人合照體面；換走平底鞋；姊姊站整天更累 | 4/4/4/4 | 16 | 未選，首格所需人物與場合資訊較多 |
| 4 | 拆媽媽織錯的毛線 | 想作品整齊；先拆錯的一排；媽媽重織一晚 | 4/4/4/4 | 16 | 未選，結尾指出代價但反轉較弱 |
| 5 | 生日桌牌改爸爸綽號 | 想慶生正式；改掉朋友慣用稱呼；自在交情被整理成報到場合 | 3/4/4/3 | 14 | 未選，背景負擔與身形聯想皆不必要 |
| 6 | 替媽媽退紅鞋 | 怕路人議論；換成黑鞋；媽媽失去自己的穿搭選擇 | 4/4/4/4 | 16 | 未選，易滑向泛化的別在意他人 |
| 7 | 藏弟弟的辣醬 | 想熬湯獲稱讚；藏調味料；弟弟被要求照規定品評 | 4/4/3/4 | 15 | 未選，接近近期把心意變考試的機制 |
| 8 | 關媽媽同學群通知 | 想媽媽注意自己；以怕吵為由靜音；擅減她的社交 | 4/4/4/4 | 16 | 未選，與既有取消家人活動的控制模式近 |
| 9 | 改媽媽的店家評論 | 想表達得體；把好吃改成三段；她的感受變成他的作文 | 3/4/4/3 | 14 | 未選，文字道具不適合首格立即辨識 |
| 10 | 替哥哥調低唱歌音量 | 想避開自己的尷尬；借鄰居名義降音量；哥哥服從未發生的抱怨 | 4/4/4/3 | 15 | 未選，現實噪音界線容易分散焦點 |
| 11 | 重分弟弟搬家箱 | 想整理得有秩序；按種類重裝；弟弟找不到今晚要用的物品 | 4/4/3/3 | 14 | 未選，與舊篇重排爸爸工具過近 |
| 12 | 聚餐替媽媽換座位 | 想媽媽陪自己；移開她替朋友留的椅子；壓縮她與朋友相處 | 4/4/4/3 | 15 | 未選，近似舊家庭篇取得注意力的機制 |

## Top five story proposals

同分候選依本次具體畫面可讀性排序；以下是可供編輯查核的故事提案，不是額外公開貼文。未選候選首句不是本篇的 hook 變體。

### 1 — 盛飯省保鮮盒 — selected — 19/20
- 我：媽飽了，照盛。
- 我：她把碗推開，我再拉回來。
- 貓：你還怕她餓？
- 我：剩這一口，懶得再洗保鮮盒。
- 貓：媽還兼差當免洗保鮮盒。

- Potential recipient: 每次聚餐收尾都要家人吃完剩菜的手足。
- Selection note: 餐桌道具可見；「關心」翻成自己的收拾便利；第五頁由賓士貓完成真正的冷吐槽。

### 2 — 替媽媽歌聲消音 — rejected — 17/20

- 我：媽唱，我消音。
- 我：換上原唱，她就不會走音。
- 貓：她要你修嗎？
- 我：怕親戚笑她，想修好再傳。
- 貓：音準留下了，媽媽的聲音沒了。
- Potential recipient: 總想替家人修出完美版本的朋友。
- Rejection note: 近 20 篇已有剪照片、刪照片造成失去紀錄的機制；這次不繼續。

### 3 — 姊姊婚宴高跟鞋 — rejected — 16/20

- 我：先換姊的鞋。
- 我：穿高一點，合照才好看。
- 貓：誰要站一整天？
- 我：怕人家說，我們家沒打扮。
- 貓：你的面子，怎麼長在她腳上。
- Potential recipient: 婚宴前比當事人更急著替人配衣服的手足。
- Rejection note: 首格需要補足場合和換鞋動機；不如選用故事清楚。

### 4 — 拆媽媽毛線 — rejected — 16/20

- 我：先拆媽的毛線。
- 我：這排少一針，拆回去比較整齊。
- 貓：她說要拆嗎？
- 我：看見那個洞，我就一直在意。
- 貓：你看不順眼，卻讓她重織一晚。
- Potential recipient: 幫家人修東西前，很快就宣布必須重來的人。
- Rejection note: 結尾的代價清楚，但對前四頁的改讀力較弱。

### 5 — 替媽媽退紅鞋 — rejected — 16/20

- 我：媽紅鞋先退。
- 我：換黑的，她出門比較不顯眼。
- 貓：她說怕顯眼嗎？
- 我：我怕路人說，她穿得太花。
- 貓：鞋是媽穿，顏色倒讓路人選。
- Potential recipient: 常替家人預演陌生人批評的朋友。
- Rejection note: 較容易變成泛用的別在意別人，無法充分發揮本輪具體動作要求。

## Reference availability and five-part fallback structure

本輪 `reference_context.txt` 明示 reference study unavailable；沒有取得可供完整研究的參考輪播，不宣稱已看過該來源的內容或版面。使用原創固定五拍結構。以下是本篇的結構規格，並非對不可用參考貼文的分析。

1. Recognition hook: 已飽仍添飯，短句和手勢共同呈現立即可認出的家庭矛盾。
2. Concrete scene: 飯碗被推開又拉回，讓替人決定的行為落到同一餐桌。
3. Escalation / broken assumption: 貓介入詢問是否仍怕媽媽餓，使表面理由站不住腳。
4. Emotional turn: Roberto 坦承不想洗盒子；羞赧來自普通偷懶，不渲染心理問題。
5. Final compression: 免洗保鮮盒一句將關心姿態重讀為外包家事，收在貓的平淡表情。

Possible save/share motive: 認出自家餐桌上的一句「剩一點」與沒有說出的便利動機，可能想到一位特定家人；不是已證實的觀眾反應。
Originality check: 本篇文字、飯桌例子、動機、結論、角色與構圖皆為本次原創；沒有可供翻譯、改寫或仿作的來源句子。成品不提來源帳號。
Trend treatment: 已讀本輪台灣 Google trends；未採用任何熱詞，沒有需要額外查證的時事或迷因用語。

## Historical comparison and evidence boundary

- Latest 20 comparison window: 2026-11-30 至 2026-12-19，包含缺少 manifest 的 12/01 caption；不把 11/29 當作這 20 篇之一。
- Topics reviewed: 團訂便當、旅行相簿剪自己、退貨再買圍巾、漂亮蛋糕捨不得吃、陪哭先練笑話、借貓爪裝伴侶、不能退的母子旅行、電話未接先道歉、朋友備用鑰匙、按摩椅嘴硬、遊戲攻略、暗盼回禮、晚安接力、搶答媽媽故事、五個午休鬧鐘、拆床拒借宿、賣果汁機先買燈、玩具車假裝擦桌、空垃圾袋找鄰居、刪貓照留沙發截圖。
- Published family stories specifically avoided: 12/06 以不能退的旅行壓縮媽媽拒絕空間；12/13 搶講媽媽故事以證明自己記得。
- Older publication exclusions: 10/08 教爸爸手機卻代按；10/15 重排爸爸工具；11/15 替爸爸拼完拼圖。這些機制不列入本輪可選故事。
- Related unused ideas: 11/22 未選候選是媽媽已飽仍夾菜，12/13 未選候選是爸爸已飽仍塞三盒滷肉帶走；未見已發布的相同「省洗保鮮盒」動機與末句。本篇明確採便利成本外包，不採以餵食證明自己有關心的動機。
- Visual difference: 使用餐桌碗與飯匙的左右拉回動作、貓伸爪阻擋、乾淨透明盒最後入場；不使用手機刪除、鏡前表演、相簿裁剪或禮物試探等近期道具與動作。
- Analytics read: 50 Reels 平均 reach 57.54，分享加收藏率 0.0%。不能據此宣稱本題、首句或前述候選已勝出。
- Experiment remains free exploration. Reach/shares/saves/interactions 才能提供後續表現證據；自評總分不能取代成效。

## Readthrough, mood and downstream Reel specification

- 五句已由主代理與候選編輯代理依順序進行對話節奏與閱讀自然度審閱；每頁提供不同資訊。
- 實際嘗試 macOS `say` 朗讀，但 sandbox 警告後產出的音訊長度為 0，不能宣稱成功播放或完成可聽的音訊檢聽。
- Mood is `comic`: 拉碗的自我打臉行為建立荒謬，Roberto 的偷懶被貓用「兼差」吐槽；不靠沉重配樂假裝情緒重量。
- Matching soundtrack: `playful_clown_instrumental_v1`；既有原創俏皮撥弦、短促低音與木魚節奏適合停頓與冷面結尾。
- Audio narration: false。不得加入人聲旁白。
- Downstream target: 五頁共 30 秒；各頁 5 / 6.333 / 6.334 / 6.333 / 6 秒。閱讀時間不因首句縮短而變成快閃字幕。
- 本次交付靜態原稿與內容檔；Reel 由後續 pipeline 處理，本次未生成 Reel，不宣稱已加上音樂。
- 保留 20:30 時段與其他受控條件。本次不發布 Instagram、不執行 git push。

## Actual image-generation inputs

Tool: built-in `image_gen`。每頁先各一次生成，之後對第1、2、3、5頁做鍋內飯量的局部修正；不是程式繪製插畫，也沒有切割多格圖代替五張場景。
First-page references: `assets/main_character_reference.jpg` 作為本人身份；`assets/2026-12-19_2030_deadpan_joke_01.png` 僅作為本帳號既有角色、線條與排字延續，不沿用其手機、沙發或構圖。
Following-page references: 指定本人照片加本篇已核准的第一頁，用來固定三名角色、服裝、飯鍋、碗、色彩與字體。
Source prompt files: `posts/2026-12-20_2030/work/imagegen_prompts.json` and `posts/2026-12-20_2030/work/continuity_prompt.txt`。

### Common prompt for page 1

```text
Use case: illustration-story. Asset type: one page of a continuous five-page Taiwanese Instagram original editorial cartoon, portrait 4:5, target 1080x1350. Render a SINGLE FULL-PAGE SCENE, never multiple panels. Warm ivory-white paper background, ample empty space, bold black clean Traditional Chinese headline typography, crisp thick charcoal outlines, polished flat color with gentle shading, selective burgundy, dusty blue, warm wood and muted mustard accents. Mood COMIC: visible awkward self-owning behavior, dry unimpressed cat, no sentimental treatment.
Reference image 1 is mandatory Roberto likeness reference: East Asian man with youthful broad rounded face, black side swept hair, slightly sleepy mischievous eyes, natural facial proportions recognizable as the supplied person. Chibi original theatrical clown: oversized round head, small body, charcoal-black collared short coat, gray zipper/vest/placket, tiny burgundy-red bow tie, two subtle small red triangle cheek marks. Not generic anime, not realistic, not Joker: no green hair, purple suit, scarred mouth or clown nose.
Reference image 2 is our OWN prior post only for character design, rendering, line weight and headline style, not its phone/sofa or composition. Keep black-and-white tuxedo cat with black ears/head/back, central white muzzle blaze, white chest and socks, amber half-lidded eyes, tiny pink nose. Both Roberto and cat must be visible.
Continuous setting: small family dining corner, sparse warm wooden dinner table, dusty-blue chair, burgundy electric rice cooker with open lid and ivory inner rice pot, white rice paddle, mother's small ivory bowl with thin blue rim. Supporting mother is a warm middle-aged East Asian woman, short dark bob with a few gray strands, muted dusty-blue cardigan and cream shirt. Do not stereotype or caricature age. Show mother as a composed person with clear refusal, not a clown.
Large headline in upper reserved ivory space, exact Traditional Chinese text only once. 90px safe margin minimum left/right/top. Can wrap a single sentence into two balanced headline rows. No speech bubbles or tiny extra words, no labels, page numbers, logo, watermark, Instagram UI. Headlines must not overlap any face. No other legible text. Clear hands, no extra fingers. One moment in one scene.
```

### Continuity prompt for pages 2–5

```text
Use case: illustration-story. Asset type: one page of a continuous five-page Taiwanese Instagram original editorial cartoon, portrait 4:5, target 1080x1350. Render a SINGLE FULL-PAGE SCENE, never multiple panels. Warm ivory-white paper background, ample empty space, bold black clean Traditional Chinese headline typography, crisp thick charcoal outlines, polished flat color with gentle shading, selective burgundy, dusty blue, warm wood and muted mustard accents. Mood COMIC: visible awkward self-owning behavior, dry unimpressed cat, no sentimental treatment.
Reference image 1 is mandatory Roberto likeness reference: East Asian man with youthful broad rounded face, black side swept hair, slightly sleepy mischievous eyes, natural facial proportions recognizable as the supplied person. Chibi original theatrical clown: oversized round head, small body, charcoal-black collared short coat, gray zipper/vest/placket, tiny burgundy-red bow tie, two subtle small red triangle cheek marks. Not generic anime, not realistic, not Joker: no green hair, purple suit, scarred mouth or clown nose.
Reference image 2 is the APPROVED PAGE ONE of this exact story. Match all three character faces, hair shapes, clothing, cat markings, rice cooker, table, bowl, paper color, rendering and headline style precisely. Change only scene acting and the specified headline for the requested next page. Do not repeat page one's text. Keep black-and-white tuxedo cat with black ears/head/back, central white muzzle blaze, white chest and socks, amber half-lidded eyes, tiny pink nose. Both Roberto and cat must be visible.
Continuous setting: small family dining corner, sparse warm wooden dinner table, dusty-blue chair, burgundy electric rice cooker with open lid and ivory inner rice pot, white rice paddle, mother's small ivory bowl with thin blue rim. Supporting mother is a warm middle-aged East Asian woman, short dark bob with a few gray strands, muted dusty-blue cardigan and cream shirt. Do not stereotype or caricature age. Show mother as a composed person with clear refusal, not a clown.
Large headline in upper reserved ivory space, exact Traditional Chinese text only once. 90px safe margin minimum left/right/top. Can wrap a single sentence into two balanced headline rows. No speech bubbles or tiny extra words, no labels, page numbers, logo, watermark, Instagram UI. Headlines must not overlap any face. No other legible text. Clear hands, no extra fingers. One moment in one scene.
```

### Page 1 scene prompt

```text
PAGE 1. Medium close framing, generous room for face, hands, rice paddle, bowl and cat expression. Roberto on left earnestly and shamelessly leaning forward, in his right hand a white rice paddle holding a LITTLE white rice poised to add to mother's bowl at center. With his left fingers he draws the blue-rimmed bowl toward him. Mother on right, torso and visible face, has one hand raised in a clear polite STOP and other hand resting over satisfied stomach; her mostly empty bowl is being pulled against her refusal. Tuxedo cat prominently seated on near corner of table, side-eyeing Roberto's hand, unamused. Cropped burgundy cooker behind hand provides cooking context but no clutter. Keep top header clear and all action inside canvas. The contradiction is serving more food despite visibly full mother. Exact headline: "我：媽飽了，照盛。" Do NOT show a storage container yet.
```

### Page 2 scene prompt

```text
PAGE 2. Same characters, table, clothing, palette and rendering as approved first page, not a repeat pose. Mother at right leans back and slides her blue-rimmed bowl rightward away from the rice; Roberto leans across from left and gently hooks its rim with his free left hand to slide it back towards his rice paddle. The bowl stays on table, not grabbed out of her hand. His paddle hovers with little rice. Small restrained motion curves show opposing directions, NO written symbols. Cat at near table corner watches the absurd bowl tug with eyes following hands. Cooker's open lid at rear left. Exact large headline at top, linebreak after comma allowed: "我：她把碗推開，我再拉回來。" No storage container.
```

### Page 3 scene prompt

```text
PAGE 3. Same scene continuous. Cat now leans forward beside bowl, one white paw planted between the bowl and Roberto's reaching hand, head tilted up in a dry skeptical question, mouth slightly open. Roberto freezes with rice paddle midair and looks at cat; his free hand has released bowl. Mother in background right sits calmly with palms resting flat on table, bowl remains in front of her. The intervention and shifted gaze are clear new acting, not zooming page 1. Keep props same size and location logic. Exact big headline: "貓：你還怕她餓？" No storage container.
```

### Page 4 scene prompt

```text
PAGE 4. Same family dining corner, framing a little wider but still one single scene. Roberto sheepishly hunches his shoulders and tilts the open burgundy rice cooker inner pot to reveal only a tiny spoonful of rice at bottom; his white paddle points at that remainder. A small CLEAN EMPTY transparent rectangular food storage container with muted blue lid has now been taken out onto table at left, clearly visible but mundane and unlabelled. His free hand hovers reluctantly toward container, embarrassed tiny crooked smile and a sweat bead. Mother keeps her bowl on her side at right, arms loosely folded, knowing neutral look. Cat peers into the nearly empty cooker with narrowed eyes. Exact large headline in top two balanced rows, no other words: "我：剩這一口，懶得再洗保鮮盒。" Do not put food into mother's bowl.
```

### Page 5 scene prompt

```text
PAGE 5. Final dry comic reversal, same room and character model. Cat prominently near center-right, one white paw calmly pushes the open EMPTY transparent food container toward Roberto, half-lidded amber stare directed at him, slight speaking mouth. Roberto at left stiffens caught-out, his rice paddle held sheepishly over the actual food container, no rice added yet, tight embarrassed crooked mouth and a single small sweat mark. Mother at right finally relaxes, holds her own blue-rimmed bowl close with a faint knowing smile; she remains a person, do not depict a literal human container or surreal transformation. Burgundy cooker behind Roberto. This resolves physical bowl battle without adding a second story. Large precise headline at top on two balanced lines: "貓：媽還兼差當免洗保鮮盒。" Lots of clean ivory around headline. Let cat's flat expression carry the strongest joke, no laugh effects.
```

## Production verification status

五張已生成並保存到指定 assets 檔名。使用 macOS sips 將完整畫面規格化為 1080×1350，不裁切文字或人物。主代理已逐張檢查繁中全文、角色、道具與連續性；獨立複核與檔案檢驗結果保存於本次 work/validation.json。

初稿第1、2、3、5頁的鍋口白飯量與第四頁「剩這一口」不連續；已用 image_gen 僅修正電鍋內白飯，保留手上飯匙、台詞、臉、手和構圖。修正輸入及來源記錄於 work/corrections_pages1to3.json、work/correction_page5.json；未選初稿保留在生成工具來源目錄，不列入五張交付。
