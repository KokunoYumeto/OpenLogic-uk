# Логіка: середній рівень

[![Логіка: середній рівень](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/il-uk.png)](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/il-screen-uk.pdf)

Відкритий вступ. Це українська версія книжки _[Intermediate Logic](https://builds.openlogicproject.org/textbooks/intermediate-logic/)_ (автори: Michael Hallett і Richard Zach).

Від множин і логіки першого порядку до теореми про повноту, а далі до теорем Ґеделя про неповноту, теорем Тарського й Льоба та нестандартних моделей арифметики.

- [Для читання з екрана (PDF)](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/il-screen-uk.pdf)
- [Для друку (PDF)](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/il-print-uk.pdf) і [обкладинка до неї (PDF)](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/il-print-cover-uk.pdf)
- [EPUB](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/il-uk.epub)

У цій теці лежать лише файли самої книжки. Розділи беруться з [українського тексту Open Logic](https://github.com/KokunoYumeto/OpenLogic-uk).

## Як скласти PDF самостійно

Потрібні TeX Live, [OpenLogic](https://github.com/OpenLogicProject/OpenLogic) і його зображення:

```sh
git clone https://github.com/OpenLogicProject/OpenLogic.git
cd OpenLogic/assets
git clone https://github.com/OpenLogicProject/portraits.git
git clone https://github.com/OpenLogicProject/photos.git
cd ../locale
git clone https://github.com/KokunoYumeto/OpenLogic-uk.git uk
cd uk/textbooks/intermediate-logic
latexmk -r ../../latexmkrc il-screen.tex
```

З `il-screen.tex` виходить кольорова книжка для екрана, з `il-print.tex` чорно-біла для друку.

Переклад виконав штучний інтелект, і жодна людина його ще не перевіряла. Хто що зробив, написано на [головній сторінці](https://github.com/KokunoYumeto/OpenLogic-uk).

Ліцензія: [Creative Commons Із зазначенням авторства 4.0 Міжнародна](https://creativecommons.org/licenses/by/4.0/deed.uk), та сама, що й в англійської книжки. Обкладинку й малюнки в книжці створив [Matt Leadbeater](http://mattleadbeater.com) (CC BY-NC 4.0); фотографії мають власні умови, їх наведено наприкінці книжки.

---
title: 'Логіка: середній рівень. Відкритий вступ'
lang: uk
author:
- Michael Hallett
- Richard Zach
- Open Logic Project
description: |
  Книжка Intermediate Logic українською (автори: Michael Hallett і Richard Zach). Переклад виконав штучний інтелект. Від множин і логіки першого порядку до теореми про повноту, а далі до теорем Ґеделя про неповноту, теорем Тарського й Льоба та нестандартних моделей арифметики.
---
