Japanese messages:

`/[一-龠]|[ぁ-ゔ]|[ァ-ヴー]|[ａ-ｚＡ-Ｚ０-９]|[々〆〤]/u`

Latin alphabet messages:

`/[a-zA-Z]/u`

Blacklist words. Replace firstWord and secondWord. More words can be added with a pipe:

`/^(?!.*(firstWord|secondWord))/i`