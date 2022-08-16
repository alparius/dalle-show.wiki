### The idea
- two solutions implemented:
  - online (DeepL API) and
  - offline (`pycld2` for language detection and `argostranslate` for translation)
- both can be turned on or off individually
- ideally we rely on online translation
  - and fall back to offline translation on error
  - from that fall back to no translation


### Open questions:
  - DeepL API: do we need pro? 500.000 characters a month is 5000 queries of length 100
