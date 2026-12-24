# Теорія множин

[![Теорія множин](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/settheory-uk.png)](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/settheory-screen-uk.pdf)

Відкритий вступ. Це українська версія книжки _[Set Theory](https://st.openlogicproject.org/)_ (автор: Tim Button).

Теорія множин, побудована крок за кроком з її аксіом: від наївних множин до ZFC, з ординалами, кардиналами й аксіомою вибору. Про кожну аксіому книжка запитує, чому ми взагалі маємо її прийняти.

- [Для читання з екрана (PDF)](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/settheory-screen-uk.pdf)
- [Для друку (PDF)](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/settheory-print-uk.pdf) і [обкладинка до неї (PDF)](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/settheory-print-cover-uk.pdf)
- [EPUB](https://github.com/KokunoYumeto/OpenLogic-uk/releases/latest/download/settheory-uk.epub)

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
cd uk/textbooks/set-theory
latexmk -r ../../latexmkrc settheory-screen.tex
```

З `settheory-screen.tex` виходить кольорова книжка для екрана, з `settheory-print.tex` чорно-біла для друку.

Переклад виконав штучний інтелект, і жодна людина його ще не перевіряла. Хто що зробив, написано на [головній сторінці](https://github.com/KokunoYumeto/OpenLogic-uk).

Ліцензія: [Creative Commons Із зазначенням авторства 4.0 Міжнародна](https://creativecommons.org/licenses/by/4.0/deed.uk), та сама, що й в англійської книжки. Обкладинку й малюнки в книжці створив [Matt Leadbeater](http://mattleadbeater.com) (CC BY-NC 4.0); фотографії мають власні умови, їх наведено наприкінці книжки.

---
title: 'Теорія множин. Відкритий вступ'
lang: uk
author:
- Tim Button
- Open Logic Project
description: |
  Книжка Set Theory українською (автор: Tim Button). Переклад виконав штучний інтелект. Теорія множин, побудована крок за кроком з її аксіом: від наївних множин до ZFC, з ординалами, кардиналами й аксіомою вибору. Про кожну аксіому книжка запитує, чому ми взагалі маємо її прийняти.
---
