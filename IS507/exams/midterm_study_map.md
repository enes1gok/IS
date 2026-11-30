# IS 507 vize çalışma haritası

**28 Kasım 2026 Cumartesi · Ders notunun %30’u**

[Düzenlenebilir Draw.io haritasını aç](midterm_topic_map.drawio). Dört ana alan tek bir İngilizce sayfada. Her sütunu yukarıdan aşağıya **konu ailesi → kavram → ayırt edici kural → sınav uygulaması** sırasıyla takip edebilirsin.

State diagram, Class/Object slaytlarının son bölümünde yer alıyor. Sequence ve activity diagram, geçici ders planında vizeden önce görünüyor. Bu iki konunun sınav kapsamı teyit edilmeli. [Ders planı](../syllabus.md) · [State diagrams, PDF s. 61–82](<../notes/Week 8 - OO Analysis and Design-Modelling-Class-ObjectDiagrams_revised.pdf>)

## Konu hiyerarşisi

| Ana alan | Konu ailesi | Ayrım ve kendini sınama |
| --- | --- | --- |
| **Yazılım mühendisliği** | Yazılım ürünü, yaşam döngüsü, kalite, etik ve Brooks | Program ve ürün arasındaki farkı açıkla. Bir bakım değişikliğinin güvenilirliği nasıl etkileyebileceğini göster. Brooks’un essential ve accidental ayrımını aynı proje örneğine uygula. |
| **Geliştirme süreçleri** | Waterfall, V-Model, throwaway prototyping, incremental, evolutionary, Spiral, Cleanroom, code-and-fix ve hybrid | Bir prototipin öğrenme değeri ile kullanılabilir bir increment’ın teslim değerini ayır. Teknik belirsizlik, belge/onay yükü ve sabit teslim tarihi aynı senaryoda varsa tek bir model seç ve gerekçelendir. |
| **Geliştirme süreçleri** | Agile Manifesto, XP ve Scrum | XP’nin test-first, refactoring ve CI pratiklerinin birbirini nasıl desteklediğini açıkla. Scrum’da Review ve Retrospective’in amaçlarını ayır. Üç artifact’i ilgili commitment ile eşleştir. |
| **Gereksinim mühendisliği** | User ve system requirements, functional / non-functional / domain, kalite ölçütleri ve SRS | «Sistem hızlı olmalı» ifadesini ölçüm koşulu ve eşik içeren bir gereksinime dönüştür. Eşiğin kaynağını ve kabul testini belirt. |
| **Gereksinim mühendisliği** | Interviews, FAST, QFD, story cards, story mapping, context, viewpoints, partitioning, validation ve management | Çatışan iki paydaş ihtiyacını açığa çıkaracak sorular yaz. Bir değişikliği onaylı baseline’dan teste kadar izle. AI tarafından önerilen gereksinimin kaynağını ve paydaş onayını sorgula. |
| **Gereksinim mühendisliği** | Aktör, kullanıcı hedefi, use case şablonu, «include», «extend» ve generalization | Sistemin sınırını çiz, bir hedef için başarı garantisi ve dallanan extension yaz. «include» ve «extend» oklarının yönünü gerekçelendir. |
| **Sistem modelleme** | İşlevsel görünüm, DFD öğeleri, context, decomposition, balancing, data dictionary ve ERD | Context DFD çiz. Bir process’i alt seviyeye aç ve ana giriş/çıkışları koru. Bir süreç çıktısının girdilerle açıklanıp açıklanamadığını kontrol et. |
| **Sistem modelleme** | Yapısal görünüm, class/object, association/link, multiplicity, qualifier, association class, inheritance ve whole–part | Her multiplicity’yi karşı uçtaki tek bir örnekten oku. Class diagram’ı geçerli ve geçersiz birer snapshot ile sına. Composition seçimini yaşam döngüsü sorumluluğuyla açıkla. |
| **Sistem modelleme** | Davranışsal görünüm, state machine, sequence ve activity | Bir nesnenin durum geçişini `event [guard] / effect` biçiminde yaz. Sequence için bir senaryodaki mesajları, activity için kararları ve eşzamanlı iş akışını seç. |

## Süreç modeli senaryosunda cevap kurma

Belirleyici koşulu bulmak için teknik risk, gereksinimlerin kararlılığı, dokümantasyon ve onaylar, süre ve bütçe, teslim biçimi ve müşteriden geri bildirim alma olanağını birlikte değerlendir. Önce **tek bir model** söyle. Ardından modelin bir mekanizmasının belirleyici koşulu nasıl karşıladığını açıkla. Koşullar çatışıyorsa ikinci cümlede bunun seçimini nasıl etkilediğini anlat. Senaryoyu tekrar etme. [Senaryo rehberi](midterm_scenario_questions_guide.md) · [Sorular ve ayrı cevap anahtarı](../quizzes/process_model_scenario_practice.md)

**Kapalı notla dene.** Belgelenmiş kabul zorunlu ve ilk teslim tarihi sabit. Kullanılabilir küçük bir çekirdek erken teslim edilebiliyor, fakat çekirdeğin kapasitesi denenmemiş bir bileşene bağlı. Bir model seç ve gerekçeyi kararını belirleyen koşula bağla.

## Konuları birleştiren ChargeShare sorusu

Bir sürücü rezervasyon istediğinde slot boş. Ödeme ön provizyonu başarılı oluyor, fakat son uygunluk kontrolünde slot dolu çıkıyor. Aynı örneği aşağıdaki görünümlerde anlat.

1. **Gereksinim.** Rezervasyonun hangi koşullarda onaylanacağını yaz. Son kontrolün başarısız olduğu durum için bir kabul testi tanımla.
2. **Use case.** Sürücü ve ödeme sağlayıcısının rollerini belirle. Ana akışta son kontrolün yapıldığı adıma bağlı bir extension yaz.
3. **DFD.** İstek, uygunluk verisi, ön provizyon sonucu ve sürücüye dönen sonucun yönünü göster. Alt seviyeye indiğinde sınırdan geçen veri akışlarını koru.
4. **Class ve object diagram.** `Driver`, `ChargingSlot` ve `Reservation` bağlarını modelle. Bir snapshot ile kontrol et ve etkin rezervasyon çakışmasını engelleyen iş kuralını ifade et.
5. **State diagram.** Bir rezervasyonun onay geçişi için gerekli guard’ı yaz. Son kontrol başarısız olduğunda izlenen geçişi göster.

[ChargeShare senaryosu ve iş kuralları](../assignments/assignment_04_class_diagram_brief.md)

## Konu kaynakları

- **Yazılım mühendisliği** · [Giriş slaytları](../notes/week_01_lecture_slides.md) · [Brooks okuması](../assignments/assignment_01_no_silver_bullet.md)
- **Geliştirme süreçleri** · [Süreç modelleri](../notes/week_02_lecture_slides.md) · [Agile, Scrum ve XP](../notes/week_03_lecture_slides.md) · [Scrum Guide](../notes/scrum_guide_2020.pdf)
- **Gereksinim mühendisliği** · [Gereksinimler ve SRS](../notes/week_05_software_requirements_v2.0.pdf) · [Elicitation ve analiz](../notes/week_06_requirements_elicitation_and_analysis_major_revision.pdf) · [Use case çalışma notları](../notes/mastery_week_06_use_cases.md)
- **Sistem modelleme** · [DFD slaytları](<../notes/Week 7 - Functional Analysis and Design Modelling-(DFDs)_revised.pdf>) · [DFD çalışma notları](../notes/mastery_week_07_dfd_assignment.md) · [Class ve object çalışma notları](../notes/week_08_class_object_diagrams.md) · [Class, object ve state slaytları](<../notes/Week 8 - OO Analysis and Design-Modelling-Class-ObjectDiagrams_revised.pdf>)
