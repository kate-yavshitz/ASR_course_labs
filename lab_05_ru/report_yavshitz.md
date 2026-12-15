# Отчёт по лабораторной работе 05

## Аппаратное и программное окружение

| CPU | RAM | ОС | Python | Версии библиотек | GPU | VRAM |
|---|---|---|---|---|---|---|
| AMD Ryzen 7 3750H (8 ядер) | 7.8 ГБ (WSL2, общая с хостом), swap 2 ГБ | Ubuntu 24.04.3 LTS (WSL2, Windows) | 3.12.3 | torch 2.5.1+cu118, torchaudio 2.5.1+cu118, faster-whisper 1.2.1, ctranslate2 4.9.3, transformers 4.46.3, datasets 2.21.0, gigaam 0.1.0, numpy 2.5.5, soundfile 0.14.0 | NVIDIA GeForce (6144 MiB), Driver 512.78, CUDA 11.6, temp 38°C, GPU-Util 0% | 6144 MiB |
| AMD Ryzen 7 3750H (8 ядер) | 7.8 ГБ (WSL2, общая с хостом), swap 2 ГБ | Ubuntu 24.04.3 LTS (WSL2, Windows) | 3.12.3 | torch 2.6.0+cu124, transformers 5.27.1, datasets 5.2.0, numpy 2.5.5, soundfile 0.14.0 | NVIDIA GeForce (6144 MiB), Driver 512.78, CUDA 11.6, temp 38°C, GPU-Util 0% | 6144 MiB |

На GPU удалось запустить только Gigaam. На CPU Nemotron отработал намного быстрее Whisper.

## Общие метрики для английского языка
| model | model_id | model_revision | decoding | wer | cer | audio_seconds | inference_seconds | rtf | device | precision | status |
|---|---|---|---|---|---|---|---|---|---|---|---|
| whisper | large-v3-turbo | default | {"beam_size": 5, "language": "en"} | 0.0518 | 0.0220 | 6387.90 | 17725.46 | 2.7748 | cpu | float32 | завершён |
| nemotron | nvidia/nemotron-3.5-asr-streaming-0.6b | default | {"mode": "offline", "target_lang": "en-US"} | 0.1133 | 0.0631 | 6387.90 | 2468.92 | 0.3865 | cpu | float32 | завершён |
| gigaam | ai-sage/GigaAM-v4 | rnnt | {"language": "en", "revision": "rnnt"} | 0.0839 | 0.0481 | 6387.90 | 276.57 | 0.0433 | cuda | float32 | завершён |

## Общие метрики для русского языка
| model | model_id | model_revision | decoding | wer | cer | audio_seconds | inference_seconds | rtf | device | precision | status |
|---|---|---|---|---|---|---|---|---|---|---|---|
| whisper | large-v3-turbo | default | {"beam_size": 5, "language": "ru"} | 0.0528 | 0.0145 | 8993.82 | 25096.13 | 2.7904 | cpu | float32 | завершён |
| nemotron | nvidia/nemotron-3.5-asr-streaming-0.6b | default | {"mode": "offline", "target_lang": "ru-RU"} | 0.1378 | 0.0562 | 8993.82 | 3653.15 | 0.4062 | cpu | float32 | завершён |
| gigaam | ai-sage/GigaAM-v4 | rnnt | {"language": "ru", "revision": "rnnt"} | 0.0803 | 0.0441 | 8993.82 | 325.65 | 0.0362 | cuda | float32 | завершён |

##Примеры ошибок для русского языка
1) item_id 1769 (gigaam): в reference — «в третьем веке до нашей эры», в hypothesis — «в ii веке до нашей эры». Модель заменила порядковое числительное на римскую цифру, что меняет смысл высказывания (III век vs II век).
2) item_id 1842 (gigaam): в reference — «стержень называемый рахисом», в hypothesis — «стержень называемый арахисом». Терминологическое слово «рахис» (rachis) ошибочно распознано как «арахис», что искажает научный смысл.
3) item_id 1704 (nemotron/gigaam): в reference — «в 1990 году», в hypothesis — «в тысяча девятьсот девяностом году». Числительное записано прописью вместо цифр — формально это не ошибка, но влияет на WER при сравнении с эталоном.
4) item_id 1722 (gigaam): в reference — «53-летний куомо», в hypothesis — «пятидесяти трех летний куома». Числительное раскрыто прописью, а фамилия «Куомо» распознана как «Куома» — ошибка в имени собственном.

## Английский (`en_us`)
model,model_id,model_revision,decoding,wer,cer,audio_seconds,inference_seconds,rtf,device,precision,status
whisper,large-v3-turbo,default,"{""beam_size"": 5, ""language"": ""en""}",0.0518,0.0220,6387.90,17725.46,2.7748,cpu,float32,завершён
nemotron,nvidia/nemotron-3.5-asr-streaming-0.6b,default,"{""mode"": ""offline"", ""target_lang"": ""en-US""}",0.1133,0.0631,6387.90,2468.92,0.3865,cpu,float32,завершён
gigaam,ai-sage/GigaAM-v4,rnnt,"{""language"": ""en"", ""revision"": ""rnnt""}",0.0839,0.0481,6387.90,276.57,0.0433,cuda,float32,завершён

##Примеры ошибок для английского языка
1) item_id 1690 (gigaam): в reference — «may be better served by moving forward with meaningful change within our organization rather than decertification», в hypothesis — «may be better served by moving forward with meaningful change within our organization rather than desertification». Ключевой термин «decertification» (лишение сертификации) заменён на омофон «desertification» (опустынивание) — полностью меняет смысл.
2) item_id 1805 (gigaam): в reference — «scotturb bus 403 travels regularly to sintra stopping at cabo da roca», в hypothesis — «scotboard bus borrowed three travers regularly to centra stopping at cabo de roca». Название компании «Scotturb», номер «403» и топонимы «Sintra», «Cabo da Roca» все искажены.
3) item_id 1842 (gigaam): в reference — «do not have a well-developed shaft called a rachis but do have other features of feathers barbs and barbules the researchers inferred the rachis was likely a later evolutionary development», в hypothesis — «do not have a well developed shaft called raquis but do have other features of feathers barbs and barbeels the researchers referred the raschis was likely a later evolutionary development». Термин «rachis» искажён в трёх вариантах («raquis», «raschis»), «barbules» → «barbeels», «inferred» → «referred» — научная терминология распознана неправильно.
4) item_id 1660 (gigaam): в reference — «romanticism had a large element of cultural determinism drawn from writers such as goethe fichte and schlegel», в hypothesis — «romanticism had a large element of cultural determinism drawn from writers such as goth fitcht and schlegel». Имена философов «Goethe» и «Fichte» искажены до «goth» и «fitcht» — ошибки в именах собственных, важных для историко-философского контекста.

##Бенчмарк fluers содержит ряд ограничений:
1) Специфическая научная лексика. Датасет имеет сдвиг в сторону научно-популярных тем, поэтому измерять на нем качество систем распознавания для иных сфер некорректно.
2) Числительные не написаны словами в референсной текстовке, а при распознавании речи без использования грамматик свертки все числа написаны словами, поэтому в предложениях, содержащих правильно распознанные числительные WER неправомерно повышается.
3) Датасет содержит имена собственные из разных языков, которые произносятся зачастую не так, как пишутся. Даже при корректном с фонетической очки зрения распознавании произнесенных имен WER будет завышен.

## Поиск худших записей по WER для английского
1) Пример 1.
* gigaam_en WER=0.9091  item_id=1811  lang=en
{"item_id": "1811", "language": "en", "reference": "the 802.11n standard operates on both the 2.4ghz and 5.0ghz frequencies", "hypothesis": "the eight oven n standard operates on both the two point four ghc and five zero ghc frequencies", "raw_hypothesis": "the eight oven n standard operates on both the two point four ghc and five zero ghc frequencies", "audio_seconds": 12.0, "inference_seconds": 0.39539594399684574, "status": "completed"}
* nemotron_en WER=1.4545  item_id=1811  lang=en
{"item_id": "1811", "language": "en", "reference": "the 802.11n standard operates on both the 2.4ghz and 5.0ghz frequencies", "hypothesis": "The eight oh two point eleven N standard operates on both the two point four GHC and five point zero GHC frequencies. ", "raw_hypothesis": "The eight oh two point eleven N standard operates on both the two point four GHC and five point zero GHC frequencies. ", "audio_seconds": 12.0, "inference_seconds": 4.191786676004995, "status": "completed"}

* whisper_en WER=0
{"item_id": "1811", "language": "en", "reference": "the 802.11n standard operates on both the 2.4ghz and 5.0ghz frequencies", "hypothesis": "The 802.11n standard operates on both the 2.4GHz and 5.0GHz frequencies.", "raw_hypothesis": "The 802.11n standard operates on both the 2.4GHz and 5.0GHz frequencies.", "audio_seconds": 12.0, "inference_seconds": 27.130748900999606, "status": "completed"}

Нормальная фонограмма, высокий процент ошибок связан с особенностями референсной текстовки: единицами измерения и числительными.

2) Пример 2.
* gigaam_en WER=0.7143  item_id=1850  lang=en
{"item_id": "1850", "language": "en", "reference": "this will allow it to be backwards compatible with 802.11a 802.11b and 802.11g provided that the base station has dual radios", "hypothesis": "this will allow it to be backwards compatible with eight zero two point one one award one b and eight zero two point one g provided that the base station has dual radios", "raw_hypothesis": "this will allow it to be backwards compatible with eight zero two point one one award one b and eight zero two point one g provided that the base station has dual radios", "audio_seconds": 17.98, "inference_seconds": 0.45810361400071997, "status": "completed"}

* nemotron_en WER=1.0952  item_id=1850  lang=en
{"item_id": "1850", "language": "en", "reference": "this will allow it to be backwards compatible with 802.11a 802.11b and 802.11g provided that the base station has dual radios", "hypothesis": "This will allow it to be backwards compatible with eight zero two point one one a eight zero two point one one b and eight zero two point one one g provided that the base station has dual radios. ", "raw_hypothesis": "This will allow it to be backwards compatible with eight zero two point one one a eight zero two point one one b and eight zero two point one one g provided that the base station has dual radios. ", "audio_seconds": 17.98, "inference_seconds": 6.000577907994739, "status": "completed"}

* whisper_en WER=0
{"item_id": "1850", "language": "en", "reference": "this will allow it to be backwards compatible with 802.11a 802.11b and 802.11g provided that the base station has dual radios", "hypothesis": "This will allow it to be backwards compatible with 802.11A, 802.11B, and 802.11G, provided that the base station has dual radios.", "raw_hypothesis": "This will allow it to be backwards compatible with 802.11A, 802.11B, and 802.11G, provided that the base station has dual radios.", "audio_seconds": 17.98, "inference_seconds": 28.00484316299844, "status": "completed"}

Нормальная фонограмма, высокий процент ошибок связан с особенностями референсной текстовки: единицами измерения и числительными.

3) Пример 3.
* gigaam_en WER=0.6000  item_id=1748  lang=en
{"item_id": "1748", "language": "en", "reference": "fire rescue crews eventually doused the fire by 11:35 pm", "hypothesis": "fire rescue crews eventually doused the fire by eleven thirty five p m", "raw_hypothesis": "fire rescue crews eventually doused the fire by eleven thirty five p m", "audio_seconds": 5.72, "inference_seconds": 0.25016157199570443, "status": "completed"}

* nemotron_en WER=0.3000  item_id=1748  lang=en
{"item_id": "1748", "language": "en", "reference": "fire rescue crews eventually doused the fire by 11:35 pm", "hypothesis": "Fire rescue crews eventually doused the fire by eleven thirty five PM. ", "raw_hypothesis": "Fire rescue crews eventually doused the fire by eleven thirty five PM. ", "audio_seconds": 7.12, "inference_seconds": 2.8783985119953286, "status": "completed"}

* whisper_en WER=0.200 item_id=1748  lang=en
{"item_id": "1748", "language": "en", "reference": "fire rescue crews eventually doused the fire by 11:35 pm", "hypothesis": "Fire rescue crews eventually douse the fire by 11.35 p.m.", "raw_hypothesis": "Fire rescue crews eventually douse the fire by 11.35 p.m.", "audio_seconds": 5.72, "inference_seconds": 26.025060672996915, "status": "completed"}

Нормальная фонограмма, высокий процент ошибок связан с особенностями референсной текстовки: числительными и обозначениями времени.

4) Пример 4
* gigaam_en WER=0.7500  item_id=1805  lang=en
{"item_id": "1805", "language": "en", "reference": "scotturb bus 403 travels regularly to sintra stopping at cabo da roca", "hypothesis": "scott bus four zero three travels regularly to sintra stopping at cabo da roca", "raw_hypothesis": "scott bus four zero three travels regularly to sintra stopping at cabo da roca", "audio_seconds": 11.56, "inference_seconds": 0.3477221479988657, "status": "completed"}

* nemotron_en WER=0.3000  item_id=1748  lang=en
{"item_id": "1805", "language": "en", "reference": "scotturb bus 403 travels regularly to sintra stopping at cabo da roca", "hypothesis": "Scoport Passport Three Travers regularly to Sinter, stopping at Kabu The Roka. ", "raw_hypothesis": "Scoport Passport Three Travers regularly to Sinter, stopping at Kabu The Roka. ", "audio_seconds": 5.64, "inference_seconds": 2.4579037810035516, "status": "completed"}

* whisper_en WER=0.250 item_id=1748  lang=en
{"item_id": "1805", "language": "en", "reference": "scotturb bus 403 travels regularly to sintra stopping at cabo da roca", "hypothesis": "Scottport bus 403 travels regularly to Centra, stopping at Cabo de Roca.", "raw_hypothesis": "Scottport bus 403 travels regularly to Centra, stopping at Cabo de Roca.", "audio_seconds": 5.64, "inference_seconds": 26.556669223005883, "status": "completed"}
Нормальная фонограмма, высокий процент ошибок связан с особенностями референсной текстовки: именами собственными, числительными.

5) Пример 5.
* gigaam_en WER=0.5000  item_id=1725  lang=en
{"item_id": "1725", "language": "en", "reference": "asus eee pc earlier launched world-wide for cost-saving and functionality factors became a hot topic in 2007 taipei it month", "hypothesis": "asus epc earlier launched worldwide for cost saving and functionality factors became a hot topic in two thousand and seven taipei it month", "raw_hypothesis": "asus epc earlier launched worldwide for cost saving and functionality factors became a hot topic in two thousand and seven taipei it month", "audio_seconds": 9.36, "inference_seconds": 0.4343284499991569, "status": "completed"}

* nemotron_en WER=0.4286  item_id=1725  lang=en
{"item_id": "1725", "language": "en", "reference": "asus eee pc earlier launched world-wide for cost-saving and functionality factors became a hot topic in 2007 taipei it month", "hypothesis": "Aces EPC earlier launch worldwide for cost saving and functionality factors became a hot topic in two thousand seven Taipee IT Month. ", "raw_hypothesis": "Aces EPC earlier launch worldwide for cost saving and functionality factors became a hot topic in two thousand seven Taipee IT Month. ", "audio_seconds": 9.36, "inference_seconds": 4.0339311649877345, "status": "completed"}

* whisper_en WER=0.6000  item_id=1725  lang=en
{"item_id": "1725", "language": "en", "reference": "asus eee pc earlier launched world-wide for cost-saving and functionality factors became a hot topic in 2007 taipei it month", "hypothesis": "Asus EPC earlier launched worldwide for cost-saving functionality factors became a hot topic in 2007 TaiPai IT Month.", "raw_hypothesis": "Asus EPC earlier launched worldwide for cost-saving functionality factors became a hot topic in 2007 TaiPai IT Month.", "audio_seconds": 10.74, "inference_seconds": 27.039659394999035, "status": "completed"}

Нормальная фонограмма, высокий процент ошибок связан с особенностями референсной текстовки: написание слов в ней вариативно, и каждая модель предложила свои варианты, которые не совпали с референсом.

## Поиск худших записей по WER для русского
1) Пример 1
* gigaam_ru WER=1.0000  item_id=1811  lang=ru
{"item_id": "1811", "language": "ru", "reference": "стандарт 802.11n работает на обоих частотах - 2.4 ггц и 5.0 ггц", "hypothesis": "стандарт восемьсот два одиннадцать n работает на обоих частотах два и четыре гигерца и пять и ноль гигагерца", "raw_hypothesis": "стандарт восемьсот два одиннадцать n работает на обоих частотах два и четыре гигерца и пять и ноль гигагерца", "audio_seconds": 11.34, "inference_seconds": 0.4065958330029389, "status": "completed"}

* nemotron_ru WER=1.0833  item_id=1811  lang=ru
{"item_id": "1811", "language": "ru", "reference": "стандарт 802.11n работает на обоих частотах - 2.4 ггц и 5.0 ггц", "hypothesis": "Стандарт восемьсот два точка одиннадцатьн работает на обоих частотах два точка четыре гига и пять точка ноль гигатц. ", "raw_hypothesis": "Стандарт восемьсот два точка одиннадцатьн работает на обоих частотах два точка четыре гига и пять точка ноль гигатц. ", "audio_seconds": 9.3, "inference_seconds": 3.812160336994566, "status": "completed"}

* whisper_ru WER=0  item_id=1811  lang=ru
{"item_id": "1811", "language": "ru", "reference": "стандарт 802.11n работает на обоих частотах - 2.4 ггц и 5.0 ггц", "hypothesis": "Стандарт 802.11n работает на обоих частотах 2.4 ГГц и 5.0 ГГц.", "raw_hypothesis": "Стандарт 802.11n работает на обоих частотах 2.4 ГГц и 5.0 ГГц.", "audio_seconds": 11.34, "inference_seconds": 26.808036291000462, "status": "completed"}

Нормальная фонограмма, высокий процент ошибок связан с особенностями референсной текстовки: числительными и единицами измерения

2) Пример 2

* gigaam_ru WER=0.6316  item_id=1850  lang=ru
{"item_id": "1850", "language": "ru", "reference": "это обеспечит его обратную совместимость с 802.11a 802.11b и 802.11g при условии что у базовой станции есть двойной приемник", "hypothesis": "это обеспечит его обратную совместимость с восемьсот два одиннадцатьa восемьсот два одиннадцать b и восемьсот два одиннадцать g при условии что у базовой станции есть двойной приемник", "raw_hypothesis": "это обеспечит его обратную совместимость с восемьсот два одиннадцатьa восемьсот два одиннадцать b и восемьсот два одиннадцать g при условии что у базовой станции есть двойной приемник", "audio_seconds": 13.32, "inference_seconds": 0.3918902130026254, "status": "completed"}

* nemotron_ru WER=0.8421  item_id=1850  lang=ru
{"item_id": "1850", "language": "ru", "reference": "это обеспечит его обратную совместимость с 802.11a 802.11b и 802.11g при условии что у базовой станции есть двойной приемник", "hypothesis": "Это обеспечит его обратную совместимость с восемьсот два одиннадцать A восемьсот два одиннадцать B и восемьсот два одиннадцать G при условии, что у базовой станции есть двойной приемник. ", "raw_hypothesis": "Это обеспечит его обратную совместимость с восемьсот два одиннадцать A восемьсот два одиннадцать B и восемьсот два одиннадцать G при условии, что у базовой станции есть двойной приемник. ", "audio_seconds": 13.32, "inference_seconds": 4.979917441989528, "status": "completed"}

* whisper_ru WER=0  item_id=1850  lang=ru
{"item_id": "1850", "language": "ru", "reference": "это обеспечит его обратную совместимость с 802.11a 802.11b и 802.11g при условии что у базовой станции есть двойной приемник", "hypothesis": "Это обеспечит его обратную совместимость с 802.11a, 802.11b и 802.11g при условии, что у базовой станции есть двойной приемник.", "raw_hypothesis": "Это обеспечит его обратную совместимость с 802.11a, 802.11b и 802.11g при условии, что у базовой станции есть двойной приемник.", "audio_seconds": 13.32, "inference_seconds": 33.363766508999106, "status": "completed"}

Нормальная фонограмма, высокий процент ошибок связан с особенностями референсной текстовки: числительными и единицами измерения

3) Пример 3

* gigaam_ru WER=0.5333  item_id=1928  lang=ru
{"item_id": "1928", "language": "ru", "reference": "к 1976 году было восстановлено 30% мачу-пикчу работы по реставрации продолжаются и по сей день", "hypothesis": "к тысяча девятьсот семьдесят шестому году было восстановлено тридцать процентов мачу пикчу работы по реставрации продолжаются и по сей день", "raw_hypothesis": "к тысяча девятьсот семьдесят шестому году было восстановлено тридцать процентов мачу пикчу работы по реставрации продолжаются и по сей день", "audio_seconds": 10.92, "inference_seconds": 0.35074733000510605, "status": "completed"}

* nemotron_ru WER=0.8667  item_id=1928  lang=ru
{"item_id": "1928", "language": "ru", "reference": "к 1976 году было восстановлено 30% мачу-пикчу работы по реставрации продолжаются и по сей день", "hypothesis": "К тысяча девятьсот семьдесят шесть году было восстановлено тридцать процентов матчу Пикчу работи по реставрації продорожаются и по сей день. ", "raw_hypothesis": "К тысяча девятьсот семьдесят шесть году было восстановлено тридцать процентов матчу Пикчу работи по реставрації продорожаются и по сей день. ", "audio_seconds": 10.92, "inference_seconds": 4.30933618900599, "status": "completed"}

* whisper_ru WER=0 item_id=1928  lang=ru
{"item_id": "1928", "language": "ru", "reference": "к 1976 году было восстановлено 30% мачу-пикчу работы по реставрации продолжаются и по сей день", "hypothesis": "К 1976 году было восстановлено 30% Мачу-Пикчу. Работы по реставрации продолжаются и по сей день.", "raw_hypothesis": "К 1976 году было восстановлено 30% Мачу-Пикчу. Работы по реставрации продолжаются и по сей день.", "audio_seconds": 10.92, "inference_seconds": 32.457866782000565, "status": "completed"}

Нормальная фонограмма, высокий процент ошибок связан с особенностями референсной текстовки: числительными и единицами измерения.

4) Пример 4

* gigaam_ru WER=0 item_id=1910  lang=ru
{"item_id": "1910", "language": "ru", "reference": "парижане слывут эгоцентричными грубыми и надменными", "hypothesis": "парижане слывут эгоцентричными грубыми и надменными", "raw_hypothesis": "парижане слывут эгоцентричными грубыми и надменными", "audio_seconds": 4.68, "inference_seconds": 0.24787282199395122, "status": "completed"}

* nemotron_ru WER=0.6667  item_id=1910  lang=ru
{"item_id": "1910", "language": "ru", "reference": "парижане слывут эгоцентричными грубыми и надменными", "hypothesis": "Парижане словут эгоцентричными, грубыми и надменными. ", "raw_hypothesis": "Парижане словут эгоцентричными, грубыми и надменными. ", "audio_seconds": 4.92, "inference_seconds": 2.257962388001033, "status": "completed"}

* whisper_ru WER=0.6667  item_id=1910  lang=ru
{"item_id": "1910", "language": "ru", "reference": "парижане слывут эгоцентричными грубыми и надменными", "hypothesis": "Парижане словут эгоцентричными, грубыми и надменными.", "raw_hypothesis": "Парижане словут эгоцентричными, грубыми и надменными.", "audio_seconds": 4.92, "inference_seconds": 31.572534733000793, "status": "completed"}

Нормальная фонограмма, но очень короткая, поэтому ошибка в одном слове приводит к высокому WER. Gigaam этой оштбки не допустила.

5) Пример 5

* gigaam_ru WER=0.3  item_id=1847  lang=ru
{"item_id": "1847", "language": "ru", "reference": "его приветствовал заместитель премьер-министра сингапура вонг кан сенг затем он обсудил вопросы торговли и терроризма с премьер-министром сингапура ли сянь луном", "hypothesis": "его приветствовал заместитель премьер министра сингапура во нкан сенг затем он обсудил вопросы торговли и терроризма с премьер министром сингапура ли сянь луном", "raw_hypothesis": "его приветствовал заместитель премьер министра сингапура во нкан сенг затем он обсудил вопросы торговли и терроризма с премьер министром сингапура ли сянь луном", "audio_seconds": 12.12, "inference_seconds": 0.39495971799624385, "status": "completed"}

* nemotron_ru WER=0.6667  item_id=1847  lang=ru
{"item_id": "1847", "language": "ru", "reference": "его приветствовал заместитель премьер-министра сингапура вонг кан сенг затем он обсудил вопросы торговли и терроризма с премьер-министром сингапура ли сянь луном", "hypothesis": "Его приветствовал заместитель премьер-министра Сингапура Вонг Кан Сэнг.  Затем он обсудил вопрос о торговле и терроризма с премьер-министром Сингапура Лей Сянь Луном. ", "raw_hypothesis": "Его приветствовал заместитель премьер-министра Сингапура Вонг Кан Сэнг.  Затем он обсудил вопрос о торговле и терроризма с премьер-министром Сингапура Лей Сянь Луном. ", "audio_seconds": 12.12, "inference_seconds": 5.101223834994016, "status": "completed"}

* whisper_ru WER=0.6667  item_id=1847  lang=ru
{"item_id": "1847", "language": "ru", "reference": "его приветствовал заместитель премьер-министра сингапура вонг кан сенг затем он обсудил вопросы торговли и терроризма с премьер-министром сингапура ли сянь луном", "hypothesis": "Его приветствовал заместитель премьер-министра Сингапура Вонг Кан Сенг. Затем он обсудил вопрос о торговле и терроризме с премьер-министром Сингапура Ли Сянь Луном.", "raw_hypothesis": "Его приветствовал заместитель премьер-министра Сингапура Вонг Кан Сенг. Затем он обсудил вопрос о торговле и терроризме с премьер-министром Сингапура Ли Сянь Луном.", "audio_seconds": 12.12, "inference_seconds": 34.92938962300104, "status": "completed"}

Нормальная фонограмма: ошибки моделей - в предлогах и падежах, которые смысл не искажают, а также в нехарактерных для русского языка именах собственных.


## Вывод: Whisper побеждает в представленных случах на обоих языках, так как эта модель за счет своей генеративной природы оформляет результаты распознавания так же, как в референсной текстовке, другие 2 модели такой "красоты" навести не могут, поэтому по метрике WER проигрывают в случаях, когда в текстовке содержатся единицы измерения, написанные сокращенно, числительные, имена собственные.

## Значительное ограничение бенчмарка: числительные и единицы измерения, представленные в "книжном формате" - не каждая модель может их в результатах распознаванич представить так же, как в референсной текстовке. WER из-за этого завышается, выглядит плохо в ряде слчаев, хотя смысл распознанного сохраняется. Это очень строгий бенчмарк, который предполагает постобработку результатов ASR для моделей Gigaam, Nemotron.

