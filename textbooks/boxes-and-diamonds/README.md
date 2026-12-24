# Квадрати й ромби

[![Квадрати й ромби](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/bd-uk.png)](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/bd-screen-uk.pdf)

Відкритий вступ до модальної логіки. Це українська версія книжки _[Boxes and Diamonds](https://bd.openlogicproject.org/)_ (автор: Richard Zach).

Книжка про модальну логіку, тобто логіку слів «необхідно» і «можливо»: моделі з можливими світами, виведення, повнота, фільтрація та аналітичні таблиці; а після того інтуїціоністська логіка, контрфактичні висловлення, логіки часу й знання.

- [Для читання з екрана (PDF)](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/bd-screen-uk.pdf)
- [Для друку (PDF)](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/bd-print-uk.pdf) і [обкладинка до неї (PDF)](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/bd-print-cover-uk.pdf)
- [EPUB](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/bd-uk.epub)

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
cd uk/textbooks/boxes-and-diamonds
latexmk -r ../../latexmkrc bd-screen.tex
```

З `bd-screen.tex` виходить кольорова книжка для екрана, з `bd-print.tex` чорно-біла для друку.

Переклад виконав штучний інтелект, і жодна людина його ще не перевіряла. Хто що зробив, написано на [головній сторінці](https://github.com/KokunoYumeto/OpenLogic-uk).

Ліцензія: [Creative Commons Із зазначенням авторства 4.0 Міжнародна](https://creativecommons.org/licenses/by/4.0/deed.uk), та сама, що й в англійської книжки. Обкладинку й малюнки в книжці створив [Matt Leadbeater](http://mattleadbeater.com) (CC BY-NC 4.0); фотографії мають власні умови, їх наведено наприкінці книжки.

---
title: 'Квадрати й ромби. Відкритий вступ до модальної логіки'
lang: uk
author:
- Richard Zach
- Open Logic Project
description: |
  Книжка Boxes and Diamonds українською (автор: Richard Zach). Переклад виконав штучний інтелект. Книжка про модальну логіку, тобто логіку слів «необхідно» і «можливо»: моделі з можливими світами, виведення, повнота, фільтрація та аналітичні таблиці; а після того інтуїціоністська логіка, контрфактичні висловлення, логіки часу й знання.
---
