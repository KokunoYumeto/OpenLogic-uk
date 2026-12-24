# Множини, логіка, обчислення

[![Множини, логіка, обчислення](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/slc-uk.png)](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/slc-screen-uk.pdf)

Відкритий вступ до металогіки. Це українська версія книжки _[Sets, Logic, Computation](https://slc.openlogicproject.org/)_ (автор: Richard Zach).

Перша книжка з металогіки: множини, функції й відношення; логіка першого порядку та дві її системи виведення, секвенційне числення і природне виведення; теореми про повноту й компактність; і машини Тюрінга, з яких видно, що на деякі запитання жодна машина ніколи не дасть відповіді.

- [Для читання з екрана (PDF)](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/slc-screen-uk.pdf)
- [Для друку (PDF)](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/slc-print-uk.pdf) і [обкладинка до неї (PDF)](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/slc-print-cover-uk.pdf)
- [EPUB](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/slc-uk.epub)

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
cd uk/textbooks/sets-logic-computation
latexmk -r ../../latexmkrc slc-screen.tex
```

З `slc-screen.tex` виходить кольорова книжка для екрана, з `slc-print.tex` чорно-біла для друку.

Переклад виконав штучний інтелект, і жодна людина його ще не перевіряла. Хто що зробив, написано на [головній сторінці](https://github.com/KokunoYumeto/OpenLogic-uk).

Ліцензія: [Creative Commons Із зазначенням авторства 4.0 Міжнародна](https://creativecommons.org/licenses/by/4.0/deed.uk), та сама, що й в англійської книжки. Обкладинку й малюнки в книжці створив [Matt Leadbeater](http://mattleadbeater.com) (CC BY-NC 4.0); фотографії мають власні умови, їх наведено наприкінці книжки.

---
title: 'Множини, логіка, обчислення. Відкритий вступ до металогіки'
lang: uk
author:
- Richard Zach
- Open Logic Project
description: |
  Книжка Sets, Logic, Computation українською (автор: Richard Zach). Переклад виконав штучний інтелект. Перша книжка з металогіки: множини, функції й відношення; логіка першого порядку та дві її системи виведення, секвенційне числення і природне виведення; теореми про повноту й компактність; і машини Тюрінга, з яких видно, що на деякі запитання жодна машина ніколи не дасть відповіді.
---
