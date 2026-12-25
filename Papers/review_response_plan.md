# Paper 171: রিভিউয়ারদের মন্তব্য ও সমাধানের পরিকল্পনা

২৩ ডিসেম্বর ২০২৬

## সারসংক্ষেপ

পেপারটা (ID 171, NSysS 2026) reject হয়েছে। দুই রিভিউয়ারের মূল আপত্তি একটাই: আমাদের routing rule station-এর queueing কমায়, কিন্তু রোগীর মোট diagnostic সময় ৫.০% বাড়িয়ে দেয় (29.94 থেকে 31.44 min)। তাই প্রস্তাবিত পদ্ধতিটা মূল metric-এ হেরে যাচ্ছে।

| | Reviewer 1 | Reviewer 2 |
| --- | --- | --- |
| Technical Contribution | Average | Incremental |
| Novelty and Originality | Average | Average |
| Writing Quality | Good | Good |
| Overall | Weak Accept | Weak Reject |

লেখা নিয়ে দুজনেই সন্তুষ্ট। দুর্বলতা contribution-এ। R1-এর দুটো পরামর্শ আমাদের পেপারের Future Work-এ আগে থেকেই লেখা ছিল, সময়ের অভাবে করা হয়নি। তাই সেগুলো এখন সরাসরি করা যায়।

## Reviewer 1 (Weak Accept)

**শক্তি:** বাস্তব সমস্যা নিয়ে কাজ; scheduling strategy, demand ও staffing জুড়ে অনেক simulation চালানো হয়েছে, যাতে tradeoff বোঝা যায়।

### R1-a: Diagnostic station-এর utilization কম

> "In the main scenario the diagnostic stations have low utilisation. Results under higher diagnostic demand would help establish when congestion-aware routing is beneficial or harmful."

**সমস্যা:** মূল scenario-তে station utilization মাত্র 14–19%। Station queueing পুরো diagnostic stage-এর মাত্র 1.70%। তাই congestion-aware routing-এর লাভ দেখানোর সুযোগই প্রায় নেই।

**সমাধান: diagnostic stress sweep।** Station-এর load ধাপে ধাপে বাড়িয়ে utilization প্রায় 20% থেকে 80% পর্যন্ত নেওয়া, আর প্রতিটা ধাপে routing rule-গুলো তুলনা করা। Load বাড়ানোর তিনটা উপায়:

- প্রতিটা station-এর processing time τⱼ একটা factor (1×, 2×, 3×, 4×) দিয়ে গুণ করা
- Exam-এর probability (0.60 এবং modality probability) বাড়ানো
- কোনো একটা modality-কে (যেমন CT) bottleneck বানানো

শুধু arrival rate বাড়ালে হবে না। Physician-রাই bottleneck (utilization প্রায় 86%), তাই রোগী বাড়লে physician queue লম্বা হয়, station-এ আসার হার বাড়ে না। এটা আমরা আগের sensitivity analysis-এই দেখেছি।

**ফলাফল:** একটা break-even চিত্র পাওয়া যাবে, কোন utilization-এর পর congestion-aware routing লাভজনক হয়। R1 ঠিক এটাই চেয়েছেন।

### R1-b: Reporting delay মাথায় রাখে এমন routing rule-এর সাথে তুলনা নেই

> "As reporting delays appeared to be an important factor it would have been better to compare against a basic routing strategy that takes into account workload and reporting delay."

**সমস্যা:** আমাদের rule `argmin nⱼ(t)·τⱼ` reporting delay δⱼ একদমই দেখে না। ফলে long-δ টেস্ট শেষে চলে যায় আর রিপোর্টগুলো একসাথে চলতে (overlap হতে) পারে না।

**গুরুত্বপূর্ণ পর্যবেক্ষণ:** Queue না থাকলে Lv et al.-এর fixed order (বেশি δ আগে) আসলে optimal। এটা single-machine scheduling-এর Jackson's rule: `1 || max(Cⱼ + qⱼ)`-কে delivery time-এর descending order minimize করে। তাই আমাদের rule হারবে, এটা তাত্ত্বিকভাবেই প্রত্যাশিত।

**সমাধান: delay-aware routing rule।** প্রতিটা সম্ভাব্য পরের টেস্ট j-এর জন্য হিসাব করা হবে, j আগে করলে সব রিপোর্ট কখন হাতে আসবে। ধরা হবে j-এর আনুমানিক অপেক্ষা nⱼτⱼ, আর বাকি টেস্টগুলো δ-descending order-এ হবে। যেখানে শেষ রিপোর্ট আসার সময় সবচেয়ে কম, সেটাই বেছে নেওয়া হবে:

```
j* = argmin_{j ∈ R_i(t)}  Ĉ_i(j)
Ĉ_i(j) = j পরের টেস্ট হলে রোগী i-এর সব রিপোর্ট হাতে আসার আনুমানিক সময়
```

- Queue খালি থাকলে এটা নিজে থেকেই fixed order-এর মতো চলবে।
- কোনো station জ্যাম থাকলে সেটা এড়িয়ে যাবে।
- এর সাথে একটা সহজ heuristic-ও তুলনায় রাখা যায়, যেমন `argmin (nⱼτⱼ − δⱼ)`।

তাহলে তুলনা হবে তিনটা বা চারটা rule-এর মধ্যে: fixed, congestion-only (বর্তমান), δ-aware heuristic, আর lookahead। এটা R1-b আর R2-এর ২ ও ৩ নম্বর পয়েন্টের সরাসরি জবাব।

## Reviewer 2 (Weak Reject)

**শক্তি:** পদ্ধতি ও mathematical model পরিষ্কারভাবে লেখা; সমস্যাটা গুরুত্বপূর্ণ; extension-টা সহজ ও বোঝা যায়; paired replication সহ experiment-এর কাঠামো ভালো।

### R2-1: অনেক parameter ধরে নেওয়া

> "Too many parameters are assumed. This can vary a lot depending on the hospital location, demographics, neighborhoods, countries, etc."

**সমস্যা:** রিভিউয়ার ভেবেছেন parameter-গুলো আমাদের বানানো। আসলে arrival rate, triage ratio, staffing, consultation time, exam probability, τⱼ, δⱼ সবই Lv et al.-এর হাসপাতালের ডেটা থেকে নেওয়া। পেপারে এটা যথেষ্ট স্পষ্ট ছিল না।

**সমাধান:**

- Methodology-তে একটা parameter table দেওয়া, যেখানে প্রতিটা parameter-এর উৎস লেখা থাকবে: "Lv et al. (data)" নাকি "আমাদের assumption"।
- যেগুলো সত্যিই assumption (station capacity = 1, SL bound 0.90, truncated exponential, warm-up নেই), সেগুলোর ওপর ছোট sensitivity analysis।
- Diagnostic stress sweep (R1-a) আর আগের demand ও staffing sweep দেখায় যে ফলাফল কোন অবস্থায় টেকে। এটা "অন্য হাসপাতালে কী হবে" প্রশ্নের আংশিক জবাব।

### R2-2: উন্নতি সামান্য, আর এই অংশটাই কেন optimize করা হলো তা পরিষ্কার নয়

> "The overall improvement appears modest. … it is unclear whether shorter diagnostic waits translate into a better patient experience or improved clinical outcomes."

### R2-3: Queueing কমে, কিন্তু মোট diagnostic সময় বাড়ে

> "The method reduces the diagnostic queueing delay, but it increases the overall diagnostic time. … isn't the diagnostic time more important than the queueing delay?"

**সমস্যা (R2-2 ও R2-3 একসাথে):** Reject-এর মূল কারণ এটাই, আর রিভিউয়ারের কথা ঠিক। রোগীর কাছে গুরুত্বপূর্ণ হলো সব রিপোর্ট কখন হাতে আসে, লাইনে কত মিনিট দাঁড়িয়েছে সেটা না। আমাদের পেপার নিজেই দেখিয়েছে rule-টা এই আসল metric-এ খারাপ করে।

**সমাধান:**

- **Optimization-এর লক্ষ্য বদলানো:** queueing না কমিয়ে "সব রিপোর্ট পাওয়ার সময়" (diagnostic completion time) কমানো। এটাই R1-b-র delay-aware lookahead rule।
- **Framing বদলানো:** বর্তমান ফলাফলটা (শুধু congestion দেখলে diagnostic সময় বাড়ে) পেপারের motivation হবে, মূল contribution না। নতুন গল্প: "শুধু local congestion দেখে routing করলে উল্টো ফল হয়; reporting delay দেখলে দুটো সুবিধাই পাওয়া যায়।"
- **Headline metric:** মূল ফলাফল হবে diagnostic completion time আর length of stay। Station queueing থাকবে শুধু ব্যাখ্যার জন্য।

### R2-4: রোগীর অভিজ্ঞতা বা clinical outcome-এর সাথে যোগসূত্র নেই

> "…it's not clear how the observed changes translate to patient experience or outcomes (e.g., time-to-decision, time-to-treatment, left-without-being-seen risk)."

**সমাধান:** Simulation-এ সব timestamp আগে থেকেই আছে। নতুন metric যোগ করতে শুধু হিসাব লাগবে:

| Metric | সংজ্ঞা |
| --- | --- |
| Length of stay (LOS) | আসা থেকে ছুটি পর্যন্ত মোট সময় |
| Time-to-decision | আসা থেকে follow-up consultation শুরু পর্যন্ত (ডাক্তার সিদ্ধান্ত নেন যখন) |
| Diagnostic completion time | Diagnostic-এ ঢোকা থেকে শেষ রিপোর্ট পর্যন্ত |
| LWBS proxy | অপেক্ষা একটা সীমা (যেমন 4 ঘণ্টা) পার হওয়া রোগীর অনুপাত |

LWBS (left without being seen) সরাসরি model করতে হলে balking বা reneging যোগ করতে হবে। এটা optional, শুধু সময় থাকলে।

### R2-5: বাস্তবে deployment নেই

> "This paper is simulation-based, it would be great if they could show some real-world deployment and their impacts."

**সমাধান:** এই প্রজেক্টের সময় ও সম্পদে বাস্তব deployment সম্ভব নয়। Limitations অংশে সৎভাবে লেখা হবে। সাথে বলা হবে যে DES হলো বাস্তবে প্রয়োগের আগে ঝুঁকিহীনভাবে policy যাচাইয়ের প্রচলিত পদ্ধতি, আর base model-টা একটা সত্যিকারের হাসপাতালের ডেটায় দাঁড়ানো।

## পেপারের Future Work: এখন কী করা যায়

স্যার যেমন বলেছেন, Future Work-এর অনেকগুলো জিনিস সরাসরি রিভিউয়ারদের আপত্তির জবাব। কোডে প্রয়োজনীয় কাঠামো আগে থেকেই আছে, তাই বেশিরভাগই বাস্তবায়নযোগ্য।

| Future Work-এ যা লেখা ছিল | কোন রিভিউ পয়েন্ট | এখন করা যায়? |
| --- | --- | --- |
| Workload আর reporting delay একসাথে দেখে এমন routing rule | R1-b, R2-2, R2-3 | হ্যাঁ, সর্বোচ্চ অগ্রাধিকার |
| Diagnostic capacity, examination duration ও testing demand বদলানো | R1-a, R2-1 | হ্যাঁ |
| Arrival rate কমানো ও বাড়ানো, staffing কমানো ও বাড়ানো | R2-1 | হ্যাঁ; staffing এখন শুধু বাড়ানো হয়, কমানোর অপশন যোগ করতে হবে |
| Routing rule আর SBP threshold-এর joint optimization | R2-2 | হ্যাঁ, নতুন rule-এর জন্য grid search আবার চালালেই হবে |
| আলাদা random-number stream (CRN) ও Welch's warm-up | সরাসরি কেউ বলেননি | হ্যাঁ, তবে কম অগ্রাধিকার; পেপারের মান বাড়াবে |
| Conditional test, আরও triage level, ward-bed সীমাবদ্ধতা | সরাসরি কেউ বলেননি | না, এবার নয়; model-এ বড় পরিবর্তন লাগবে |

## Future Work: প্রতিটা কাজ কীভাবে করা যায়

নিচে পেপারের Future Work আর Limitations অংশের প্রতিটা জিনিসের জন্য লেখা আছে: কী করতে হবে, কোডের কোথায় হাত দিতে হবে, কোন experiment চালাতে হবে, আর কতটা কষ্ট। সব কোডের রেফারেন্স `ed_simulation.py` আর `experiments.py`-এর।

### ০. আগে ঠিক করতে হবে: একই seed-এ একই রোগী পাওয়া যায় না (common random numbers)

পেপারের Section 2.3-এ লেখা আছে, একই seed দিলে দুই model-এ "the same patient arrivals and the same sets of diagnostic examinations" পাওয়া যায়। **যাচাই করে দেখা গেছে, কথাটা সত্য নয়।** SBP (3.3, 9.0), seed 1234 দিয়ে এক সপ্তাহ চালালে:

| | Fixed order | Congestion-aware |
| --- | --- | --- |
| মোট আগত রোগী | 2281 | 2198 |
| প্রথম যে রোগী থেকে আলাদা | — | ১৭তম আগমন |

**কারণ:** পুরো simulation একটাই global `np.random` stream থেকে random number নেয়। Arrival, triage level, consultation time, exam দরকার কি না, কোন exam লাগবে, সব। Routing rule বদলালে event-গুলোর সময়ক্রম বদলে যায়, ফলে random number-গুলো অন্য ক্রমে খরচ হয়। প্রথম পার্থক্যের পর থেকে দুই model আসলে আলাদা রোগী দেখে।

**প্রভাব:** Paired t-test ভুল নয়, তবে pairing প্রায় কোনো কাজে আসছে না, তাই test-এর শক্তি কম। আর "একই রোগী" দাবিটা পেপার থেকে বাদ দিতে বা ঠিক করতে হবে। পরের submission-এর আগে এটা অবশ্যই ঠিক করা দরকার।

**কীভাবে ঠিক করা যায়:** রোগী আসার মুহূর্তেই তার সব random বৈশিষ্ট্য আগে থেকে ঠিক করে `Patient`-এ রেখে দেওয়া। প্রতিটা উৎসের জন্য আলাদা stream:

```python
ss = np.random.SeedSequence(seed)
rng_arr, rng_level, rng_init, rng_exam, rng_follow = [
    np.random.default_rng(s) for s in ss.spawn(5)]

# arrival_process-এ, নতুন রোগী তৈরির সময়:
p.level        = 3 if rng_level.random() < P_LEVEL3 else 4
p.init_service = sample_trunc_exp(..., rng_init)
p.needs_exam   = rng_exam.random() < P_ANY_EXAM
p.exam_set     = [...]                      # rng_exam থেকে
p.follow_service = sample_trunc_exp(..., rng_follow)
```

`_serve` আর `_exam_process` তখন আর নতুন random number টানবে না, শুধু `p`-এর আগে থেকে রাখা মানগুলো ব্যবহার করবে। Arrival-এর সময়গুলোও `rng_arr` থেকে আসবে, যেটা অন্য কিছু ছোঁয় না।

**যাচাই:** একই seed-এ দুই model চালিয়ে আগমনের সময়, triage level আর exam set হুবহু মিলছে কি না দেখা। এর জন্য scratch স্ক্রিপ্টটা আবার ব্যবহার করা যায়।

**কষ্ট:** কম থেকে মাঝারি (আধা দিন)। তবে এরপর আগের সব সংখ্যা আবার চালাতে হবে, কারণ random stream বদলে যাচ্ছে।

### ১. Workload আর reporting delay একসাথে দেখে এমন routing rule

**কোডে যা আছে:** Delay-গুলো `EXAM_PARAMS`-এ আছে: lab 20, X-ray 30, CT 30, ultrasound 0 min। Routing হয় `Dispatcher._exam_process`-এ, `exam_order_policy` দিয়ে বেছে নেওয়া (`"paper"` বা `"shortest_wait"`)।

**তিনটা নতুন অপশন যোগ করা যায়:**

| Policy নাম | নিয়ম | ধারণা |
| --- | --- | --- |
| `"delay_first_tiebreak"` | আগে δ বড়টা; δ সমান হলে (X-ray বনাম CT) যার queue ছোট | সবচেয়ে সহজ, fixed order-এর প্রায় কাছাকাছি |
| `"weighted"` | `argmin (nⱼτⱼ − α·δⱼ)` | α = 0 হলে বর্তমান rule, α বড় হলে fixed order; α tune করা যায় |
| `"lookahead"` | যে j আগে নিলে সব রিপোর্ট সবচেয়ে আগে আসে | নিচে বিস্তারিত |

**Lookahead-এর হিসাব:** রোগী i-এর বাকি টেস্টের সেট R। প্রতিটা প্রার্থী j-এর জন্য:

1. `t = now + nⱼτⱼ + τⱼ`। এটা j শেষ হওয়ার আনুমানিক সময়; j-এর রিপোর্ট আসবে `t + δⱼ`-তে।
2. বাকি টেস্টগুলো δ-descending ক্রমে বসানো। প্রতিটা k-এর জন্য `t = max(t, now + nₖτₖ) + τₖ`, রিপোর্ট আসবে `t + δₖ`-তে।
3. `Ĉ(j)` = সব রিপোর্টের সময়ের মধ্যে সবচেয়ে বড়টা।
4. `j* = argmin Ĉ(j)`। সমান হলে বর্তমান tie-break ক্রম।

কোড মোটামুটি ২০–৩০ লাইন, `expected_wait` ফাংশনের পাশেই বসবে। Queue খালি থাকলে এটা নিজে থেকেই fixed order দেয়, তাই নিম্ন load-এ fixed-এর চেয়ে খারাপ হওয়ার কথা নয়।

**Experiment:** চারটা rule (fixed, congestion-only, weighted, lookahead) × তিনটা policy, ১০০ replication করে। মূল metric হবে diagnostic completion time (`exam_sojourn`, যা আগে থেকেই মাপা হয়), station queueing আর মোট wait।

**কষ্ট:** কম (এক দিন)। সবচেয়ে বেশি লাভ এখানেই।

### ২. আরও বিস্তৃত অবস্থায় যাচাই: bottleneck কখন physician থেকে station-এ সরে যায়

পেপারে লেখা ছিল: arrival rate বাড়ানো ও কমানো, staffing বাড়ানো ও কমানো, diagnostic capacity, examination duration আর testing demand বদলানো। প্রতিটার উপায়:

| কী বদলাবে | কোডে কীভাবে | বর্তমান অবস্থা |
| --- | --- | --- |
| Arrival rate | `sensitivity_arrival`-এ `factors_pct` বড় করা, যেমন −30% থেকে +30% | শুধু ±15% |
| Staffing কমানো | `sensitivity_staffing`-এর `scenarios`-এ (4,4,2), (4,5,3), (5,4,3) ইত্যাদি যোগ | এখন শুধু বাড়ানো হয় (S0–S6) |
| Diagnostic capacity | `run_simulation`-এ নতুন parameter `device_capacity={"ct": 2, ...}`, তারপর `simpy.Resource(env, capacity=...)` | সব station-এ capacity = 1 |
| Examination duration | নতুন parameter `duration_factor`, যা দিয়ে τⱼ গুণ হবে | স্থির |
| Testing demand | নতুন parameter `p_exam` আর modality probability-র একটা scale | 0.60 স্থির |

**একটা সতর্কতা:** `EXAM_PARAMS` module-level global। Multiprocessing-এ global বদলানো নিরাপদ নয় (CHANGELOG-এর ৪ নম্বর পয়েন্টের মতো একই সমস্যা)। তাই নতুন মানগুলো job dict-এর ভেতর দিয়ে `run_simulation` → `Dispatcher`-এ পাঠাতে হবে, আর `Dispatcher` নিজের একটা কপি রাখবে।

Capacity বাড়ালে `table9_device_utilization`-এ utilization-কে capacity দিয়ে ভাগ করতে হবে, নইলে 100%-এর বেশি দেখাবে।

**মূল experiment (2D sweep):** x-অক্ষে `duration_factor` (1, 2, 3, 4, 5), y-অক্ষে staffing (S0 থেকে S6)। প্রতিটা ঘরে "congestion-aware বা lookahead বিয়োগ fixed"-এর পার্থক্য দিয়ে একটা heatmap। এটা সরাসরি দেখাবে কোন অঞ্চলে কোন rule জেতে, আর bottleneck কোথায় সরে যায়। R1-a-র উত্তর এটাই।

**খরচ:** ৫ × ৭ ঘর × ৩ policy × ৪ rule × ২০ rep ≈ ৮৪০০ simulation। বর্তমান grid search-এর তুলনায় কম, ১৪ core-এ ১০–১৫ মিনিট।

**কষ্ট:** মাঝারি (এক থেকে দুই দিন)।

### ৩. Routing rule আর SBP threshold-এর joint optimization

**বর্তমান অবস্থা:** প্রতিটা routing rule-এর জন্য (k1, k2) আলাদাভাবে grid search করা হয় (`grid_search_sbp`)।

**দুইভাবে করা যায়:**

- **সহজ উপায়:** প্রতিটা নতুন rule-এর জন্য একই two-stage grid search চালানো। Coarse grid ১২৭১ জোড়া × ২০ rep, তারপর fine grid। প্রতিটা rule-এ ৩০–৬০ মিনিট। এরপর প্রতিটা rule তার নিজের সেরা threshold দিয়ে তুলনা হবে।
- **পূর্ণ joint উপায়:** `weighted` rule-এর α-কেও grid-এ ঢোকানো, অর্থাৎ (k1, k2, α) একসাথে খোঁজা। খরচ বাঁচাতে α-র জন্য ৪–৫টা মান (0, 0.5, 1, 2, 4) আর coarse grid-এর step 2 রাখা যায়।

পেপারের threshold-transfer experiment (`experiments_comparison.py`-এর ৪-way design) একইভাবে নতুন rule-এর জন্যও চালানো যায়।

**কষ্ট:** কোডে কম, শুধু চালানোর সময় লাগে।

### ৪. Warm-up period (Welch's method)

**সমস্যা:** প্রতিটা replication খালি ED দিয়ে শুরু হয়। সোমবার সকালের প্রথম কয়েক ঘণ্টা অস্বাভাবিকভাবে ভালো দেখায়।

**কীভাবে:**

1. Horizon বাড়িয়ে ধরো ৪ সপ্তাহ চালানো (`sim_days=28`)।
2. প্রতি ঘণ্টায় গড় wait বের করা, অনেক replication জুড়ে গড় নেওয়া, তারপর moving average দিয়ে মসৃণ করা।
3. যেখান থেকে বক্ররেখা স্থির হয়, সেটাই warm-up দৈর্ঘ্য l।
4. `summarize()`-এ শুধু `arrival_time >= l` রোগীদের গোনা।

যেহেতু arrival-এর একটা সাপ্তাহিক চক্র আছে, warm-up পুরো এক সপ্তাহ রাখা সবচেয়ে নিরাপদ: ২ সপ্তাহ চালিয়ে শুধু দ্বিতীয় সপ্তাহ মাপা।

**কষ্ট:** কম। তবে প্রতিটা run দ্বিগুণ সময় নেবে।

### ৫. Service-level bound (0.90) এর ওপর sensitivity

**বর্তমান অবস্থা:** `SL_MIN_3 = SL_MIN_4 = 0.90`, যা পেপারে নিজেরাই "modeling choice" বলেছি।

**কীভাবে:** নতুন simulation লাগবে না। `table3_coarse_grid_search_full.csv`-এ প্রতিটা (k1, k2)-এর SL3, SL4 আর mean wait আগে থেকেই আছে। শুধু bound 0.85, 0.90, 0.95 দিয়ে আবার filter করে দেখা, optimum কোথায় সরে যায়। Fine grid দরকার হলে শুধু সেই নতুন optimum-এর চারপাশে চালাতে হবে।

**কষ্ট:** খুব কম (কয়েক ঘণ্টা)।

### ৬. SBP-র waiting clock follow-up-এর আগে reset করা

**বর্তমান অবস্থা:** `make_strategy_sbp`-এর `is_urgent` সময় গোনে `p.arrival_time` থেকে।

**কীভাবে:** `make_strategy_sbp(k1, k2, clock="arrival")`-এ একটা অপশন যোগ করা। `clock="queue"` হলে follow-up queue-র রোগীদের জন্য `p.wait_start` থেকে গোনা হবে। তারপর দুই অপশনে grid search চালিয়ে তুলনা। এটা robustness check, মূল ফলাফল নয়।

**কষ্ট:** কম।

### ৭. Conditional diagnostic test (রিপোর্ট দেখে নতুন টেস্ট)

**ধারণা:** কিছু রিপোর্ট আসার পর আরেকটা টেস্ট লাগতে পারে, যেমন lab abnormal হলে CT।

**কীভাবে:** `_exam_process`-এ একটা টেস্ট শেষ হওয়ার পর, probability q দিয়ে নতুন modality `remaining`-এ যোগ করা। তবে নতুন টেস্টটা শুধু আগের রিপোর্ট আসার পরেই শুরু হতে পারবে।

**কেন এটা আমাদের পক্ষে যায়:** Fixed order আগে থেকে পুরো সেট জানে বলে ধরে নেয়। Congestion-aware আর lookahead rule প্রতিটা ধাপে নতুন করে সিদ্ধান্ত নেয়, তাই বদলে যাওয়া সেট স্বাভাবিকভাবেই সামলাতে পারে। এখানে dynamic routing-এর আসল সুবিধা দেখানোর সুযোগ আছে।

**সমস্যা:** q-এর মান কোথা থেকে আসবে? Lv et al.-এ এই ডেটা নেই। Literature থেকে নিতে হবে, নয়তো q-কে sweep করতে হবে (0, 0.1, 0.2, 0.3)।

**কষ্ট:** মাঝারি (দুই থেকে তিন দিন)।

### ৮. আরও triage level

**ধারণা:** এখন শুধু Level III আর IV। Level I/II (জরুরি) আর V (কম জরুরি) যোগ করা।

**কীভাবে:** `P_LEVEL3`-এর জায়গায় level অনুযায়ী probability-র একটা dict; প্রতিটা level-এর জন্য target T; Dispatcher-এ `init1`, `init2`... queue; তিনটা policy-কেই নতুন level বুঝতে হবে। Level I সাধারণত সঙ্গে সঙ্গে দেখা হয় (preemptive)।

**সমস্যা:** Lv et al.-এর ডেটায় শুধু III/IV আছে। অন্য level-এর অনুপাত আর target literature থেকে নিতে হবে (যেমন ESI বা CTAS)। এতে "অনেক parameter assumed" আপত্তি (R2-1) আরও বাড়বে।

**কষ্ট:** বেশি (এক সপ্তাহ বা তার বেশি)। এবার না করাই ভালো।

### ৯. Downstream সীমাবদ্ধতা (ward-bed)

**ধারণা:** Follow-up-এর পর কিছু রোগী ভর্তি হন। বেড খালি না থাকলে তারা ED-তেই থেকে যান (boarding), ফলে ED-র জায়গা আর লোকবল আটকে থাকে।

**কীভাবে:** Follow-up শেষে probability দিয়ে admission; `simpy.Resource` হিসেবে ward-bed; বেডে থাকার সময়ের একটা distribution। Boarding রোগী physician-এর সময়ের একটা অংশ নেবেন।

**সমস্যা:** ডেটা নেই, আর model অনেক বড় হয়ে যাবে।

**কষ্ট:** বেশি। এবার বাদ; Future Work-এই থাকুক।

### সারাংশ: কোনটা কখন

| # | কাজ | কষ্ট | কোন রিভিউ পয়েন্টে সাহায্য করে | সিদ্ধান্ত |
| --- | --- | --- | --- | --- |
| ০ | আলাদা random stream (CRN) | কম–মাঝারি | পরের রিভিউয়ারের সম্ভাব্য আপত্তি | অবশ্যই, সবার আগে |
| ১ | Delay-aware routing rule | কম | R1-b, R2-2, R2-3 | অবশ্যই |
| ২ | Diagnostic stress ও বিস্তৃত sweep | মাঝারি | R1-a, R2-1 | অবশ্যই |
| ৩ | Joint optimization | কম (সময় লাগে) | R2-2 | হ্যাঁ |
| ৫ | SL bound sensitivity | খুব কম | R2-1 | হ্যাঁ |
| ৪ | Warm-up | কম | মান বাড়ায় | সময় থাকলে |
| ৬ | SBP clock reset | কম | R2-1 | সময় থাকলে |
| ৭ | Conditional test | মাঝারি | নতুনত্ব বাড়ায় | সময় থাকলে; ভালো সুযোগ |
| ৮ | আরও triage level | বেশি | — | এবার নয় |
| ৯ | Ward-bed | বেশি | — | এবার নয় |

## কাজের পরিকল্পনা

প্রথম কাজ random stream ঠিক করা (উপরের ০ নম্বর), কারণ এরপর সব সংখ্যা নতুন করে চালাতে হবে। তারপর delay-aware routing rule। এটা কাজ করলে পেপারের গল্প দাঁড়ায়, বাকিগুলো এর ওপর নির্ভর করে।

0. **আলাদা random stream (CRN)**
    - রোগীর সব random বৈশিষ্ট্য আসার মুহূর্তে আলাদা stream থেকে টানা; একই seed-এ দুই model-এ হুবহু একই রোগী যাচাই করা
1. **Delay-aware rule implement ও smoke test** (R1-b, R2-2, R2-3)
    - `ed_simulation.py`-এর `_exam_process`-এ `exam_order_policy`-তে নতুন অপশন: δ-aware heuristic আর lookahead
    - ছোট রানে যাচাই: নতুন rule কি fixed order-এর চেয়ে কম diagnostic completion time দেয়?
    - মূল scenario-তে না দিলেও সমস্যা নেই; ধাপ ২-এ উচ্চ load-এ দিতে পারে
2. **Diagnostic stress sweep** (R1-a, R2-1)
    - τⱼ-কে factor দিয়ে গুণ করে utilization 20% থেকে 80% পর্যন্ত
    - প্রতিটা ধাপে সব rule তুলনা; break-even utilization বের করা
3. **রোগী-কেন্দ্রিক metric যোগ** (R2-4)
    - LOS, time-to-decision, diagnostic completion time, LWBS proxy
4. **SBP threshold আবার tune করা** (R2-2)
    - নতুন rule-এর জন্য grid search; মেশিনে ৩০–৬০ মিনিট লাগে
5. **Parameter স্পষ্টতা ও robustness** (R2-1)
    - Parameter-এর উৎস নিয়ে table; staffing কমানোর scenario; station capacity ও SL bound-এর ওপর ছোট sensitivity
6. **পেপার আবার লেখা** (সব পয়েন্ট)
    - নতুন framing, abstract ও contribution; Limitations-এ deployment-এর সীমাবদ্ধতা

কোনো কারণে নতুন rule কোনো load-এই না জিতলে পেপারটা একটা characterization study হিসেবে লেখা যায়: কখন congestion-aware routing কাজ করে আর কখন করে না। R1-a-র উত্তর তখনও থাকবে।

## স্যারের সাথে আলোচনার প্রশ্ন

- পরের লক্ষ্য কোন venue, আর তার deadline কবে?
- মূল contribution কি নতুন delay-aware rule হবে, নাকি "কখন routing কাজ করে" সেই characterization?
- LWBS-এর জন্য reneging model করা কি দরকার, নাকি proxy metric যথেষ্ট?
- Conditional test বা আরও triage level এবার বাদ রাখা কি ঠিক আছে?
