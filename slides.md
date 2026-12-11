---
theme: seriph
title: AI 在地震與火山的監測應用
exportFilename: 地震與火山-AI監測
download: true
transition: slide-left
aspectRatio: 16/9
canvasWidth: 1280
colorSchema: light
fonts:
  sans: Noto Sans,Noto Sans TC
  serif: Noto Serif,Noto Serif TC
  mono: Fira Code
layout: cover
background: /photos/cover.jpg
class: text-left
---

<div class="absolute inset-0" style="background: linear-gradient(90deg, #faf9f6 0%, #faf9f6e8 38%, #faf9f600 62%)"></div>

<div class="cover-wrap relative z-10 max-w-[560px] ml-4">
  <div class="eyebrow">AI × EARTH SCIENCE</div>

  <h1 class="!mt-6">AI 在地震與火山的<br>監測應用</h1>

  <p class="sub !text-2xl !mt-2 font-bold"><TypeIn>辨識、預警與防災的真實界線</TypeIn></p>

  <div class="team !mt-8 !text-lg">組員：阮紫瑄、杜沛璇、許洛禕</div>
</div>

<Credit>AI-generated image (gpt-image-2)</Credit>

---

# 報告目錄

<Stagger class="toc grid grid-cols-2 gap-8">
<div class="card">
<h3>地震篇</h3>

1. 地震原理
2. 預警 vs. 預測
3. 確定性預測的限制
4. 機率性預測＋例子
5. ETAS
6. CL-ETAS
7. 優缺點

</div>
<div class="card" style="background:#eaf4fc">
<h3 style="color:#2b6cb0">火山篇</h3>

1. 火山原理
2. 預警 vs. 預測
3. 確定性預測的限制
4. 機率性預測＋例子
5. 傳統模型 vs. 深度學習
6. 致命盲區＋改良
7. 優缺點
8. 心得

</div>
</Stagger>

---
layout: default
---

<div class="grid grid-cols-[1fr_1.25fr] gap-10 items-center h-full">
<div>
  <div class="part-no">PART 01</div>
  <h1 class="!text-5xl !mt-4">地震</h1>
  <p class="!text-xl text-[#6b6860]">地震原理、預警、餘震預報與模型檢定</p>
</div>
<Pic src="/photos/part01.jpg" motion="kenburns" class="h-[460px]" />
</div>

<Credit>AI-generated image (gpt-image-2)</Credit>

---

# 地震原理

<div class="grid grid-cols-[1fr_1.15fr] gap-10 items-center">
<div class="card">
  <div class="kpi">彈性回跳</div>
  <v-clicks>
  <div class="line"><p>岩層因板塊運動累積彈性應變能</p></div>
  <div class="line"><p>應力超過岩石強度時沿斷層破裂</p></div>
  <div class="line"><p>P 波、S 波與表面波引起地表搖晃</p></div>
  </v-clicks>
</div>
<FaultRupture top="應變能累積" mid="斷層破裂" bottom="P／S／表面波" />
</div>

---

# 預警 vs. 預測

<div class="grid grid-cols-[1fr_400px] gap-8 items-start">
<div>
  <div class="grid grid-cols-2 gap-5">
    <div class="card">
      <h3>預警</h3>
      <p>地震發生後，以初期 P 波推估震度與 PGV</p>
    </div>
    <div class="card alt">
      <h3 style="color:#6b6860">預測</h3>
      <p>事前精確知道何時、何地、多少規模</p>
    </div>
  </div>
  <div class="claim mt-6"><span v-mark="{ type: 'highlight', color: '#facc1559', multiline: true }">預警搶的是地震發生後的秒數</span></div>
</div>
<Pic src="/photos/warning.jpg" motion="kenburns" class="h-[330px]" />
</div>

<Credit>AI-generated image (gpt-image-2)</Credit>

---

# 確定性預測的限制

<div class="grid grid-cols-[1fr_420px] gap-8 items-center">
<div>
  <Stagger class="flex flex-col gap-3">
    <div class="card !py-3"><p>地下斷層摩擦、岩石破裂與應力累積難以直接觀測</p></div>
    <div class="card !py-3"><p>地下水位、氡氣、電磁變化不一定出現於每次大地震前</p></div>
    <div class="card !py-3"><p>規模在破裂展開時才決定，地震沒有固定週期</p></div>
  </Stagger>
  <div class="claim mt-5 !text-xl">沒有唯一前兆</div>
</div>
<Pic src="/photos/limits.jpg" motion="kenburns" class="h-[360px]" />
</div>

<Credit>AI-generated image (gpt-image-2)</Credit>

---

# 預警 ≠ 預測

<div class="card mt-2">
  <div class="kpi">P 波剛抵達</div>
  <Seismogram />
</div>

<v-clicks>
<div class="line mt-5"><p class="!text-xl">AI 才開始推估震源參數與區域震度</p></div>
<div class="line"><p class="!text-xl"><span v-mark="{ type: 'underline', color: '#c85a32', multiline: true }">能爭取數秒，不代表能預知地震何時發生</span></p></div>
</v-clicks>

---

# 機率性預測＋例子

<div class="grid grid-cols-[1fr_460px] gap-8 items-center">
<div class="card">
  <div class="kpi">Forecasting</div>
  <v-clicks>
  <div class="line"><p>未來 1 天、1 週、1 個月內發生規模 5 以上餘震的機率</p></div>
  <div class="line"><p>美國本土規模 5.0 以上地震後，由作業化系統發布餘震機率</p></div>
  </v-clicks>
</div>
<Pic src="/photos/forecast.jpg" motion="reveal" class="h-[320px]" />
</div>

<Credit>AI-generated image (gpt-image-2)</Credit>

---

# 古登堡—里希特定律

<div class="fig h-[400px] mt-6">
  <img :src="$asset('/figures/image3.png')" class="w-[85%]" />
</div>

---

# 修正大森法則

<div class="fig h-[400px] mt-6">
  <img :src="$asset('/figures/image12.png')" class="h-[300px]" />
</div>

---

# 傳統 ETAS vs. 加入 AI 的 CL-ETAS

<div class="grid grid-cols-[1fr_1fr_380px] gap-6 items-stretch">
<div class="card">
  <h3>ETAS</h3>
  <div class="line"><p>只吃歷史地震目錄</p></div>
  <div class="line"><p>內建規模與餘震時間衰減規律</p></div>
</div>
<div class="card alt">
  <h3>CL-ETAS</h3>
  <div class="line"><p>ETAS 提供物理底稿</p></div>
  <div class="line"><p>ConvLSTM 融合活動斷層特徵</p></div>
</div>
<div class="fig">
  <img :src="$asset('/figures/image6.png')" class="max-h-[340px]" />
</div>
</div>

---

# 階段 1/7～7/7

<Stagger class="grid grid-cols-4 gap-9 mt-4" :step="180">
  <div class="step"><b>1</b><span>抓取 USGS</span><em>880 筆</em></div>
  <div class="step"><b>2–4</b><span>ETAS 擬合</span><em>網格＋斷層</em></div>
  <div class="step"><b>5</b><span>ConvLSTM 訓練</span><em>504 樣本</em></div>
  <div class="step"><b>6–7</b><span>pyCSEP 評估</span><em>匯出報表</em></div>
</Stagger>

<div class="fig mt-8 !p-2 !bg-[#1e1e1e]">
  <img :src="$asset('/figures/image8.png')" class="h-[120px]" />
</div>

---

# 傳統 ETAS vs. CL-ETAS 熱區對比

<div class="fig h-[440px] flex-col">
  <img :src="$asset('/figures/image11.png')" class="h-[380px]" />
  <div class="grid grid-cols-2 w-full text-center font-bold text-lg mt-1">
    <div class="text-[#c85a32]">傳統 ETAS</div>
    <div class="text-[#c85a32]">CL-ETAS</div>
  </div>
</div>

---

# 為何使用 pyCSEP？

<div class="grid grid-cols-[1fr_440px] gap-8 items-center">
<div>
  <Stagger class="flex flex-col gap-3">
    <div class="card !py-3"><p><b>N-test</b>：餘震數量是否低估或高估</p></div>
    <div class="card !py-3"><p><b>S-test</b>：預測熱區是否落在實際餘震空間</p></div>
    <div class="card !py-3"><p><b>M-test</b>：規模分布是否符合 Gutenberg–Richter</p></div>
  </Stagger>
  <div class="claim mt-5 !text-xl">拆解模型盲點</div>
</div>
<Pic src="/photos/pycsep.jpg" motion="kenburns" class="h-[320px]" />
</div>

<Credit>AI-generated image (gpt-image-2)</Credit>

---

# N-test：觀測 65 次，模型嚴重低估

<div class="fig h-[420px] relative !justify-start !pl-8">
  <img :src="$asset('/figures/image4.png')" class="w-[76%]" />
  <div class="tag"><b><CountUp>觀測 65</CountUp></b><span>N-test 未通過</span></div>
</div>

---

# S-test：空間熱區成功定位台灣中部

<div class="fig h-[450px]">
  <img :src="$asset('/figures/image2.png')" class="h-[420px]" />
</div>

---

# M-test：規模分布通過檢定

<div class="fig h-[300px] mt-10">
  <img :src="$asset('/figures/image7.png')" class="w-[95%]" />
</div>

---

# 921 回測：加入 AI 後表現如何？

<div class="grid grid-cols-2 gap-8 mt-4">
<div class="card">
  <h3>優勢</h3>
  <v-clicks>
  <div class="line"><p>融合活動斷層特徵</p></div>
  <div class="line"><p>熱區往外圓滑，不只集中震央</p></div>
  </v-clicks>
</div>
<div class="card alt">
  <h3 style="color:#6b6860">限制</h3>
  <v-clicks>
  <div class="line"><p>極端強震峰值被削平</p></div>
  <div class="line"><p>N-test 低估比傳統模型更明顯</p></div>
  </v-clicks>
</div>
</div>

---

# 優缺點

<div class="grid grid-cols-2 gap-8 mt-4">
<div class="card">
  <h3>傳統模型</h3>
  <div class="line"><p>快速、可解釋、容易部署</p></div>
  <div class="line"><p>不能直接把斷層幾何納入運算</p></div>
</div>
<div class="card alt">
  <h3>深度學習</h3>
  <div class="line"><p>能融合斷層與多維特徵</p></div>
  <div class="line"><p>小樣本與極端外推仍容易失效</p></div>
</div>
</div>

---
class: volcano
---

<div class="grid grid-cols-[1fr_1.25fr] gap-10 items-center h-full">
<div>
  <div class="part-no">PART 02</div>
  <h1 class="!text-5xl !mt-4">火山</h1>
  <p class="!text-xl text-[#6b6860]">火山原理、監測案例、VOISS-Net 與防災決策</p>
</div>
<Pic src="/photos/part02.jpg" motion="kenburns" class="h-[460px]" />
</div>

<Credit>AI-generated image (gpt-image-2)</Credit>

---
class: volcano
---

# 火山原理＋議題背景口頭講

<div class="grid grid-cols-[1fr_560px] gap-7 items-center">
<div class="card">
  <div class="kpi">多重訊號</div>
  <v-clicks>
  <div class="line"><p>隱沒帶、張裂帶或熱點可形成岩漿</p></div>
  <div class="line"><p>監測次聲波、地震、地表變形、氣體與衛星影像</p></div>
  <div class="line"><p>臺灣大屯火山群的小油坑可觀測多種資料</p></div>
  </v-clicks>
</div>
<div class="fig !p-2">
  <img :src="$asset('/figures/image2-2.png')" class="max-h-[420px]" />
</div>
</div>

---
class: volcano
---

# 次聲波與地表變形原理

<div class="grid grid-cols-[1fr_440px] gap-8 items-center">
<div class="flex flex-col gap-4">
  <div class="card">
    <h3>次聲波</h3>
    <div class="line"><p>蒸氣或氣體穿過裂縫推動空氣</p></div>
    <div class="line"><p>頻率低於 20 Hz，人耳通常聽不到</p></div>
  </div>
  <div class="card alt">
    <h3>地表變形</h3>
    <div class="line"><p>地下物質或壓力變化可造成隆起或下沉</p></div>
    <div class="line"><p>Sentinel-1 雷達比對可量到位移</p></div>
  </div>
</div>
<Pic src="/photos/infrasound.jpg" motion="kenburns" class="h-[340px]" />
</div>

<Credit>AI-generated image (gpt-image-2)</Credit>

---
class: volcano
---

# 為甚麼選 VOISS-Net？

<div class="grid grid-cols-[1fr_480px] gap-8 items-center">
<div class="card">
  <div class="kpi">3 層 CNN</div>
  <v-clicks>
  <div class="line"><p>專門把地震波轉成 2D 時頻圖</p></div>
  <div class="line"><p>架構輕量，適合連續監測與跨火山泛化</p></div>
  <div class="line"><p>快速將長時間波形分成 7 類訊號</p></div>
  </v-clicks>
</div>
<Pic src="/photos/voissnet.jpg" motion="reveal" class="h-[320px]" />
</div>

<Credit>AI-generated image (gpt-image-2)</Credit>

---
class: volcano
---

# 傳統火山觀測 vs. VOISS-Net

<div class="grid grid-cols-2 gap-8 mt-4">
<div class="card">
  <h3>傳統模型</h3>
  <div class="line"><p>多感測器整合地震、GPS、衛星、氣體與次聲波</p></div>
  <div class="line"><p>專家肉眼判讀或振幅門檻</p></div>
</div>
<div class="card alt">
  <h3>VOISS-Net</h3>
  <div class="line"><p>主要輸入地震波形</p></div>
  <div class="line"><p>CNN 自動提取特徵，直接輸出 7 類</p></div>
</div>
</div>

---
class: volcano
---

# VOISS-Net 三個步驟

<Stagger class="grid grid-cols-3 gap-12 mt-10 px-6" :step="200">
  <div class="step !py-10"><b>1</b><span>2 分鐘波形</span></div>
  <div class="step !py-10"><b>2</b><span>傅立葉轉時頻圖</span></div>
  <div class="step !py-10"><b>3</b><span>3 層 CNN 分 7 類</span></div>
</Stagger>

---
class: volcano
---

# VOISS-Net 混淆矩陣：Explosion 漏報約 25%

<div class="fig h-[450px] relative">
  <img :src="$asset('/figures/image10.png')" class="h-[430px]" />
  <div class="tag"><b><CountUp>25% 漏報</CountUp></b><span>Explosion Recall 75.41%</span></div>
</div>

---
class: volcano
---

# 七類訊號與爆發列放大

<div class="fig h-[450px]">
  <img :src="$asset('/figures/image3-2.png')" class="w-[95%]" />
</div>

---
class: volcano
---

# F1-score 分類表現

<div class="fig h-[330px] mt-10">
  <img :src="$asset('/figures/image14.png')" class="w-[95%]" />
</div>

---
class: volcano
---

# 為甚麼 AI 會預測錯？

<div class="grid grid-cols-[1fr_460px] gap-8 items-center">
<div class="card">
  <div class="kpi">時頻特徵相似</div>
  <v-clicks>
  <div class="line"><p>Explosion <span v-mark.circle.orange>12.4%</span> 被誤判成 Broadband Tremor</p></div>
  <div class="line"><p>另有 <span v-mark.circle.orange>7.4%</span> 被誤判成 Long Period</p></div>
  <div class="line"><p>單靠地震波不容易區分所有爆發與震顫</p></div>
  </v-clicks>
</div>
<Pic src="/photos/confusion.jpg" motion="reveal" class="h-[310px]" />
</div>

<Credit>AI-generated image (gpt-image-2)</Credit>

---
class: volcano
---

# 致命盲區＋改良

<div class="grid grid-cols-2 gap-8 mt-4">
<div class="card">
  <h3>單一模型盲區</h3>
  <div class="line"><p>爆發召回率 <span v-mark="{ type: 'highlight', color: '#facc1559' }">75.41%</span>，約四分之一漏報</p></div>
  <div class="line"><p>次聲波與衛星資料可互補</p></div>
</div>
<div class="card alt">
  <h3>改良方向</h3>
  <v-clicks>
  <div class="line"><p>三類風險機率加總警戒</p></div>
  <div class="line"><p>結合次聲波模型交叉比對</p></div>
  </v-clicks>
</div>
</div>

---
class: volcano
---

# 優缺點

<div class="grid grid-cols-2 gap-8 mt-4">
<div class="card">
  <h3>優點</h3>
  <div class="line"><p>快速篩選大量時頻圖與衛星影像</p></div>
  <div class="line"><p>協助分類構造地震、雜訊與震顫</p></div>
</div>
<div class="card alt">
  <h3>缺點</h3>
  <div class="line"><p>可能漏判或誤判</p></div>
  <div class="line"><p>實際噴發樣本不足，mAP 不等於預測成功率</p></div>
</div>
</div>

---
class: volcano
---

# Sentinel-1 InSAR：AI 篩選、專家評審

<div class="fig h-[460px]">
  <img :src="$asset('/figures/image13.png')" class="h-[440px]" />
</div>

---
class: volcano
---

# Pavlof 火山案例

<div class="grid grid-cols-[1fr_500px] gap-8 items-center">
<div class="card">
  <div class="kpi"><CountUp>493 天</CountUp></div>
  <v-clicks>
  <div class="line"><p>2021–2022 長期噴發，分鐘級解析捕捉爆發脈衝</p></div>
  <div class="line"><p>地震、次聲波、衛星與攝影機互相補充盲區</p></div>
  <div class="line"><p>聯網投票成功過濾單一感測器誤報</p></div>
  </v-clicks>
</div>
<div class="relative">
  <Pic src="/photos/pavlof.jpg" motion="kenburns" class="h-[340px]" />
  <Particles kind="smoke" :count="4" class="absolute left-[44%] top-[6%] w-[30%] h-[40%]" />
</div>
</div>

<Credit>Pavlof Volcano, 2007 · Kristine Sowl / USFWSAlaska (Public domain), via Wikimedia Commons</Credit>

---

# 心得綜整

<div class="grid grid-cols-[1fr_440px] gap-8 items-center">
<div class="card">
  <div class="kpi !text-3xl">可靠性取決於資料與測試</div>
  <v-clicks>
  <div class="line"><p>強震回測中加入 AI 仍需確認改善或退步</p></div>
  <div class="line"><p>mAP 0.898 衡量訊號辨識，不是噴發預測</p></div>
  <div class="line"><p><span v-mark="{ type: 'highlight', color: '#facc1559', multiline: true }">AI 最實際的價值是讓科學家更早注意到變化</span></p></div>
  </v-clicks>
</div>
<Pic src="/photos/reflection.jpg" motion="kenburns" class="h-[330px]" />
</div>

<Credit>AI-generated image (gpt-image-2)</Credit>

---

# 觀眾互動問題

<div class="grid grid-cols-[1fr_480px] gap-8 items-center">
<div class="card">
  <div class="kpi !text-[1.7rem]">救援資源有限時，AI 準確率是否足以決策？</div>
  <v-clicks>
  <div class="line"><p>A 區 100 人受困；B 區 5 人受困</p></div>
  <div class="line"><p>AI 預測 B 區強震機率較高</p></div>
  <div class="line"><p class="!text-xl font-bold">你會優先救哪一區？為什麼？</p></div>
  </v-clicks>
</div>
<Pic src="/photos/dilemma.jpg" motion="kenburns" class="h-[330px]" />
</div>

<Credit>AI-generated image (gpt-image-2)</Credit>

---
layout: default
---

# 參考文獻與資料來源

<div class="grid grid-cols-[1fr_340px] gap-8 items-start">
<div class="card refs">
  <p>Chan et al. (2026), TT-SAM, JGR: Solid Earth</p>
  <p>國家地震工程研究中心，《113 年度成果報告》頁 109–112</p>
  <p>Biggs et al. (2022), Sentinel-1 火山變形，Bulletin of Volcanology</p>
  <p>Tan & Fee (2025), VOISS-Net</p>
  <p>USGS／GNS／INGV；pyCSEP；GitHub.ETAS；地質雲；scikit-learn；ObsPy；EarthScope</p>
</div>
<div class="flex flex-col gap-4 items-center">
  <Pic src="/photos/closing.jpg" motion="kenburns" class="h-[220px] w-full" />
  <img :src="$asset('/qr.svg')" class="w-24 rounded bg-white p-1 shadow" />
</div>
</div>

<Credit>AI-generated image (gpt-image-2)</Credit>
