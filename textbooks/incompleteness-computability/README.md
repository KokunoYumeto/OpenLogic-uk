# Неповнота й обчислюваність

[![Неповнота й обчислюваність](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/ic-uk.png)](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/ic-screen-uk.pdf)

Відкритий вступ до теорем Ґеделя. Це українська версія книжки _[Incompleteness and Computability](https://ic.openlogicproject.org/)_ (автор: Richard Zach).

Книжка про обчислюваність і дві теореми Ґеделя про неповноту: рекурсивні функції; як закодувати формули й виведення числами; перша й друга теореми про неповноту; теореми Россера, Льоба й Тарського; моделі арифметики; логіка другого порядку й лямбда-числення.

- [Для читання з екрана (PDF)](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/ic-screen-uk.pdf)
- [Для друку (PDF)](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/ic-print-uk.pdf) і [обкладинка до неї (PDF)](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/ic-print-cover-uk.pdf)
- [EPUB](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/ic-uk.epub)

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
cd uk/textbooks/incompleteness-computability
latexmk -r ../../latexmkrc ic-screen.tex
```

З `ic-screen.tex` виходить кольорова книжка для екрана, з `ic-print.tex` чорно-біла для друку.

Переклад виконав штучний інтелект, і жодна людина його ще не перевіряла. Хто що зробив, написано на [головній сторінці](https://github.com/KokunoYumeto/OpenLogic-uk).

Ліцензія: [Creative Commons Із зазначенням авторства 4.0 Міжнародна](https://creativecommons.org/licenses/by/4.0/deed.uk), та сама, що й в англійської книжки. Обкладинку й малюнки в книжці створив [Matt Leadbeater](http://mattleadbeater.com) (CC BY-NC 4.0); фотографії мають власні умови, їх наведено наприкінці книжки.

---
title: 'Неповнота й обчислюваність. Відкритий вступ до теорем Ґеделя'
lang: uk
author:
- Richard Zach
- Open Logic Project
description: |
  Книжка Incompleteness and Computability українською (автор: Richard Zach). Переклад виконав штучний інтелект. Книжка про обчислюваність і дві теореми Ґеделя про неповноту: рекурсивні функції; як закодувати формули й виведення числами; перша й друга теореми про неповноту; теореми Россера, Льоба й Тарського; моделі арифметики; логіка другого порядку й лямбда-числення.
---
