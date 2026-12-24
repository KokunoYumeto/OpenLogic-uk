# А що, якби?

[![А що, якби?](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/wi-uk.png)](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/wi-screen-uk.pdf)

Відкритий вступ до некласичних логік. Це українська версія книжки _[What If?](https://builds.openlogicproject.org/textbooks/what-if/)_ (автори: Audrey Yap і Richard Zach).

Книжка про логіки, які йдуть іншим шляхом, ніж класична, або далі за неї: багатозначні, модальні, інтуїціоністська, паранесуперечливі та логіки контрфактичних висловлень.

- [Для читання з екрана (PDF)](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/wi-screen-uk.pdf)
- [Для друку (PDF)](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/wi-print-uk.pdf) і [обкладинка до неї (PDF)](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/wi-print-cover-uk.pdf)
- [EPUB](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/wi-uk.epub)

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
cd uk/textbooks/what-if
latexmk -r ../../latexmkrc wi-screen.tex
```

З `wi-screen.tex` виходить кольорова книжка для екрана, з `wi-print.tex` чорно-біла для друку.

Переклад виконав штучний інтелект, і жодна людина його ще не перевіряла. Хто що зробив, написано на [головній сторінці](https://github.com/KokunoYumeto/OpenLogic-uk).

Ліцензія: [Creative Commons Із зазначенням авторства 4.0 Міжнародна](https://creativecommons.org/licenses/by/4.0/deed.uk), та сама, що й в англійської книжки. Обкладинку й малюнки в книжці створив [Matt Leadbeater](http://mattleadbeater.com) (CC BY-NC 4.0); фотографії мають власні умови, їх наведено наприкінці книжки.

---
title: 'А що, якби?. Відкритий вступ до некласичних логік'
lang: uk
author:
- Audrey Yap
- Richard Zach
- Open Logic Project
description: |
  Книжка What If? українською (автори: Audrey Yap і Richard Zach). Переклад виконав штучний інтелект. Книжка про логіки, які йдуть іншим шляхом, ніж класична, або далі за неї: багатозначні, модальні, інтуїціоністська, паранесуперечливі та логіки контрфактичних висловлень.
---
