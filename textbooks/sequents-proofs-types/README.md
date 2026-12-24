# Секвенції, доведення, типи

[![Секвенції, доведення, типи](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/spt-uk.png)](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/spt-screen-uk.pdf)

Відкритий вступ до теорії доведення. Це українська версія книжки _[Sequents, Proofs, Types](https://builds.openlogicproject.org/textbooks/sequents-proofs-types)_ (автор: Richard Zach).

Книжка з теорії доведення: секвенційне числення й усунення перерізів, природне виведення й нормальні форми, висловлення як типи й доведення як програми, пошук виведення.

- [Для читання з екрана (PDF)](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/spt-screen-uk.pdf)
- [Для друку (PDF)](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/spt-print-uk.pdf) і [обкладинка до неї (PDF)](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/spt-print-cover-uk.pdf)
- [EPUB](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/spt-uk.epub)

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
cd uk/textbooks/sequents-proofs-types
latexmk -r ../../latexmkrc spt-screen.tex
```

З `spt-screen.tex` виходить кольорова книжка для екрана, з `spt-print.tex` чорно-біла для друку.

Переклад виконав штучний інтелект, і жодна людина його ще не перевіряла. Хто що зробив, написано на [головній сторінці](https://github.com/KokunoYumeto/OpenLogic-uk).

Ліцензія: [Creative Commons Із зазначенням авторства 4.0 Міжнародна](https://creativecommons.org/licenses/by/4.0/deed.uk), та сама, що й в англійської книжки. Обкладинку й малюнки в книжці створив [Matt Leadbeater](http://mattleadbeater.com) (CC BY-NC 4.0); фотографії мають власні умови, їх наведено наприкінці книжки.

---
title: 'Секвенції, доведення, типи. Відкритий вступ до теорії доведення'
lang: uk
author:
- Richard Zach
- Open Logic Project
description: |
  Книжка Sequents, Proofs, Types українською (автор: Richard Zach). Переклад виконав штучний інтелект. Книжка з теорії доведення: секвенційне числення й усунення перерізів, природне виведення й нормальні форми, висловлення як типи й доведення як програми, пошук виведення.
---
