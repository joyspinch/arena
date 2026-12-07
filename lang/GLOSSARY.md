# 裂谷竞技 术语表（GLOSSARY）

所有语言包必须使用下表的统一译名。表格由 `lang/*.json` 直接生成，改译名时要同步改语言包和本表。

约定：
- 「裂晶」只出现在结算和商店中，各语言统一用一个词（英 Shards、日 結晶、俄 осколки…），不加修饰。
- 「格挡 / 完美格挡」是核心动作，按各语言动作游戏的习惯翻译（英 Parry / Perfect Parry、日 パリィ / ジャストパリィ、德 Parade、法 parade）。
- 敌人里的「壁垒」和角色「堡垒」意思相近，外语必须区分（英 Bulwark ≠ Bastion，俄 Заслон ≠ Бастион）。
- 首领「裂谷守卫」和角色「守望者」也要区分（英 Rift Sentinel ≠ Warden）。
- 法语键位：游戏读取的是 WASD 的物理键码，AZERTY 键盘上不会自动变成 ZQSD，所以文案只写 WASD。

| 术语 | 键 | zh-Hans | zh-Hant | en | ja | ko | ru | es | pt-BR | de | fr | it | pl | tr | vi | th | id |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 游戏名 | `menu.title` | 裂谷竞技 | 裂谷競技 | Rift Arena | 裂谷アリーナ | 리프트 아레나 | Арена Разлома | Arena de la Grieta | Arena da Fenda | Rift Arena | Arène de la Faille | Arena della Faglia | Arena Szczeliny | Yarık Arenası | Đấu Trường Khe Nứt | สังเวียนรอยแยก | Arena Celah |
| 货币：裂晶 | `res.shards` | 获得裂晶 | 獲得裂晶 | Shards earned | 獲得結晶 | 획득 결정 | Получено осколков | Fragmentos obtenidos | Fragmentos ganhos | Erhaltene Splitter | Éclats gagnés | Frammenti ottenuti | Zdobyte odłamki | Kazanılan parça | Tinh thể nhận được | คริสตัลที่ได้ | Kristal didapat |
| 征程 | `mode.campaign` | 征程 | 征程 | Campaign | キャンペーン | 캠페인 | Кампания | Campaña | Campanha | Kampagne | Campagne | Campagna | Kampania | Sefer | Chiến dịch | แคมเปญ | Kampanye |
| 无尽 | `mode.endless` | 无尽 | 無盡 | Endless | エンドレス | 무한 | Бесконечный | Infinito | Infinito | Endlos | Infini | Infinita | Bez końca | Sonsuz | Vô tận | ไม่สิ้นสุด | Tanpa akhir |
| 每日挑战 | `menu.daily` | 每日挑战 | 每日挑戰 | Daily Challenge | デイリーチャレンジ | 일일 도전 | Испытание дня | Desafío diario | Desafio diário | Tagesherausforderung | Défi du jour | Sfida giornaliera | Wyzwanie dnia | Günlük meydan okuma | Thử thách ngày | ภารกิจประจำวัน | Tantangan Harian |
| 军械库 | `menu.armory` | 军械库 | 軍械庫 | Armory | 武器庫 | 무기고 | Арсенал | Arsenal | Arsenal | Waffenkammer | Armurerie | Armeria | Zbrojownia | Cephanelik | Kho vũ khí | คลังอาวุธ | Gudang Senjata |
| 芯片 | `col.chips` | 芯片 | 晶片 | Chips | チップ | 칩 | Чипы | Chips | Chips | Chips | Puces | Chip | Chipy | Çipler | Chip | ชิป | Chip |
| 格挡 | `hud.parry` | 格挡 | 格擋 | Parry | パリィ | 패리 | Парир. | Bloqueo | Aparo | Parade | Parade | Parata | Parowanie | Savuşturma | Đỡ | ปัดป้อง | Tangkis |
| 完美格挡 | `res.perfect` | 完美格挡 | 完美格擋 | Perfect Parries | ジャストパリィ | 퍼펙트 패리 | Идеальные парир. | Bloqueos perfectos | Aparos perfeitos | Perfekte Paraden | Parades parfaites | Parate perfette | Idealne parowania | Kusursuz savuşturmalar | Đỡ hoàn hảo | ปัดป้องสมบูรณ์แบบ | Tangkisan sempurna |
| 共鸣（流派） | `fx.reso` | 共鸣激活！ | 共鳴啟動！ | Resonance! | 共鳴発動！ | 공명 발동! | Резонанс! | ¡Resonancia! | Ressonância! | Resonanz! | Résonance ! | Risonanza! | Rezonans! | Rezonans! | Cộng hưởng! | เรโซแนนซ์! | Resonansi! |
| 普通 | `rarity.0` | 普通 | 普通 | Common | コモン | 일반 | Обычное | Común | Comum | Gewöhnlich | Commune | Comune | Zwykłe | Sıradan | Thường | ธรรมดา | Biasa |
| 稀有 | `rarity.1` | 稀有 | 稀有 | Rare | レア | 희귀 | Редкое | Rara | Rara | Selten | Rare | Raro | Rzadkie | Nadir | Hiếm | หายาก | Langka |
| 史诗 | `rarity.2` | 史诗 | 史詩 | Epic | エピック | 에픽 | Эпическое | Épica | Épica | Episch | Épique | Epico | Epickie | Destansı | Sử thi | มหากาพย์ | Epik |
| 火力 | `tag.0` | 火力 | 火力 | Firepower | 火力 | 화력 | Огонь | Potencia | Poder de fogo | Feuerkraft | Puissance de feu | Potenza di fuoco | Siła ognia | Ateş gücü | Hỏa lực | พลังยิง | Daya tembak |
| 格挡流 | `tag.1` | 格挡 | 格擋 | Parry | パリィ | 패리 | Парирование | Bloqueo | Aparo | Parade | Parade | Parata | Parowanie | Savuşturma | Đỡ đòn | ปัดป้อง | Tangkis |
| 机动 | `tag.2` | 机动 | 機動 | Mobility | 機動 | 기동 | Мобильность | Movilidad | Mobilidade | Mobilität | Mobilité | Mobilità | Mobilność | Hareketlilik | Cơ động | คล่องตัว | Mobilitas |
| 裂隙 | `tag.3` | 裂隙 | 裂隙 | Rift | リフト | 리프트 | Разлом | Grieta | Fenda | Rift | Faille | Faglia | Szczelina | Yarık | Khe nứt | รอยแยก | Celah |
| 生存 | `tag.4` | 生存 | 生存 | Survival | サバイバル | 생존 | Выживание | Supervivencia | Sobrevivência | Überleben | Survie | Sopravvivenza | Przetrwanie | Hayatta kalma | Sinh tồn | เอาตัวรอด | Bertahan hidup |
| 角色0 | `char.0.name` | 守望者 | 守望者 | Warden | ウォーデン | 워든 | Страж | Guardián | Vigia | Wächter | Gardien | Custode | Strażnik | Muhafız | Người Canh Gác | ผู้เฝ้าระวัง | Penjaga |
| 技能0 | `char.0.skill` | 裂隙漩涡 | 裂隙漩渦 | Rift Vortex | リフトボルテックス | 리프트 소용돌이 | Вихрь разлома | Vórtice de la Grieta | Vórtice da Fenda | Rift-Wirbel | Vortex de la Faille | Vortice della Faglia | Wir Szczeliny | Yarık Girdabı | Xoáy Khe Nứt | วังวนรอยแยก | Pusaran Celah |
| 角色1 | `char.1.name` | 迅影 | 迅影 | Shade | シェイド | 셰이드 | Тень | Sombra | Sombra | Schatten | Ombre | Ombra | Cień | Gölge | Bóng Ma | เงา | Bayangan |
| 技能1 | `char.1.skill` | 影袭 | 影襲 | Shadow Strike | シャドウストライク | 그림자 습격 | Теневой удар | Golpe Sombrío | Golpe Sombrio | Schattenstoß | Frappe de l'ombre | Colpo d'ombra | Cios Cienia | Gölge Darbesi | Ám Kích | จู่โจมเงา | Serangan Bayangan |
| 角色2 | `char.2.name` | 堡垒 | 堡壘 | Bastion | バスティオン | 바스티온 | Бастион | Bastión | Bastião | Bastion | Bastion | Bastione | Bastion | Kale | Pháo Đài | ป้อมปราการ | Benteng |
| 技能2 | `char.2.skill` | 棱镜穹顶 | 稜鏡穹頂 | Prism Dome | プリズムドーム | 프리즘 돔 | Призменный купол | Cúpula Prismática | Cúpula Prismática | Prismenkuppel | Dôme prismatique | Cupola prismatica | Pryzmatyczna Kopuła | Prizma Kubbe | Vòm Lăng Kính | โดมปริซึม | Kubah Prisma |
| 角色3 | `char.3.name` | 回响 | 迴響 | Echo | エコー | 에코 | Эхо | Eco | Eco | Echo | Écho | Eco | Echo | Yankı | Tiếng Vang | เสียงสะท้อน | Gema |
| 技能3 | `char.3.skill` | 回响阵列 | 迴響陣列 | Echo Array | エコーアレイ | 에코 어레이 | Эхо-рой | Enjambre de Eco | Enxame de Eco | Echo-Schwarm | Essaim d'Écho | Sciame d'Eco | Rój Echa | Yankı Sürüsü | Bầy Tiếng Vang | ฝูงเสียงสะท้อน | Kawanan Gema |
| 武器0 | `wpn.0.name` | 脉冲步枪 | 脈衝步槍 | Pulse Rifle | パルスライフル | 펄스 소총 | Импульсная винтовка | Rifle de pulsos | Rifle de pulso | Pulsgewehr | Fusil à impulsions | Fucile a impulsi | Karabin pulsacyjny | Darbe Tüfeği | Súng xung | ปืนพัลส์ | Senapan Pulsa |
| 武器1 | `wpn.1.name` | 散裂炮 | 散裂砲 | Scatter Cannon | スキャッターキャノン | 산탄포 | Дробовая пушка | Cañón de metralla | Canhão de estilhaços | Streukanone | Canon à fragmentation | Cannone a frammentazione | Działo odłamkowe | Saçma Topu | Pháo chùm | ปืนใหญ่ลูกปราย | Meriam Sebar |
| 武器2 | `wpn.2.name` | 棱光矛 | 稜光矛 | Prism Lance | プリズムランス | 프리즘 랜스 | Призменное копьё | Lanza Prisma | Lança Prisma | Prismenlanze | Lance prisme | Lancia Prisma | Pryzmatyczna Lanca | Prizma Mızrağı | Thương Lăng Kính | หอกปริซึม | Tombak Prisma |
| 武器3 | `wpn.3.name` | 蜂群发射器 | 蜂群發射器 | Swarm Launcher | スウォームランチャー | 스웜 런처 | Ракетный рой | Lanzador de enjambre | Lançador de enxame | Schwarmwerfer | Lance-essaim | Lanciasciame | Wyrzutnia roju | Sürü Fırlatıcı | Bệ phóng bầy đàn | เครื่องยิงฝูง | Peluncur Kawanan |
| 武器4 | `wpn.4.name` | 弧光发生器 | 弧光產生器 | Arc Generator | アークジェネレーター | 아크 발생기 | Дуговой генератор | Generador de arco | Gerador de arco | Bogengenerator | Générateur d'arc | Generatore ad arco | Generator łuku | Ark Jeneratörü | Máy phát hồ quang | เครื่องกำเนิดอาร์ก | Generator Busur |
| 地图0 | `map.0.name` | 霓虹熔炉 | 霓虹熔爐 | Neon Forge | ネオンフォージ | 네온 용광로 | Неоновая кузня | Forja de Neón | Forja Neon | Neonschmiede | Forge néon | Fucina al Neon | Neonowa Kuźnia | Neon Demirhane | Lò Rèn Neon | โรงหลอมนีออน | Tempa Neon |
| 地图1 | `map.1.name` | 冰晶回廊 | 冰晶迴廊 | Crystal Corridor | クリスタル回廊 | 수정 회랑 | Хрустальная галерея | Corredor de Cristal | Corredor de Cristal | Kristallkorridor | Couloir de cristal | Corridoio di Cristallo | Kryształowy Korytarz | Kristal Koridor | Hành Lang Pha Lê | ระเบียงคริสตัล | Koridor Kristal |
| 地图2 | `map.2.name` | 毒蚀沼地 | 毒蝕沼地 | Blight Marsh | ブライト沼地 | 역병 늪지 | Чумное болото | Pantano Pútrido | Pântano Pútrido | Seuchensumpf | Marais pestilent | Palude Pestilente | Zarażone Bagno | Veba Bataklığı | Đầm Lầy Dịch | บึงพิษ | Rawa Wabah |
| 地图3 | `map.3.name` | 风暴核心 | 風暴核心 | Storm Core | ストームコア | 폭풍 핵 | Ядро бури | Núcleo de Tormenta | Núcleo da Tempestade | Sturmkern | Cœur de tempête | Nucleo della Tempesta | Rdzeń Burzy | Fırtına Çekirdeği | Lõi Bão | แกนพายุ | Inti Badai |
| 首领0 | `boss.0` | 裂谷守卫 | 裂谷守衛 | Rift Sentinel | リフトセンチネル | 리프트 파수꾼 | Страж Разлома | Centinela de la Grieta | Sentinela da Fenda | Rift-Wächter | Sentinelle de la Faille | Sentinella della Faglia | Strażnik Szczeliny | Yarık Nöbetçisi | Lính Gác Khe Nứt | ผู้พิทักษ์รอยแยก | Penjaga Celah |
| 首领1 | `boss.1` | 霜棱巨像 | 霜稜巨像 | Frost Colossus | フロストコロッサス | 서리 거상 | Ледяной колосс | Coloso de Escarcha | Colosso Gélido | Frostkoloss | Colosse de givre | Colosso di Brina | Mroźny Kolos | Ayaz Devi | Người Khổng Lồ Băng | ยักษ์น้ำแข็ง | Raksasa Beku |
| 首领2 | `boss.2` | 腐蚀母巢 | 腐蝕母巢 | Blight Mother | ブライトマザー | 역병 모체 | Чумная матка | Madre Plaga | Mãe Praga | Seuchenmutter | Mère pestilente | Madre Pestilente | Matka Zarazy | Veba Anası | Mẹ Dịch Hạch | มารดาโรคระบาด | Induk Wabah |
| 首领3 | `boss.3` | 风暴之眼 | 風暴之眼 | Storm Eye | ストームアイ | 폭풍의 눈 | Око бури | Ojo de la Tormenta | Olho da Tempestade | Sturmauge | Œil de la tempête | Occhio della Tempesta | Oko Burzy | Fırtına Gözü | Mắt Bão | ดวงตาพายุ | Mata Badai |
| 敌人0 | `enemy.0` | 突刺 | 突刺 | Dart | ダート | 돌격체 | Дротик | Dardo | Dardo | Pfeil | Fléchette | Dardo | Grot | Ok | Phi Tiêu | ลูกดอก | Panah |
| 敌人1 | `enemy.1` | 棱射手 | 稜射手 | Prism Gunner | プリズムガンナー | 프리즘 사수 | Призменный стрелок | Tirador Prisma | Atirador Prisma | Prismenschütze | Tireur prisme | Tiratore Prisma | Pryzmatyczny strzelec | Prizma Nişancı | Xạ Thủ Lăng Kính | มือปืนปริซึม | Penembak Prisma |
| 敌人2 | `enemy.2` | 壁垒 | 壁壘 | Bulwark | ブルワーク | 방벽병 | Заслон | Baluarte | Baluarte | Rammbock | Bélier | Ariete | Taran | Koçbaşı | Kẻ Húc | ตัวกระแทก | Penyeruduk |
| 敌人3 | `enemy.3` | 裂殖 | 裂殖 | Splitter | スプリッター | 분열체 | Делитель | Divisor | Divisor | Spalter | Diviseur | Divisore | Rozszczepieniec | Bölünen | Kẻ Phân Tách | ตัวแยกร่าง | Pemecah |
| 敌人4 | `enemy.4` | 幼体 | 幼體 | Spawnling | 幼体 | 유체 | Отпрыск | Cría | Cria | Brut | Larve | Larva | Pomiot | Yavru | Ấu Thể | ตัวอ่อน | Tunas |
| 敌人9 | `enemy.9` | 爆裂体 | 爆裂體 | Bomber | ボマー | 폭발체 | Бомба | Bomba | Bomba | Bomber | Bombe | Bomba | Bomba | Bomba | Bom Nổ | ระเบิดเคลื่อนที่ | Bom |
| 敌人10 | `enemy.10` | 盾卫 | 盾衛 | Shieldbearer | シールドベアラー | 방패병 | Щитоносец | Escudero | Escudeiro | Schildträger | Porte-bouclier | Scudiero | Tarczownik | Kalkanlı | Lính Khiên | ทหารโล่ | Pembawa Perisai |
| 每日词条0 | `dmod.0` | 狂潮 | 狂潮 | Frenzy | 狂乱 | 광란 | Натиск | Frenesí | Frenesi | Ansturm | Frénésie | Frenesia | Szał | Çılgınlık | Cuồng triều | คลื่นคลั่ง | Gelombang Gila |
| 每日词条1 | `dmod.1` | 玻璃大炮 | 玻璃大砲 | Glass Cannon | ガラスの大砲 | 유리 대포 | Стеклянная пушка | Cañón de cristal | Canhão de vidro | Glaskanone | Canon de verre | Cannone di vetro | Szklane działo | Cam Top | Pháo thủy tinh | ปืนใหญ่แก้ว | Meriam Kaca |
| 每日词条2 | `dmod.2` | 镜之日 | 鏡之日 | Mirror Day | 鏡の日 | 거울의 날 | День зеркал | Día del espejo | Dia do espelho | Spiegeltag | Jour du miroir | Giorno dello specchio | Dzień luster | Ayna Günü | Ngày gương | วันกระจก | Hari Cermin |
| 每日词条3 | `dmod.3` | 疾风 | 疾風 | Gale | 疾風 | 질풍 | Ураган | Vendaval | Ventania | Sturmwind | Bourrasque | Burrasca | Wichura | Fırtına | Gió lốc | ลมกรด | Angin Kencang |
| 每日词条4 | `dmod.4` | 富矿 | 富礦 | Rich Vein | 豊作 | 풍년 | Жила | Filón | Veio rico | Goldader | Filon | Filone d'oro | Żyła złota | Zengin Damar | Mỏ giàu | เหมืองทอง | Urat Emas |
