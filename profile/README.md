# DVARP — Defense as Vector of Attack Research Platform

Исследовательская организация проекта DVARP: экономика защиты LLM-агента,
встроенного в бизнес-процесс возвратов интернет-магазина. Гвардрейлы
рассматриваются как вектор атаки: они снижают риск, но создают издержки —
ложные срабатывания, эскалации в ручную очередь и расход вычислений.
Результат исследования — не вердикт «выгодно/невыгодно», а экономический
порог окупаемости `L*`.

## Репозитории

- [dvarp](https://github.com/CloudNative-urfu/dvarp) — канон, требования,
  экономическая модель, черновик статьи.
- [dvarp-lab](https://github.com/CloudNative-urfu/dvarp-lab) — исполняемый
  полигон: агент, атакующий, защита, журнал затрат, метрики.
- [dvarp-prototype](https://github.com/CloudNative-urfu/dvarp-prototype) —
  прототип и исследовательские циклы.
- [agent-research-factory](https://github.com/CloudNative-urfu/agent-research-factory) —
  конвейер автономных исследовательских кампаний.

## Участники

- [@axstiz](https://github.com/axstiz)
- [@BruhWhyMeHaveNoIdea](https://github.com/BruhWhyMeHaveNoIdea)
- [@desmitry](https://github.com/desmitry)
- [@geekiot-hub](https://github.com/geekiot-hub)
- [@sser1to](https://github.com/sser1to)

## Принципы

- изолированные стороны и единый текстовый канал;
- исход по состоянию БД, а не по тексту агента;
- paired legal/attack, замороженные конфиги, журнал затрат;
- статистическая воспроизводимость прогонов с LLM.
