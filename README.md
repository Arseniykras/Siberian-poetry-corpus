# Корпус сибирской поэзии (1922–1931)

Аннотированный XML-корпус стихотворений из журнала «Сибирские огни» (Новониколаевск / Новосибирск), 1922–1931 гг.

## Описание

Данный репозиторий содержит морфологически размеченный корпус из **57 стихотворений**, опубликованных в журнале «Сибирские огни» в 1922–1931 годах. Каждое стихотворение снабжено:

- уникальным идентификатором
- названием
- автором
- источником (номер журнала)
- списком ключевых слов
- полным текстом с токенизацией и морфологической разметкой (wordform, lemma, POS, morphological features)


### Период охвата

**1922 — 1931 гг.**, 31 номер журнала

### Лингвистическая разметка

- **wordform** — словоформа в тексте
- **lemma** — начальная форма (лемма)
- **pos** — часть речи (NOUN, ADJF, VERB, PREP, CONJ, ADVB, PRCL, INTJ, INFN, PRTF, PRTS, GRND, COMP, NUMR, PRED, ADJS, NPRO)
- **morph** — морфологические признаки (падеж, число, род, время, вид, наклонение, лицо, залог)
- **reality** — семантическая помета (fauna, flora, climate, geo) для реалий

## Структура файла

```xml
<corpus>
  <poems>
    <poem id="1">
      <name>Без названия</name>
      <author>Ерошин Иван</author>
      <source>pdfs\1922.1.pdf</source>
      <keywords>...</keywords>
      <text>
        <line>
          <token>
            <wordform>Тебе</wordform>
            <lemma>ты</lemma>
            <pos>NPRO</pos>
            <morph>Person=2|Number=Sing|Case=Dat</morph>
          </token>
          ...
        </line>
      </text>
    </poem>
  </poems>
</corpus>
```


## Лицензия

Тексты взяты из открытого архива журнала «Сибирские огни». 


### Использованные номера журнала

| Год | Номер | Ссылка |
|-----|-------|--------|
| 1922 | № 1 (март — апрель) | https://www.sibogni.ru/archive/1922/1 |
| 1922 | № 2 (май — июнь) | https://www.sibogni.ru/archive/1922/2 |
| 1922 | № 4 (сентябрь — октябрь) | https://www.sibogni.ru/archive/1922/4 |
| 1924 | № 3 | https://www.sibogni.ru/archive/1924/3 |
| 1924 | № 4 | https://www.sibogni.ru/archive/1924/4 |
| 1924 | № 5 | https://www.sibogni.ru/archive/1924/5 |
| 1925 | № 1 | https://www.sibogni.ru/archive/1925/1 |
| 1925 | № 4–5 | https://www.sibogni.ru/archive/1925/4-5 |
| 1925 | № 6 | https://www.sibogni.ru/archive/1925/6 |
| 1926 | № 1–2 | https://www.sibogni.ru/archive/1926/1-2 |
| 1927 | № 2 | https://www.sibogni.ru/archive/1927/2 |
| 1927 | № 6 | https://www.sibogni.ru/archive/1927/6 |
| 1928 | № 1 | https://www.sibogni.ru/archive/1928/1 |
| 1928 | № 2 | https://www.sibogni.ru/archive/1928/2 |
| 1928 | № 3 | https://www.sibogni.ru/archive/1928/3 |
| 1928 | № 4 | https://www.sibogni.ru/archive/1928/4 |
| 1928 | № 5 | https://www.sibogni.ru/archive/1928/5 |
| 1929 | № 1 | https://www.sibogni.ru/archive/1929/1 |
| 1929 | № 2 | https://www.sibogni.ru/archive/1929/2 |
| 1929 | № 3 | https://www.sibogni.ru/archive/1929/3 |
| 1929 | № 4 | https://www.sibogni.ru/archive/1929/4 |
| 1929 | № 6 | https://www.sibogni.ru/archive/1929/6 |
| 1930 | № 2 | https://www.sibogni.ru/archive/1930/2 |
| 1930 | № 4 | https://www.sibogni.ru/archive/1930/4 |
| 1930 | № 5 | https://www.sibogni.ru/archive/1930/5 |
| 1930 | № 6 | https://www.sibogni.ru/archive/1930/6 |
| 1930 | № 8 | https://www.sibogni.ru/archive/1930/8 |
| 1930 | № 9 | https://www.sibogni.ru/archive/1930/9 |
| 1931 | № 2–3 | https://www.sibogni.ru/archive/1931/2-3 |
| 1931 | № 6 | https://www.sibogni.ru/archive/1931/6 |
| 1931 | № 11–12 | https://www.sibogni.ru/archive/1931/11-12 |


