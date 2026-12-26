# LAB 27 — مختبر ديناميكا المركبات وهندسة السيارات | Vehicle Dynamics & Automotive Engineering Lab

**MURTAZA ENGINEERING & TECHNOLOGY LABS** · المطور مرتضى / Developer Mortada · Developer: MURTAZA

- المعاينة الحية | Live preview: https://murtaza-omr.github.io/lab-vehicle-dynamics/
- المستودع | Repository: https://github.com/Murtaza-omr/lab-vehicle-dynamics
- المنصة الموحدة | Unified platform: https://murtaza-omr.github.io/murtaza-engineering-labs/
- منصة المطور مرتضى | Mortada Platform: https://murtaza-omr.github.io/

## الوصف | Description

مختبر جامعي تفاعلي ثنائي اللغة (عربي RTL / إنجليزي LTR، `?lang=ar|en`) بحسابات حقيقية لحظية ولوحة تحكم بـ14 مؤشراً حياً وسجل أحداث، ومساعدة صابونة AI داخل الصفحة تجيب محلياً عن بياناتك الحية والأسئلة العامة عبر خدمة صابونة. كل نموذج مبسط موسوم صراحة وحدوده موثقة داخل الصفحة وفي `docs/REFERENCES.md` و`docs/MODEL_LIMITS.md` — العيّنة الاصطناعية موسومة. **تعليمي فقط: ليس تصميم مركبة ولا اعتماد سلامة ولا بديلاً عن اختبار مركبة حقيقي.**

An interactive bilingual (Arabic RTL / English LTR, `?lang=ar|en`) university lab with real live calculations, a 14-indicator live dashboard with event log, and an in-page Sabouna AI assistant that answers locally from your live data and sends general questions to the Sabouna service. Every simplified model is explicitly labelled with documented limits in the page and in `docs/REFERENCES.md` and `docs/MODEL_LIMITS.md` — the synthetic sample is labelled. **Educational only: not vehicle design, safety certification, or a substitute for real vehicle testing.**

## الوحدات | Modules

1. **الأداء الطولي | Longitudinal performance** — قوى سحب هوائي وتدحرج وميل، قدرة مطلوبة، تسارع متاح مسقوف بالجر، سرعة قصوى بتنصيف min(P/v,Fcap)=F_res(v) مسقوفة بالجر وبحد بحث 500 m/s = 1800 km/h، زمن 0–100 كم/س بتكامل عددي مبسط موسوم (قدرة ثابتة، بلا تبديل تروس). Aero/rolling/grade forces, required power, traction-capped acceleration, traction-capped bisection top speed min(P/v,Fcap)=F_res(v), 500 m/s = 1800 km/h search bound, labelled simplified 0–100 integration.
2. **الكبح وانتقال الحمل | Braking & load transfer** — تباطؤ μg، مسافات رد فعل وكبح وتوقف، أحمال محاور ساكنة وديناميكية (N و%)، انحياز كبح أمامي مثالي، تحذير حمل خلفي ≤0 مع valid=false، وتنبيه μ>1.5. μg deceleration, reaction/braking/stopping distances, static/dynamic axle loads, ideal front bias, rear-lift valid=false, μ>1.5 soft warning.
3. **الانعطاف | Cornering (bicycle model)** — تدرّج نقص توجيه Kus (°/g وrad/g)، معدل انعراج، تسارع جانبي، نصف قطر، زوايا انزلاق أمامية/خلفية، سرعة مميزة/حرجة، فحص حد μg، وكبح نتائج قرب/بعد الحرجة أو |α|>15° مع valid=false. كتلة/قاعدة هذا القسم مستقلتان (افتراضياً مطابقتان للقسمين 1 و2). Understeer gradient, yaw rate, lateral acceleration, radius, slip angles, characteristic/critical speed, near/beyond-critical or |α|>15° suppression with valid=false. This section mass/wheelbase are independent inputs (defaults match sections 1–2).
4. **إطار Pacejka | Pacejka tire** — صيغة سحرية مبسطة موسومة Fy وFx بنفس المنحنى، قمة عددية ببحث لوغاريتمي تكيفي وانزلاق عند القمة، تحذيرات نطاقات B/C/D/E ونطاقات عبثية (|α|>45°، |κ|>1، E خارج [−2,1]، D>2) مع valid=false. Labelled simplified Magic Formula, adaptive log-grid numerical peak, coefficient-range warnings, absurd ranges (|α|>45°, |κ|>1, E outside [−2,1], D>2) with valid=false.
5. **تعليق ربع سيارة | Quarter-car suspension** — ترددات قيم ذاتية لدرجتي حرية، ζ جسم ونفاذية SDOF تقريبيتان موسومتان، استجابة درجة طريق RK4 على نافذة 3 s بخطوة تراعي المخمّد وسقف خطوات معلن. 2DOF eigenvalue frequencies, labelled SDOF approximations, RK4 road-step response over a 3 s window, damper-aware step with declared step cap.
6. **منظومة الدفع | Drivetrain** — عزم وقوة عند العجلة، سرعة عند دورات المحرك، قدرة محرك، قابلية صعود تقريبية موسومة، دورات عند 100 كم/س. Wheel torque/force, speed at rpm, engine power, labelled approximate gradeability, rpm at 100 km/h.
7. **أثر سرعة CSV | CSV speed trace** — زمن/سرعة حقيقي من المستخدم بتحقق صارم (زمن متزايد، سرعة غير سالبة، بلا فيض/اقتباس مشوّه/أعمدة إضافية، 20000 صف كحد أقصى): مسافة شبه منحرف، متوسط/أقصى سرعة، أقصى تسارع/تباطؤ بفروق منتهية، توقفات، تغيّر طاقة حركة، عيّنة اصطناعية موسومة وزر مسح. بيانات CSV الخام تبقى على جهازك، وإجابات صابونة المحلية الحاملة مجاميع حية لا تُرسل في سجل المحادثة. Strict validation; raw CSV data stays on your device and local Sabouna answers carrying live aggregates are not sent in chat history.

## طريقة الاستخدام | How to use

1. افتح المعاينة وابدأ بلوحة التحكم: 14 مؤشراً حياً. Open the preview and start at the dashboard: 14 live indicators.
2. غيّر أي مدخل فتتحدث النتائج والرسوم والتحذيرات فوراً. Change any input; results, plots and warnings update instantly.
3. جرّب μ منخفضاً لمسافة كبح أطول، وبدّل Cf/Cr بين نقص وفرط التوجيه، وارفع قدرة القسم 1 لرفع السرعة القصوى. Try low μ for longer braking, swap Cf/Cr between understeer and oversteer, and raise section 1 power for higher top speed.
4. في CSV الصق/ارفع أثر سرعتك بعمودين `time,speed_kmh` أو جرّب العيّنة الاصطناعية الموسومة. Paste/upload your two-column `time,speed_kmh` trace or try the labelled synthetic sample.
5. صدّر CSV/JSON (منظّف من حقن الصيغ، بعلم `valid` موثق)، واسأل صابونة AI من الزر الأحمر. Export CSV/JSON (formula-injection sanitised, documented `valid` flag), and ask Sabouna AI from the red button.
6. بدّل اللغة عربي/English أو استخدم `?lang=en`. Switch Arabic/English or use `?lang=en`.

## تعريف `valid` | Export `valid` definition

`valid=true` فقط عندما تكون كل المدخلات الأساسية في الأقسام 1–6 صالحة فيزيائياً (كتل وقدرات وصلابات موجبة، كسور ضمن نطاقاتها، μ كبح موجب، معاملات Pacejka صالحة، كفاءة في (0,1]) وبلا فيض مشتق، وبلا رفع محور خلفي عند الكبح، وبلا انعطاف قرب/بعد الحرجة أو |α|>15°، وبلا نطاقات إطار عبثية، وقابلية الصعود معرّفة (خارج [−1,1] أو عند ±90° تصير valid=false رغم سلامة المدخلات لأن نتيجة أساسية غير معرّفة)، ونفاذية/قمم درجة تعليق محسوبة. العيّنة الاصطناعية والنماذج المبسطة الموسومة تُعلَّم منفصلاً ولا تبطل وحدها. μ الجر وμ الكبح مستقلان، وD في Pacejka تعني μ ضمنية ≈ قمة Fy/Fz مستقلة عن μ الكبح.

`valid=true` only when all core inputs in sections 1–6 are physically valid (positive masses/powers/stiffnesses, fractions in range, positive braking μ, valid Pacejka coefficients, efficiency in (0,1]) with no derived overflow, no braking rear-axle lift, no near/beyond-critical cornering or |α|>15°, no absurd tire ranges, gradeability defined (outside [−1,1] or at ±90° valid=false even though inputs are valid, because a core result is undefined), and suspension transmissibility/step peaks computed. The synthetic sample and labelled simplified models are flagged separately and do not by themselves invalidate. Traction μ and braking μ are independent; Pacejka D implies μ ≈ peak Fy/Fz, independent of braking μ.

## الاعتماد والتواصل | Credit & contact

المطور مرتضى / Developer Mortada · Developer: MURTAZA · MURTAZA ENGINEERING & TECHNOLOGY LABS

- Instagram: [@hd34](https://instagram.com/hd34)
- Phone: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

## الترخيص | License

MIT — see `LICENSE`. المراجع وحدود النموذج | References & model limits: `docs/REFERENCES.md`, `docs/MODEL_LIMITS.md`.
