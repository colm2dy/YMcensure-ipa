Базовая IPA Яндекс Музыки 8.23 (build 244876) с прописанной слабой ссылкой на @executable_path/YMcensure.dylib
и включённым доступом к файлам приложения (журнал виден в «Файлах»). Порезана на части из-за лимита GitHub в 100 МБ на файл.
Сборка (.github/workflows/tweak.yml) склеивает части, добавляет в IPA свежесобранный YMcensure.dylib и кладёт готовый YMcensure.ipa в релиз.
Склеить вручную: cat base.ipa.part-* > base.ipa
