---
title: "i18n and l10n, what is the difference?"
date: 2026-12-29T14:00:00+01:00
draft: false
description: "The difference between i18n, l10n, t9n and g11n in software development, with small examples."
tags: ["i18n", "l10n", "t9n", "g11n"]
categories: ["Development"]
---

I often see people confuse these terms, or use one when they want to say another. Somebody says "we need i18n" and really wants to say "we need the app in French". Or a task is called "localization" and it is only to translate three buttons.

I understand it, because the four words look like passwords and nobody ever explains them. But they are different jobs, and usually different people do them, so when we mix them we also mix who has to do what. I wrote this post to have the four explained in one place, after having some questions myself. I'll try to cover their differences using some easy Python examples.

Let's start by explaining the reasoning behind the number in these keywords (e.g. **i18n**): it is simply the quantity of letters in the middle. In "internationalization" there are 18 letters between the first **i** and the last **n**, so i18n. The others work the same:

| Short | Full word | What it is |
|---|---|---|
| **i18n** | internationalization | Prepare the code for any language or country |
| **l10n** | localization | Adapt the product to one place |
| **t9n** | translation | Translate the texts, it is a part of l10n |
| **g11n** | globalization | The complete plan to go to other countries |

<!--more-->

To make it less abstract, let's imagine that we have a small online shop. It is only in English, it only sells in the United States, and everything works fine. Then one day the boss arrives and says: "next month we open in Spain!".

What do we have to do? Let's go step by step.

## i18n: prepare the code

The first instinct is to open the code and start to change texts to Spanish. Don't do it yet! Before that we have the work of the programmer: to prepare the code so it can support different languages and countries.

This is the cart of our shop. Can you see the problem?

```python
def show_cart(n):
    print(f"You have {n} products in your cart")
```

The text is fixed inside. If we want Spanish, we have to touch the function, and if next year we want French, we have to touch it again. Now imagine this with 500 texts. It is better to take the text out:

```python
def show_cart(n, lang):
    print(TEXTS[lang]["cart"].format(n=n))
```

Now the function doesn't know anything about English or Spanish. We still don't have any translation, but the code is ready for it. This is i18n.

> **My note:** for me this is the most confused one. If you only remember one thing of this post, remember that i18n is not to translate. You can have an application with perfect i18n and only one language.

It is not only about texts. These things are also i18n:

- Use UTF-8 everywhere, so names like "Núñez" or "山田" don't break
- Save the date and time of the events in UTC, and convert them only when you show them
- Leave extra space in the buttons, because the same text in German can be much longer than in English
- Don't make fields like "State" mandatory, many countries don't use them

So our shop is ready for Spanish, but if we open it today, the customer from Madrid still doesn't see any word in Spanish. The function is looking for texts in `TEXTS`, and we didn't write them yet. This is the next step.

## t9n: translate the texts

This is the easy one to understand. We only have to fill the `TEXTS` that we left empty before:

```python
TEXTS = {
    "en": {"cart": "You have {n} products in your cart"},
    "es": {"cart": "Tienes {n} productos en el carrito"},
}
```

Usually these texts are in separate files, so the translator doesn't need to open the code.

It looks finished, no? But try to buy only one product. With `n = 1` our shop says "You have 1 products", which is wrong. The first idea is to add an `if n == 1`, but this only works for some languages. In Polish, for example, it is "1 produkt", "2 produkty" and "5 produktów", so two forms are not enough.

For this reason, in a real project it is better to use a library. Python already includes `gettext`:

```python
from gettext import ngettext

def show_cart(n):
    text = ngettext("You have {n} product", "You have {n} products", n)
    print(text.format(n=n))
```

When you have the translation files configured, `gettext` chooses the correct form for each language.

> **My note:** give some context to the translator. The word "Open" alone can be a verb (open the file) or an adjective (the shop is open), and in Spanish they are two different words: "Abrir" and "Abierto". A small comment next to the text solves it.

Now all the texts of our shop are in Spanish, and very well translated. Can we open in Spain? Not yet. The customer enters, reads everything perfectly... and finds the prices in dollars and a delivery date that he understands wrong. The words are correct, but the shop still feels American.

## l10n: adapt it to the place

This is what localization solves: to adapt the product to one place. Translation is a part of it, but there is more: currency, dates, units, payment methods...

Let's start with the prices and the dates. For example, with the library [Babel](https://babel.pocoo.org/):

```python
from datetime import date
from babel.numbers import format_currency
from babel.dates import format_date

format_currency(1234.5, "USD", locale="en_US")  # $1,234.50
format_currency(1234.5, "EUR", locale="de_DE")  # 1.234,50 €

d = date(2026, 3, 4)  # 4 of March
format_date(d, "short", locale="en_US")  # 3/4/26
format_date(d, "short", locale="es_ES")  # 4/3/26
```

Look at the dates. It is the same day, but a person from Spain reads `3/4/26` as 3 of April. If this is the delivery date of our shop, the customer will wait for the package one month later. And the worst part is that nothing fails: there is no error and no log, so probably we will not know it until somebody complains.

> **My note:** this is why I prefer to write the month with letters, like "4 Mar 2026", when there is space. It is still necessary to translate it, but nobody reads it wrong.

And what is the difference with t9n then? Imagine that our shop has a banner with the text "Free shipping from $50":

- Only translated: "Envío gratis a partir de 50 $"
- Localized for Spain: "Envío gratis a partir de 50 €"

The first one is good Spanish, but in Spain we pay in euros. The translator did a good job, and still the banner is wrong.

With this, our shop is finally ready for Spain. But wait, there is a question that nobody asked at the beginning: why Spain? Who decided it, and who is going to answer the emails of the customers in Spanish?

## g11n: the complete plan

These questions are globalization. It is the big one, and it has all the others inside. It is the complete plan to sell or use your product in other countries, and a big part of it is not code.

Our shop goes well in Spain, so now the boss wants to open in Japan. This time we know the four words, so we can divide the work much better:

- **g11n**: decide if Japan is a good market, check the laws, the prices and who will do the support
- **i18n**: change the code to accept more currencies and other address formats
- **l10n**: show the prices in yen, without decimals, and add the local payment methods
- **t9n**: translate the web and the emails to Japanese

Notice that the i18n part is now small, because we did most of it for Spain. This is the good thing of doing it well the first time: each new country is a bit cheaper than the last one.

Be careful, because not everybody uses this word the same way. In .NET, for example, the classes for culture and formats are in `System.Globalization`, and many people would call that i18n.

> **My note:** of the four, this is the one that you will probably use less if you are a programmer. If somebody says it in a meeting, I would just ask what they want to say exactly.

## Some common mistakes

The story of our shop was quite clean, but in real projects it is usually not so easy. These are three mistakes that are very easy to make:

**To build sentences with pieces.** Something like `"Delete " + color + " " + item` works in English, but in Spanish the color goes after the noun: "red car" is "coche rojo". It is better to have the complete sentence in the translation file.

**To think that language and country are the same.** Spanish is spoken in Spain and in Mexico, but the currency is different. And in Switzerland there is one country with four national languages. This is why the locales have two parts, like `es_ES` and `es_MX`.

**To leave i18n for the end.** This is maybe the most expensive one, because you have to check all the code again.

## A small test

Let's see if it is clear now. Which of the four words is each problem?

1. In Spanish, the text of the button "Add to cart" is cut because it doesn't fit
2. The help page is still in English
3. The customers in Germany see `1,234.50 €` and not `1.234,50 €`
4. The company doesn't know if it is a good idea to open in Brazil

Think about it a moment before you continue reading...

The answers: the first one is **i18n**, because the design was not prepared for longer texts. The second is **t9n**, there is a text without translation. The third is **l10n**, the language can be perfect but the format is not the one of that country. And the last one is **g11n**, because no code is going to answer that question.

If you had doubts with the first one, it is normal. It looks like a problem of the translation, but the translator did nothing wrong.

## To remember

- **i18n**: the code *can* work in any country
- **l10n**: the product *is adapted* to one country
- **t9n**: the texts are in another language
- **g11n**: the plan for all of this

If you are starting a project and you think that some day it will have more languages, remember our shop and do the i18n part from the beginning. To add a language later is easy if the texts are already in one place. If not, first you have to look for them in all the code, and that is not fun.

And if you mixed these words until today, don't worry, you are not the only one. I hope that now it is a bit more clear. If you see some mistake in the post, or you explain it in a different way, tell me!